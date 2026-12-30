#python #fastapi #architecture #middleware

## Au-delà d'un seul fichier

Tout mettre dans `main.py` devient vite illisible. La structure recommandée par la documentation :

```text
app/
├── __init__.py
├── main.py              ← crée l'application, assemble les routeurs
├── dependencies.py      ← dépendances partagées (session, utilisateur courant…)
├── config.py            ← paramètres (voir FastAPI 09)
└── routers/
    ├── __init__.py
    ├── serveurs.py
    └── utilisateurs.py
```

## `APIRouter` — une mini-application par ressource

```python
# app/routers/serveurs.py
from fastapi import APIRouter, Depends
from ..dependencies import verifier_jeton

router = APIRouter(
    prefix="/serveurs",                 # préfixe de toutes les routes du fichier
    tags=["serveurs"],                  # regroupement dans /docs
    dependencies=[Depends(verifier_jeton)],
    responses={404: {"description": "Introuvable"}},
)

@router.get("/")                        # → GET /serveurs/
def lister(): ...

@router.get("/{serveur_id}")            # → GET /serveurs/{serveur_id}
def lire(serveur_id: int): ...
```

`APIRouter` s'utilise exactement comme `FastAPI` : mêmes décorateurs, mêmes paramètres.

```python
# app/main.py
from fastapi import FastAPI
from .routers import serveurs, utilisateurs

app = FastAPI(title="API Inventaire")
app.include_router(serveurs.router)
app.include_router(utilisateurs.router)
app.include_router(admin.router, prefix="/admin", tags=["admin"])   # surcharge à l'inclusion
```

> [!warning] Le préfixe ne se termine pas par `/`
> `prefix="/serveurs"` ✅ — `prefix="/serveurs/"` ❌ produirait des chemins en `//`.

> [!tip] Importer les modules, pas les objets `router`
> `from .routers import serveurs, utilisateurs` puis `serveurs.router` évite que deux variables `router` importées se masquent l'une l'autre. Les imports relatifs sont rappelés dans [[Bases Python 06 — Modules & imports]].

Avec cette structure, l'application se lance avec `fastapi dev app/main.py`, ou en déclarant le point d'entrée dans `pyproject.toml` :

```toml
[tool.fastapi]
entrypoint = "app.main:app"
```

## Lifespan — démarrage et arrêt de l'application

Pour ce qui doit exister **une seule fois** pour toute la vie de l'application (pool de connexions, modèle de ML chargé en mémoire, client HTTP partagé) :

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.modele = charger_modele()     # au démarrage, avant la première requête
    yield
    app.state.modele = None                 # à l'arrêt, après la dernière requête

app = FastAPI(lifespan=lifespan)
```

La documentation récente propose aussi des dépendances de portée `"lifespan"`, créées au démarrage et refermées à l'arrêt :

```python
app = FastAPI(dependencies=[Depends(creer_tables, scope="lifespan")])
```

> [!warning] `@app.on_event("startup")` est déprécié
> Les décorateurs `on_event("startup")` / `on_event("shutdown")` se voient encore dans beaucoup de tutoriels. Ils sont dépréciés et **ignorés** dès qu'un `lifespan` est passé à `FastAPI()`.

## Middleware — agir sur toutes les requêtes

Un middleware enveloppe chaque requête : il agit avant la route et après la réponse.

```python
import time
from fastapi import Request

@app.middleware("http")
async def mesurer_duree(request: Request, call_next):
    debut = time.perf_counter()
    response = await call_next(request)          # exécute la route
    response.headers["X-Process-Time"] = f"{time.perf_counter() - debut:.4f}"
    return response
```

Avec `app.add_middleware(A)` puis `app.add_middleware(B)`, **B est le plus extérieur** : la requête traverse B puis A, la réponse A puis B.

## CORS — autoriser un front-end sur un autre domaine

Un navigateur bloque par défaut les appels d'une page `https://app.exemple.com` vers une API `https://api.exemple.com`. Le middleware CORS indique quelles origines sont autorisées :

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.exemple.com", "http://localhost:5173"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

> [!warning] `allow_origins=["*"]` et les cookies sont incompatibles
> Avec `allow_credentials=True`, ni les origines, ni les méthodes, ni les en-têtes ne peuvent valoir `["*"]` : le navigateur refuse la réponse. Dès qu'il y a des cookies ou un en-tête `Authorization`, lister les origines explicitement.

> [!info] CORS ne protège pas l'API
> CORS est une règle appliquée par le **navigateur**. `curl`, un script Python ou un autre serveur l'ignorent complètement : l'authentification reste indispensable (voir [[FastAPI 07 — Authentification (OAuth2 & JWT)]]).

## Prérequis & suite

- [[FastAPI — Index des fiches]] ← retour à l'index du module
- [[FastAPI 05 — Dépendances]] ← fiche précédente du module
- [[Bases Python 06 — Modules & imports]] ← prérequis : paquets et imports relatifs
- [[Bases Python 11 — Gestionnaires de contexte (context managers)]] ← prérequis : le mécanisme derrière `lifespan`
- [[FastAPI 07 — Authentification (OAuth2 & JWT)]] ← suite

Sources : [FastAPI — Bigger Applications](https://fastapi.tiangolo.com/tutorial/bigger-applications/) · [Lifespan](https://fastapi.tiangolo.com/advanced/lifespan/) · [Middleware](https://fastapi.tiangolo.com/tutorial/middleware/) · [CORS](https://fastapi.tiangolo.com/tutorial/cors/)
