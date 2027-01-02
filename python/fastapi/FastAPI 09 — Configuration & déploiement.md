#python #fastapi #déploiement #configuration #docker

## Configuration : `pydantic-settings`

Les paramètres (URL de base de données, clé secrète, mode debug) viennent de l'environnement, jamais du code.

```bash
uv add pydantic-settings
```

```python
# app/config.py
from functools import lru_cache
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    app_name: str = "API Inventaire"
    database_url: str
    secret_key: str
    debug: bool = False

    model_config = SettingsConfigDict(env_file=".env")

@lru_cache
def get_settings() -> Settings:
    return Settings()
```

Chaque champ est lu dans la variable d'environnement de même nom (sans tenir compte de la casse : `DATABASE_URL`), puis converti et validé. Un champ obligatoire absent fait échouer le **démarrage**, pas la première requête qui en a besoin. Le détail de `BaseSettings` est dans [[Pydantic 13 — pydantic-settings & config d'app]].

```python
from typing import Annotated
from fastapi import Depends

SettingsDep = Annotated[Settings, Depends(get_settings)]

@app.get("/info")
def info(settings: SettingsDep):
    return {"app": settings.app_name}
```

> [!tip] Pourquoi `@lru_cache` et une dépendance
> `@lru_cache` lit l'environnement et le fichier `.env` une seule fois, au lieu de le faire à chaque requête. Passer par une dépendance plutôt qu'une variable globale permet de remplacer la configuration dans les tests : `app.dependency_overrides[get_settings] = lambda: Settings(database_url="sqlite://", secret_key="test")`.

Le `.env` ne se commite jamais (voir [[Secrets 02 — Variables d'environnement vs fichiers montés]]).

## Développement vs production

| | `fastapi dev` | `fastapi run` |
|---|---|---|
| Rechargement automatique | Oui | Non |
| Écoute par défaut | `127.0.0.1` (local uniquement) | `0.0.0.0` (toutes les interfaces) |
| Usage | Poste de développement | Serveur, conteneur |

```bash
fastapi run app/main.py --port 8000
fastapi run app/main.py --workers 4       # 4 processus
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4   # équivalent Uvicorn
```

> [!warning] `--reload` ne va pas en production
> Le rechargement surveille en permanence les fichiers du projet : c'est coûteux et instable. Il est réservé au développement.

Chaque **worker** est un processus séparé, avec sa propre mémoire : un dictionnaire global ou un cache en mémoire n'est pas partagé entre workers. Les données partagées vont dans une base ou dans Redis.

## Conteneuriser

```dockerfile
FROM python:3.14
WORKDIR /code
COPY ./requirements.txt /code/requirements.txt
RUN pip install --no-cache-dir --upgrade -r /code/requirements.txt
COPY ./app /code/app
CMD ["fastapi", "run", "app/main.py", "--port", "80"]
```

- Copier `requirements.txt` **avant** le code : la couche d'installation reste en cache tant que les dépendances ne changent pas (voir [[Docker 03 — Dockerfile]]).
- Avec uv, générer ce fichier par `uv export --format requirements-txt --no-dev --no-emit-project --output-file requirements.txt`.
- `CMD` en **forme exec** (tableau JSON) : le processus reçoit directement les signaux d'arrêt et le `lifespan` peut faire son nettoyage.

> [!info] Workers ou conteneurs
> Sur un orchestrateur (Kubernetes, Swarm) qui réplique déjà les conteneurs, la documentation recommande **un seul processus par conteneur** : c'est l'orchestrateur qui multiplie les instances. `--workers` sert surtout sur une machine unique.

## Derrière un reverse proxy

En production, l'API est souvent placée derrière Nginx, Caddy ou Traefik, qui gère HTTPS. Le proxy transmet l'adresse et le protocole d'origine dans des en-têtes `X-Forwarded-*` : `--proxy-headers` demande à FastAPI de les prendre en compte, pour générer des URL en `https://` et voir la vraie IP du client.

```dockerfile
CMD ["fastapi", "run", "app/main.py", "--proxy-headers", "--port", "80"]
```

Configuration côté proxy : [[Nginx 10 — Reverse proxy HTTP & WebSockets]] ou [[Caddy 05 — HTTPS automatique]].

## Prérequis & suite

- [[FastAPI — Index des fiches]] ← retour à l'index du module
- [[FastAPI 08 — async, tâches de fond & tests]] ← fiche précédente du module
- [[Pydantic 13 — pydantic-settings & config d'app]] ← prérequis : `BaseSettings`
- [[Docker 03 — Dockerfile]] ← prérequis : écrire une image
- [[Secrets — Index des fiches]] ← suite : gérer les secrets d'une application déployée
- [[SQLAlchemy 08 — Migrations avec Alembic]] ← suite : appliquer les migrations au déploiement

Sources : [FastAPI — Settings and Environment Variables](https://fastapi.tiangolo.com/advanced/settings/) · [Server Workers](https://fastapi.tiangolo.com/deployment/server-workers/) · [FastAPI in Containers - Docker](https://fastapi.tiangolo.com/deployment/docker/)
