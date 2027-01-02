#python #sqlalchemy #orm #asyncio

## Pourquoi une version asynchrone

Dans une application `async` (FastAPI avec des routes `async def`, un bot, un service asyncio), un appel bloquant à la base fige toute la boucle d'événements pendant la requête (voir [[asyncio — Index des fiches]]). SQLAlchemy fournit une API asynchrone qui reprend les mêmes modèles et les mêmes `select()`, avec `await` devant les opérations qui touchent la base.

## Installation : pilote asynchrone et greenlet

```bash
pip install "sqlalchemy[asyncio]" aiosqlite       # SQLite
pip install "sqlalchemy[asyncio]" asyncpg         # PostgreSQL
```

- L'extra `[asyncio]` installe `greenlet`, qui fait le pont entre l'API asynchrone et le moteur interne de SQLAlchemy. Depuis la 2.1, `greenlet` ne s'installe plus sans cet extra.
- Le pilote doit être asynchrone : `aiosqlite`, `asyncpg`, ou `psycopg` (qui sait faire les deux). Il apparaît dans l'URL.

## Engine et sessions asynchrones

```python
# db.py
from sqlalchemy.ext.asyncio import AsyncAttrs, async_sessionmaker, create_async_engine
from sqlalchemy.orm import DeclarativeBase

engine = create_async_engine("sqlite+aiosqlite:///app.db")
# engine = create_async_engine("postgresql+asyncpg://user:mdp@hote/base")

SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

class Base(AsyncAttrs, DeclarativeBase):
    pass
```

> [!warning] `expire_on_commit=False` en asynchrone
> Après un commit, un objet expiré doit se recharger au prochain accès à un attribut. Or un simple `user.name` ne peut pas contenir de `await` : le rechargement est impossible et lève une erreur. La documentation recommande donc `expire_on_commit=False` avec `AsyncSession`.

## Créer les tables

`create_all` est une fonction synchrone : on l'exécute dans la connexion asynchrone avec `run_sync` :

```python
import asyncio
from db import Base, engine
import models

async def init_db():
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    await engine.dispose()           # ferme proprement le pool avant la fin de la boucle

asyncio.run(init_db())
```

Sans `engine.dispose()`, des connexions restent ouvertes à la fermeture de la boucle et Python affiche des avertissements `Event loop is closed`.

## Requêtes

```python
from sqlalchemy import select
from sqlalchemy.orm import selectinload

async with SessionLocal() as session:
    user = await session.get(User, 1)

    result = await session.scalars(select(User).where(User.age >= 18))
    adultes = result.all()

    session.add(User(name="eve", email="eve@exemple.org"))
    await session.commit()
```

Les méthodes qui parlent à la base (`execute`, `scalars`, `scalar`, `get`, `commit`, `flush`, `refresh`, `delete`) sont attendues avec `await`. `session.add()` n'émet rien et reste synchrone.

## Pas de chargement paresseux

```python
user = await session.get(User, 1)
user.articles          # ❌ MissingGreenlet : le chargement paresseux demanderait une requête implicite
```

En asynchrone, aucune requête ne peut partir sans `await`. Trois solutions :

```python
# 1. charger en avance (la solution habituelle)
stmt = select(User).options(selectinload(User.articles))

# 2. attendre explicitement l'attribut (nécessite AsyncAttrs dans Base)
articles = await user.awaitable_attrs.articles

# 3. stratégie déclarée dans le modèle
articles: Mapped[list["Article"]] = relationship(lazy="selectin")
```

Déclarer `lazy="raise"` sur les relations (voir [[SQLAlchemy 06 — Chargement des relations & N+1]]) remplace l'erreur `MissingGreenlet`, peu parlante, par une erreur qui nomme la relation concernée.

## Une session par tâche

> [!warning] `AsyncSession` n'est pas partageable entre tâches
> Une même `AsyncSession` utilisée par plusieurs tâches lancées avec `asyncio.gather()` mélange leurs requêtes sur une seule connexion. Chaque tâche concurrente ouvre sa propre session.

Avec FastAPI, la dépendance devient :

```python
from typing import Annotated
from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession

async def get_session():
    async with SessionLocal() as session:
        yield session

SessionDep = Annotated[AsyncSession, Depends(get_session)]
```

## Prérequis & suite

- [[SQLAlchemy — Index des fiches]] ← retour à l'index du module
- [[SQLAlchemy 06 — Chargement des relations & N+1]] ← fiche précédente : `selectinload` est indispensable ici
- [[asyncio — Index des fiches]] ← prérequis : `async`/`await`, boucle d'événements
- [[FastAPI 08 — async, tâches de fond & tests]] ← routes `async def` et appels bloquants
- [[SQLAlchemy 08 — Migrations avec Alembic]] ← suite

Sources : [SQLAlchemy 2.0 — Asynchronous I/O (asyncio)](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html) · [What's New in SQLAlchemy 2.1](https://docs.sqlalchemy.org/en/21/changelog/migration_21.html)
