#python #fastapi #pièges #erreurs #debugging

## 🪤 Piège 1 — Route fixe déclarée après une route paramétrée

```python
@app.get("/utilisateurs/{user_id}")   # ❌ capture aussi /utilisateurs/moi → 422
def lire(user_id: int): ...

@app.get("/utilisateurs/moi")
def moi(): ...
```

> [!tip] Correction
> Déclarer `/utilisateurs/moi` **avant** `/utilisateurs/{user_id}` : la première route qui correspond gagne. Voir [[FastAPI 02 — Paramètres de chemin & de requête]].

---

## 🪤 Piège 2 — Appel bloquant dans une route `async def`

```python
@app.get("/rapport")
async def rapport():
    return requests.get("https://api.exemple.com").json()   # ❌ fige tout le serveur
```

```python
@app.get("/rapport")
def rapport():                                               # ✅ exécutée dans un thread
    return requests.get("https://api.exemple.com", timeout=5).json()
```

> [!warning] Le serveur entier attend
> Un appel bloquant dans `async def` bloque la boucle d'événements : toutes les autres requêtes attendent. Soit `def`, soit une bibliothèque asynchrone (`httpx.AsyncClient`). Voir [[FastAPI 08 — async, tâches de fond & tests]].

---

## 🪤 Piège 3 — Renvoyer l'objet complet sans modèle de sortie

```python
@app.post("/utilisateurs")
def creer(u: UtilisateurEntree):
    return db.inserer(u)          # ❌ renvoie aussi le hachage du mot de passe
```

```python
@app.post("/utilisateurs")
def creer(u: UtilisateurEntree) -> UtilisateurSortie:   # ✅ filtré sur les champs publics
    return db.inserer(u)
```

> [!tip] Un modèle d'entrée, un modèle de sortie
> Le type de retour filtre la réponse. Voir [[FastAPI 03 — Corps de requête & modèles de réponse]].

---

## 🪤 Piège 4 — `return HTTPException` au lieu de `raise`

```python
return HTTPException(status_code=404, detail="Introuvable")   # ❌ répond 200
raise HTTPException(status_code=404, detail="Introuvable")    # ✅ répond 404
```

---

## 🪤 Piège 5 — Appeler la dépendance dans `Depends()`

```python
def lister(page: Annotated[dict, Depends(pagination())]): ...   # ❌ appelée une fois, à l'import
def lister(page: Annotated[dict, Depends(pagination)]): ...     # ✅ appelée à chaque requête
```

---

## 🪤 Piège 6 — Avaler l'exception dans une dépendance `yield`

```python
def get_session():
    session = Session(engine)
    try:
        yield session
    except Exception:
        session.rollback()        # ❌ exception avalée : 500 sans aucune trace dans les journaux
    finally:
        session.close()
```

> [!tip] Correction
> Ajouter `raise` après le `rollback()`, ou utiliser `with Session(engine) as session: yield session`. Voir [[FastAPI 05 — Dépendances]].

---

## 🪤 Piège 7 — `allow_origins=["*"]` avec des cookies

```python
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_credentials=True)   # ❌
app.add_middleware(CORSMiddleware, allow_origins=["https://app.exemple.com"],
                   allow_credentials=True)                                        # ✅
```

> [!warning] Le navigateur refuse la réponse
> Avec `allow_credentials=True`, les jokers `*` sont interdits. Voir [[FastAPI 06 — Structurer une application]].

---

## 🪤 Piège 8 — Données sensibles dans un JWT ou clé secrète dans le code

```python
creer_jeton({"sub": user.username, "password": user.password})   # ❌ lisible par tous
SECRET_KEY = "ma-cle-secrete"                                    # ❌ commitée avec le code
```

> [!warning] Un JWT se décode sans la clé
> La signature empêche la modification, pas la lecture. La clé secrète se lit depuis l'environnement. Voir [[FastAPI 07 — Authentification (OAuth2 & JWT)]].

---

## 🪤 Piège 9 — `--reload` ou état en mémoire en production

```bash
uvicorn main:app --reload --workers 4    # ❌ rechargement en production
fastapi run main.py --workers 4           # ✅
```

> [!warning] Chaque worker a sa propre mémoire
> Un dictionnaire global (comme la « base » en mémoire des exemples) diffère d'un worker à l'autre : deux requêtes successives peuvent voir des données différentes. Voir [[FastAPI 09 — Configuration & déploiement]].

---

## 🪤 Piège 10 — Commande introuvable ou `Error loading ASGI app`

```bash
fastapi dev main.py           # ❌ "command not found" : venv non activé
uvicorn main.py:app           # ❌ Error loading ASGI app
uvicorn main:app --reload     # ✅ module:variable, sans .py
```

> [!tip] Activer le venv dans chaque terminal
> `source .venv/bin/activate`, ou `uv run fastapi dev`. Voir [[Outillage Python 01 — Environnements virtuels (venv)]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Route fixe après route paramétrée | Routes fixes en premier |
| Appel bloquant dans `async def` | `def`, ou bibliothèque asynchrone |
| Objet complet renvoyé | Modèle de sortie en type de retour |
| `return HTTPException` | `raise HTTPException` |
| `Depends(fonction())` | `Depends(fonction)` |
| Exception avalée après `yield` | Relancer avec `raise` |
| `allow_origins=["*"]` + credentials | Lister les origines |
| Secret dans un JWT ou dans le code | Charge minimale, clé depuis l'environnement |
| `--reload` / état global en production | `fastapi run`, données partagées en base |
| `command not found` / `main.py:app` | Activer le venv, `module:variable` |
