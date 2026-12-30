#python #fastapi #api #web

## Qu'est-ce que FastAPI

FastAPI est un framework Python pour écrire des **API web**, souvent des API REST qui échangent du JSON. Il s'appuie sur deux briques :

| Brique | Rôle |
|---|---|
| **Starlette** | Couche web asynchrone (ASGI) : routage, requêtes, réponses, middleware |
| **Pydantic** | Validation et sérialisation des données (voir [[Pydantic — Index des fiches]]) |

Son principe : les **annotations de type** des fonctions pilotent tout. Le même `serveur_id: int` sert à la fois à convertir la valeur reçue, à la valider, à renvoyer une erreur claire si elle est invalide et à générer la documentation. Avec Flask, la validation et la documentation restent à la charge du développeur.

> [!info] ASGI vs WSGI
> WSGI (Flask, Django classique) traite une requête par fil d'exécution, de façon synchrone. ASGI est son équivalent asynchrone : un seul processus peut gérer des milliers de connexions en attente grâce à la boucle d'événements (voir [[asyncio 01 — Modèle async — event loop & coroutines]]). FastAPI est une application ASGI, servie par **Uvicorn**.

## Installer

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install "fastapi[standard]"     # ou : uv add "fastapi[standard]"
fastapi --version
```

L'extra `[standard]` installe FastAPI **plus** Uvicorn, la commande `fastapi` et quelques dépendances utiles (`python-multipart` pour les formulaires, `httpx` pour les tests…). `pip install fastapi` seul n'installe pas de serveur.

> [!warning] Python 3.11 minimum pour les versions récentes
> FastAPI 0.165+ exige Python ≥ 3.11. Sur Python 3.10, `pip install fastapi` ne plante pas : il installe en silence une version plus ancienne. Vérifier `fastapi --version` après installation.

## Une première API

```python
# main.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI(title="API Inventaire serveurs", version="1.0.0")

class Serveur(BaseModel):
    hostname: str = Field(min_length=1, examples=["web-prod-01"])
    ip: str
    env: str = "prod"

# "base de données" en mémoire pour l'exemple
serveurs: dict[int, Serveur] = {
    1: Serveur(hostname="web-prod-01", ip="10.0.1.10"),
}

@app.get("/serveurs")
def lister_serveurs() -> list[Serveur]:
    return list(serveurs.values())

@app.get("/serveurs/{serveur_id}")
def lire_serveur(serveur_id: int) -> Serveur:
    if serveur_id not in serveurs:
        raise HTTPException(status_code=404, detail="Serveur introuvable")
    return serveurs[serveur_id]

@app.post("/serveurs", status_code=201)
def creer_serveur(serveur: Serveur) -> Serveur:
    serveurs[max(serveurs) + 1] = serveur
    return serveur
```

Chaque fonction décorée par `@app.get`, `@app.post`… est une **opération de chemin** (*path operation*) : une méthode HTTP + un chemin. Les décorateurs eux-mêmes sont détaillés dans [[Déco 12 — Décorateurs & frameworks — FastAPI, Pydantic, dataclass]].

## Lancer le serveur

```bash
fastapi dev main.py            # mode développement, rechargement automatique
uvicorn main:app --reload      # équivalent avec Uvicorn directement
fastapi run main.py            # mode production (sans rechargement)
```

`main:app` se lit `fichier:variable` : le module `main.py` (sans l'extension), puis l'objet `FastAPI` nommé `app` qu'il contient.

```bash
curl http://127.0.0.1:8000/serveurs
curl -i http://127.0.0.1:8000/serveurs/99
# HTTP/1.1 404 Not Found
# {"detail":"Serveur introuvable"}
curl -i -X POST http://127.0.0.1:8000/serveurs \
     -H "Content-Type: application/json" \
     -d '{"hostname":"db-prod-01","ip":"10.0.1.20"}'
# HTTP/1.1 201 Created
```

## La validation automatique

Un corps invalide n'atteint jamais la fonction : FastAPI répond **422 Unprocessable Entity** avec l'emplacement exact de l'erreur.

```bash
curl -X POST http://127.0.0.1:8000/serveurs \
     -H "Content-Type: application/json" -d '{"hostname":"","ip":"10.0.0.1"}'
```

```json
{
  "detail": [{
    "type": "string_too_short",
    "loc": ["body", "hostname"],
    "msg": "String should have at least 1 character",
    "input": "",
    "ctx": {"min_length": 1}
  }]
}
```

`loc` indique la source (`body`, `path`, `query`, `header`) puis le champ fautif.

## La documentation, générée toute seule

| URL | Contenu |
|---|---|
| `/docs` | Swagger UI : documentation interactive, chaque route testable depuis le navigateur |
| `/redoc` | ReDoc : documentation en lecture seule, plus lisible |
| `/openapi.json` | Le schéma OpenAPI brut, exploitable par des générateurs de clients |

> [!tip] Le schéma OpenAPI est un contrat
> Le fichier `/openapi.json` décrit toutes les routes, leurs paramètres et leurs réponses. Des outils en génèrent des clients (TypeScript, Python…) : modifier un modèle Pydantic modifie le contrat de l'API pour tous ses consommateurs.

## Prérequis & suite

- [[FastAPI — Index des fiches]] ← retour à l'index du module
- [[Outillage Python 01 — Environnements virtuels (venv)]] ← prérequis : installer dans un environnement isolé
- [[Pydantic 01 — BaseModel & types de base]] ← prérequis : les modèles utilisés pour valider
- [[Typing 01 — Pourquoi annoter & syntaxe de base]] ← prérequis : les annotations qui pilotent FastAPI
- [[FastAPI 02 — Paramètres de chemin & de requête]] ← suite

Sources : [FastAPI : créer une API REST en Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/fastapi/) · [FastAPI — First Steps](https://fastapi.tiangolo.com/tutorial/first-steps/)
