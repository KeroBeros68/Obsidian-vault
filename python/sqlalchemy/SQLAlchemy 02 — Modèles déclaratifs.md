#python #sqlalchemy #orm #modèles

## Une classe = une table

```python
# db.py
from sqlalchemy.orm import DeclarativeBase

class Base(DeclarativeBase):
    pass
```

```python
# models.py
from datetime import datetime
from sqlalchemy import String, func
from sqlalchemy.orm import Mapped, mapped_column
from db import Base

class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50), index=True)
    email: Mapped[str] = mapped_column(String(120), unique=True)
    age: Mapped[int | None]
    created_at: Mapped[datetime] = mapped_column(server_default=func.now())

    def __repr__(self) -> str:
        return f"User(id={self.id!r}, name={self.name!r})"
```

- `Base` hérite de `DeclarativeBase` : toutes les classes qui en héritent sont enregistrées dans `Base.metadata`, le catalogue des tables.
- `__tablename__` donne le nom de la table.
- `Mapped[...]` déclare une colonne et son type Python. SQLAlchemy en déduit le type SQL : `int` → `INTEGER`, `str` → `VARCHAR`, `datetime` → `DATETIME`, etc.
- `mapped_column(...)` précise ce que l'annotation seule ne dit pas : clé primaire, longueur, index, unicité, valeur par défaut.

Une colonne sans option n'a pas besoin de `mapped_column()` : `age: Mapped[int | None]` suffit.

## La nullabilité vient de l'annotation

| Annotation | Colonne SQL |
|---|---|
| `Mapped[str]` | `NOT NULL` |
| `Mapped[str \| None]` ou `Mapped[Optional[str]]` | accepte `NULL` |

C'est le même raisonnement que pour les annotations ordinaires (voir [[Typing 03 — Optional, Union & None]]) : `None` doit apparaître dans le type pour être autorisé.

> [!warning] Ancienne syntaxe
> ```python
> from sqlalchemy import Column, Integer
> id = Column(Integer, primary_key=True)        # style 1.x
> ```
> Cette forme fonctionne encore mais n'est pas typée : l'éditeur et mypy voient `Column[int]` au lieu de `int`. C'est la syntaxe de [[Pydantic 14 — Pydantic + SQLAlchemy ORM]] ; dans un nouveau code, préférer `Mapped` et `mapped_column`.

## Valeur par défaut : côté Python ou côté base

```python
from sqlalchemy import func

actif: Mapped[bool] = mapped_column(default=True)                    # calculée par Python à l'INSERT
cree_le: Mapped[datetime] = mapped_column(server_default=func.now())  # écrite dans le DDL : DEFAULT CURRENT_TIMESTAMP
```

| | `default=` | `server_default=` |
|---|---|---|
| Qui calcule la valeur | SQLAlchemy, au moment de l'INSERT | la base de données |
| Présent dans le `CREATE TABLE` | non | oui |
| S'applique aux INSERT faits hors de Python | non | oui |

## Créer les tables

```python
# main.py
from db import Base, engine
import models                      # enregistre les classes dans Base.metadata

Base.metadata.create_all(engine)   # CREATE TABLE pour chaque table absente
```

> [!warning] Importer les modèles avant `create_all`
> `create_all` ne connaît que les classes déjà importées. Si `models.py` n'est pas importé, `Base.metadata` est vide et aucune table n'est créée, sans aucune erreur.

> [!warning] `create_all` ne modifie jamais une table existante
> Une table déjà présente est ignorée. Ajouter une colonne au modèle puis relancer `create_all` ne change rien dans la base, et la première requête échoue sur une colonne inconnue. Pour faire évoluer un schéma, il faut des migrations : voir [[SQLAlchemy 08 — Migrations avec Alembic]].

## Prérequis & suite

- [[SQLAlchemy — Index des fiches]] ← retour à l'index du module
- [[SQLAlchemy 01 — ORM, Core & installation]] ← fiche précédente
- [[Typing — Index des fiches]] ← prérequis : annotations de type
- [[SQLAlchemy 03 — Engine & sessions]] ← suite

Sources : [Stéphane Robert — SQLAlchemy, l'ORM Python](https://www.stephane-robert.info/docs/developper/programmation/python/sqlachemy-1/) · [SQLAlchemy 2.0 — ORM Quick Start](https://docs.sqlalchemy.org/en/20/orm/quickstart.html) · [Declarative Mapping](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html)
