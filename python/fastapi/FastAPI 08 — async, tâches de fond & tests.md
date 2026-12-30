#python #fastapi #async #tests

## `def` ou `async def` ?

FastAPI accepte les deux formes, et les traite différemment :

| Déclaration | Exécution |
|---|---|
| `async def` | Directement sur la boucle d'événements |
| `def` | Dans un **pool de threads** séparé, puis attendue |

Règle de la documentation officielle :

- La bibliothèque utilisée s'emploie avec `await` (httpx async, asyncpg…) → `async def`.
- La bibliothèque est bloquante (la plupart des pilotes de base de données, `requests`, `time.sleep`) → `def`.
- Rien à attendre du tout → `async def` convient.
- En cas de doute → `def`.

```python
import time, httpx

@app.get("/bloquant")
def bloquant():
    time.sleep(1)              # ✅ dans un thread : le serveur continue de répondre
    return {"ok": True}

@app.get("/asynchrone")
async def asynchrone():
    async with httpx.AsyncClient() as client:
        r = await client.get("https://api.exemple.com")   # ✅ cède la main pendant l'attente
    return r.json()

@app.get("/piege")
async def piege():
    time.sleep(1)              # ❌ bloque la boucle : TOUTES les requêtes attendent
    return {"ok": True}
```

> [!warning] Un appel bloquant dans `async def` fige tout le serveur
> Dans une fonction `async def`, un appel bloquant (`time.sleep`, `requests.get`, requête SQL synchrone) n'est pas déplacé dans un thread : il bloque la boucle d'événements, donc toutes les requêtes en cours. Le détail du mécanisme est dans [[asyncio 12 — asyncio & frameworks — FastAPI, aiohttp, MCP]] et [[asyncio — Pièges classiques]].

La même règle vaut pour les dépendances. En revanche, une simple fonction utilitaire appelée depuis la route n'est jamais déplacée dans un thread : elle s'exécute là où elle est appelée.

## Tâches de fond : agir après la réponse

Pour un travail que le client n'a pas besoin d'attendre (envoyer un e-mail, écrire un journal) :

```python
from fastapi import BackgroundTasks

def envoyer_email(destinataire: str, message: str) -> None:
    ...   # appel SMTP, plusieurs secondes

@app.post("/inscription", status_code=201)
def inscription(email: str, taches: BackgroundTasks):
    creer_compte(email)
    taches.add_task(envoyer_email, email, message="Bienvenue !")
    return {"statut": "compte créé"}      # renvoyé immédiatement, l'e-mail part ensuite
```

`add_task(fonction, *args, **kwargs)` : la fonction peut être `def` ou `async def`. Les tâches s'exécutent dans le même processus, après l'envoi de la réponse.

> [!info] `BackgroundTasks` n'est pas une file de tâches
> Si le processus redémarre, les tâches en cours sont perdues, sans nouvelle tentative. Pour un calcul lourd, une tâche qui doit survivre à un redémarrage ou être répartie sur plusieurs machines, la documentation oriente vers une vraie file de tâches comme **Celery** (avec Redis ou RabbitMQ).

## Tester avec `TestClient`

```bash
uv add --dev pytest httpx
```

```python
# test_main.py
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_lister_serveurs():
    r = client.get("/serveurs")
    assert r.status_code == 200
    assert r.json()[0]["hostname"] == "web-prod-01"

def test_creer_serveur_invalide():
    r = client.post("/serveurs", json={"hostname": "", "ip": "10.0.0.1"})
    assert r.status_code == 422
    assert r.json()["detail"][0]["loc"] == ["body", "hostname"]

def test_serveur_introuvable():
    r = client.get("/serveurs/999")
    assert r.status_code == 404
```

```bash
uv run pytest
```

`TestClient` s'appuie sur `httpx` et envoie les requêtes **directement à l'application**, sans lancer de serveur. Les tests restent de simples fonctions `def`, même si les routes sont `async def`. Son interface est celle de `requests` : `get`, `post`, `json=`, `headers=` (voir [[requests 01 — Bases, GET & POST]]).

## Isoler les tests avec `dependency_overrides`

```python
import pytest
from main import app, utilisateur_courant

@pytest.fixture
def client_authentifie():
    app.dependency_overrides[utilisateur_courant] = lambda: Utilisateur(username="testeur")
    yield TestClient(app)
    app.dependency_overrides = {}          # nettoyage après chaque test

def test_moi(client_authentifie):
    r = client_authentifie.get("/moi")
    assert r.json()["username"] == "testeur"
```

Même principe pour remplacer la session de base de données par une base SQLite en mémoire. Le mécanisme est présenté dans [[FastAPI 05 — Dépendances]].

## Prérequis & suite

- [[FastAPI — Index des fiches]] ← retour à l'index du module
- [[FastAPI 07 — Authentification (OAuth2 & JWT)]] ← fiche précédente du module
- [[asyncio 02 — async-await — syntaxe & mécanique]] ← prérequis : `async` / `await`
- [[asyncio 12 — asyncio & frameworks — FastAPI, aiohttp, MCP]] ← complément : FastAPI vu depuis asyncio
- [[FastAPI 09 — Configuration & déploiement]] ← suite

Sources : [FastAPI — Concurrency and async / await](https://fastapi.tiangolo.com/async/) · [Background Tasks](https://fastapi.tiangolo.com/tutorial/background-tasks/) · [Testing](https://fastapi.tiangolo.com/tutorial/testing/)
