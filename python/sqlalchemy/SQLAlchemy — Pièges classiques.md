#python #sqlalchemy #pièges #erreurs #debugging

## 🪤 Piège 1 — Compter sur `create_all` pour ajouter une colonne

```python
class User(Base):
    # ...
    email: Mapped[str | None]       # colonne ajoutée au modèle

Base.metadata.create_all(engine)    # ❌ table déjà existante : rien ne change
# sqlite3.OperationalError: no such column: users.email
```

> [!tip] Correction
> `create_all` ne crée que les tables absentes. Pour modifier une table existante, générer une migration : `alembic revision --autogenerate`, puis `alembic upgrade head`. Voir [[SQLAlchemy 08 — Migrations avec Alembic]].

---

## 🪤 Piège 2 — `create_all` avant d'importer les modèles

```python
from db import Base, engine
Base.metadata.create_all(engine)    # ❌ models.py jamais importé : aucune table créée, aucune erreur
```

> [!tip] Correction
> Importer le module des modèles avant l'appel (`import models`), pour que les classes soient enregistrées dans `Base.metadata`. Voir [[SQLAlchemy 02 — Modèles déclaratifs]].

---

## 🪤 Piège 3 — Lire un objet après la fermeture de la session

```python
with SessionLocal() as session:
    user = session.get(User, 1)
    session.commit()

print(user.name)        # ❌ DetachedInstanceError : attributs expirés par le commit
print(user.articles)    # ❌ même erreur : chargement paresseux sans session
```

> [!tip] Correction
> Lire ce dont on a besoin avant de fermer la session, créer la fabrique avec `expire_on_commit=False`, et charger les relations en avance (`selectinload`). Voir [[SQLAlchemy 03 — Engine & sessions]].

---

## 🪤 Piège 4 — Une requête par objet dans une boucle (N+1)

```python
for user in session.scalars(select(User)):
    print(len(user.articles))       # ❌ une requête SELECT par utilisateur
```

> [!tip] Correction
> `select(User).options(selectinload(User.articles))` : deux requêtes au total. Activer `echo=True` pour repérer la même requête répétée. Voir [[SQLAlchemy 06 — Chargement des relations & N+1]].

---

## 🪤 Piège 5 — `joinedload` sur une collection sans `.unique()`

```python
session.scalars(select(User).options(joinedload(User.articles))).all()
# ❌ InvalidRequestError : la jointure renvoie un utilisateur par article
```

> [!tip] Correction
> Ajouter `.unique()` avant `.all()`, ou utiliser `selectinload`, mieux adapté aux collections.

---

## 🪤 Piège 6 — `execute()` là où il fallait `scalars()`

```python
users = session.execute(select(User)).all()
users[0].name          # ❌ AttributeError : users[0] est une ligne (User,), pas un User
```

> [!tip] Correction
> `session.scalars(select(User)).all()` pour une liste d'objets. Garder `execute()` pour les requêtes sur plusieurs colonnes. Voir [[SQLAlchemy 04 — Requêtes & CRUD]].

---

## 🪤 Piège 7 — Construire du SQL avec une f-string

```python
session.execute(text(f"SELECT * FROM users WHERE name = '{nom}'"))   # ❌ injection SQL
```

> [!tip] Correction
> Paramètre nommé : `text("... WHERE name = :n")` avec `{"n": nom}`. Avec `select().where(User.name == nom)`, la valeur est toujours liée.

---

## 🪤 Piège 8 — `is None` ou `== None` dans un filtre

```python
select(User).where(User.age is None)    # ❌ Python évalue `is` tout de suite : where(False), aucun résultat
```

> [!tip] Correction
> `User.age.is_(None)` (ou `User.age == None`, qui fonctionne mais déclenche les avertissements des linters). `is` ne peut pas être surchargé et compare l'objet colonne lui-même à `None`.

---

## 🪤 Piège 9 — Chargement paresseux en asynchrone

```python
user = await session.get(User, 1)
for a in user.articles:     # ❌ MissingGreenlet
    ...
```

> [!tip] Correction
> Charger en avance (`selectinload`), ou `await user.awaitable_attrs.articles` avec `AsyncAttrs`. Créer la fabrique avec `expire_on_commit=False`. Voir [[SQLAlchemy 07 — SQLAlchemy asynchrone]].

---

## 🪤 Piège 10 — Appliquer un renommage autogénéré sans le relire

```python
def upgrade() -> None:
    with op.batch_alter_table("users") as batch_op:
        batch_op.add_column(sa.Column("full_name", sa.String()))
        batch_op.drop_column("name")       # ❌ toute la colonne et ses données disparaissent
```

> [!tip] Correction
> Alembic ne détecte pas les renommages. Remplacer les deux lignes par `batch_op.alter_column("name", new_column_name="full_name")`, et relire chaque script généré.

---

## 🪤 Piège 11 — Supprimer un parent sans cascade

```python
user = session.get(User, 1)
session.delete(user)
session.commit()   # ❌ IntegrityError : l'ORM tente de mettre articles.author_id à NULL (colonne NOT NULL)
```

> [!tip] Correction
> Déclarer `cascade="all, delete-orphan"` sur `relationship()` si les enfants doivent disparaître avec le parent, ou `ondelete="CASCADE"` + `passive_deletes=True` pour laisser la base s'en charger. Sous SQLite, activer `PRAGMA foreign_keys = ON`. Voir [[SQLAlchemy 05 — Relations]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Colonne ajoutée, `create_all` relancé | Migration Alembic |
| `create_all` sans import des modèles | `import models` avant l'appel |
| Objet lu après fermeture de session | Lire avant, `expire_on_commit=False`, chargement en avance |
| N+1 dans une boucle | `selectinload` |
| `joinedload` de collection sans `.unique()` | `.unique()` ou `selectinload` |
| `execute()` pour des objets | `scalars()` |
| f-string dans `text()` | Paramètre nommé `:n` |
| `where(col is None)` | `col.is_(None)` |
| Relation paresseuse en asynchrone | `selectinload`, `awaitable_attrs` |
| Renommage autogénéré appliqué tel quel | `alter_column(..., new_column_name=...)` |
| Suppression d'un parent sans cascade | `cascade="all, delete-orphan"` ou `ondelete="CASCADE"` |
