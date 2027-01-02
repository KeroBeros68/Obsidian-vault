#python #sqlalchemy #orm #session #transactions

## L'Engine : le point d'accès à la base

```python
# db.py
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, sessionmaker

DATABASE_URL = "sqlite:///app.db"

engine = create_engine(DATABASE_URL, echo=False)
SessionLocal = sessionmaker(bind=engine)

class Base(DeclarativeBase):
    pass
```

L'`Engine` gère un **pool de connexions** : il en ouvre au besoin et les réutilise. On le crée **une seule fois** par application, au niveau du module, jamais dans une fonction appelée à chaque requête.

`echo=True` affiche chaque requête SQL émise : très utile pour apprendre et déboguer.

> [!warning] `echo=True` en production
> Les journaux contiennent alors les requêtes et leurs paramètres, donc potentiellement des données personnelles. Le réserver au développement.

## La Session : une unité de travail

La `Session` est l'objet avec lequel le code manipule les objets mappés. Elle :

- suit les objets ajoutés ou modifiés ;
- envoie les changements à la base par un **flush** (les `INSERT`/`UPDATE`/`DELETE` en attente) ;
- les rend définitifs par un **commit**, ou les annule par un **rollback** ;
- garde une **identity map** : un objet par clé primaire et par session.

```python
from db import SessionLocal
from models import User

with SessionLocal() as session:          # session refermée en fin de bloc
    session.add(User(name="alice", email="alice@exemple.org"))
    session.commit()
```

Sans `commit()`, les changements sont perdus à la fermeture de la session.

## Commit automatique : `session.begin()`

```python
with SessionLocal.begin() as session:     # commit en sortie de bloc, rollback si exception
    session.add(User(name="bob", email="bob@exemple.org"))
```

Équivalent plus long, avec une session déjà ouverte :

```python
with SessionLocal() as session, session.begin():
    session.add(...)
```

C'est le motif d'un gestionnaire de contexte (voir [[Bases Python 11 — Gestionnaires de contexte (context managers)]]) : la transaction est validée si le bloc se termine normalement, annulée sinon.

## Flush et autoflush

Le **flush** envoie les changements en attente dans la transaction en cours, **sans** la valider. Par défaut (`autoflush=True`), la session fait un flush automatique avant chaque requête, pour que la requête voie les objets ajoutés juste avant :

```python
from sqlalchemy import select

with SessionLocal() as session:
    session.add(User(name="carol", email="carol@exemple.org"))
    n = session.scalars(select(User).where(User.name == "carol")).all()   # flush automatique : carol est trouvée
    session.rollback()                                                    # mais rien n'a été validé
```

## Objets expirés après un commit

Par défaut (`expire_on_commit=True`), un commit **expire** tous les objets de la session : leurs attributs seront relus en base au prochain accès. Ça garantit des valeurs à jour, mais pose problème une fois la session fermée :

```python
with SessionLocal() as session:
    user = User(name="dave", email="dave@exemple.org")
    session.add(user)
    session.commit()

print(user.name)   # ❌ DetachedInstanceError : objet expiré, plus de session pour le recharger
```

Deux solutions :

- lire les attributs **avant** de fermer la session ;
- créer la fabrique avec `sessionmaker(bind=engine, expire_on_commit=False)` : les objets gardent leurs valeurs après le commit. C'est le réglage courant dans une API web, où l'objet est sérialisé après le commit.

## Une session par unité de travail

Dans une application web, la règle est **une session par requête** : ouverte au début, refermée à la fin. Avec FastAPI, c'est exactement une dépendance avec `yield` (voir [[FastAPI 05 — Dépendances]]) :

```python
from typing import Annotated
from fastapi import Depends
from sqlalchemy.orm import Session

def get_session():
    with SessionLocal() as session:
        yield session

SessionDep = Annotated[Session, Depends(get_session)]
```

> [!warning] Pas de session globale partagée
> Une `Session` n'est pas prévue pour être partagée entre threads ou requêtes concurrentes. Une session globale mélange les transactions de plusieurs utilisateurs.

## Prérequis & suite

- [[SQLAlchemy — Index des fiches]] ← retour à l'index du module
- [[SQLAlchemy 02 — Modèles déclaratifs]] ← fiche précédente
- [[SQL 11 — Modifier les données]] ← prérequis : transactions (`BEGIN`, `COMMIT`, `ROLLBACK`)
- [[SQLAlchemy 04 — Requêtes & CRUD]] ← suite

Sources : [Stéphane Robert — SQLAlchemy, l'ORM Python](https://www.stephane-robert.info/docs/developper/programmation/python/sqlachemy-1/) · [SQLAlchemy 2.0 — Session Basics](https://docs.sqlalchemy.org/en/20/orm/session_basics.html)
