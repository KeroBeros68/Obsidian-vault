#python #sqlalchemy #orm #crud #select

## Créer

```python
with SessionLocal.begin() as session:
    session.add(User(name="alice", email="alice@exemple.org"))
    session.add_all([
        User(name="bob", email="bob@exemple.org", age=31),
        User(name="carol", email="carol@exemple.org", age=27),
    ])
```

Après le flush, l'objet reçoit sa clé primaire : `user.id` est renseigné.

## Lire

### Par clé primaire : `session.get()`

```python
user = session.get(User, 1)      # None si la ligne n'existe pas
```

`get()` regarde d'abord dans l'identity map de la session : si l'objet y est déjà, aucune requête n'est émise.

### Par critères : `select()`

```python
from sqlalchemy import select

stmt = select(User).where(User.age >= 18).order_by(User.name)
for user in session.scalars(stmt):
    print(user.name)
```

`select()` construit la requête, `session.scalars()` l'exécute et renvoie directement les objets `User`.

| Méthode | Renvoie |
|---|---|
| `session.scalars(stmt).all()` | une liste d'objets `User` |
| `session.scalars(stmt).first()` | le premier objet, ou `None` |
| `session.scalars(stmt).one()` | exactement un objet, sinon exception |
| `session.scalar(stmt)` / `scalars(stmt).one_or_none()` | un objet ou `None`, exception s'il y en a plusieurs |
| `session.execute(stmt).all()` | une liste de `Row` (tuples nommés) |

> [!warning] `execute()` renvoie des lignes, pas des objets
> `session.execute(select(User)).all()` donne `[(User(...),), (User(...),)]` : chaque élément est une ligne d'un seul élément. Utiliser `scalars()` quand la requête sélectionne une seule entité, `execute()` quand elle sélectionne plusieurs colonnes (`select(User.name, User.age)`).

### Filtres et options courants

```python
select(User).where(User.name == "alice")
select(User).where(User.age.between(18, 30), User.email.like("%@exemple.org"))
select(User).where(User.name.in_(["alice", "bob"]))
select(User).where(User.age.is_(None))            # IS NULL (et non == None)
select(User).filter_by(name="alice")              # forme courte, égalités seulement
select(User).order_by(User.age.desc()).limit(10).offset(20)
```

Plusieurs arguments dans `where()` sont combinés par `AND`. Pour `OR` : `from sqlalchemy import or_`, puis `where(or_(User.age < 18, User.age > 65))`.

### Compter et agréger

```python
from sqlalchemy import func

total = session.scalar(select(func.count()).select_from(User))
par_age = session.execute(
    select(User.age, func.count()).group_by(User.age)
).all()                                       # [(27, 1), (31, 1), (None, 1)]
```

## Modifier

On modifie l'attribut, la session détecte le changement et émet l'`UPDATE` au commit :

```python
with SessionLocal.begin() as session:
    user = session.get(User, 1)
    user.email = "alice@nouveau.org"
```

## Supprimer

```python
with SessionLocal.begin() as session:
    user = session.get(User, 1)
    session.delete(user)
```

## Opérations en masse

Charger mille objets pour en modifier un attribut coûte mille objets en mémoire. Pour une modification en masse, envoyer directement une requête `UPDATE` ou `DELETE` :

```python
from sqlalchemy import update, delete

session.execute(update(User).where(User.age.is_(None)).values(age=0))
session.execute(delete(User).where(User.email.like("%@spam.example")))
session.commit()
```

> [!warning] Les requêtes en masse contournent la logique ORM
> `delete(User)` n'applique pas les cascades définies sur les relations (voir [[SQLAlchemy 05 — Relations]]) : seules les contraintes `ON DELETE` de la base s'appliquent. Utiliser `session.delete(obj)` quand les cascades ORM comptent.

## SQL brut et injections

Pour une requête que l'ORM exprime mal, `text()` exécute du SQL écrit à la main. Les valeurs passent **toujours** par des paramètres nommés :

```python
from sqlalchemy import text

session.execute(text("SELECT * FROM users WHERE name = :n"), {"n": nom})          # ✅ paramètre lié
session.execute(text(f"SELECT * FROM users WHERE name = '{nom}'"))                  # ❌ injection SQL
```

Avec `select().where(User.name == nom)`, la valeur est toujours liée : l'ORM protège des injections tant qu'on ne construit pas de SQL par concaténation.

> [!info] `session.query()` : l'API legacy
> `session.query(User).filter_by(name="alice").first()` est l'ancienne forme. Elle fonctionne toujours, mais la documentation la classe comme legacy depuis la 2.0. Pour traduire un ancien code : `query(X).filter(...)` → `select(X).where(...)`, puis `session.scalars(...)`.

## Prérequis & suite

- [[SQLAlchemy — Index des fiches]] ← retour à l'index du module
- [[SQLAlchemy 03 — Engine & sessions]] ← fiche précédente
- [[SQL 02 — WHERE & filtres]] ← équivalent SQL des filtres
- [[SQL 05 — GROUP BY & HAVING]] ← équivalent SQL des agrégations
- [[SQLAlchemy 05 — Relations]] ← suite

Sources : [Stéphane Robert — SQLAlchemy, l'ORM Python](https://www.stephane-robert.info/docs/developper/programmation/python/sqlachemy-1/) · [SQLAlchemy 2.0 — ORM Quick Start](https://docs.sqlalchemy.org/en/20/orm/quickstart.html) · [ORM-Enabled INSERT, UPDATE, and DELETE statements](https://docs.sqlalchemy.org/en/20/orm/queryguide/dml.html)
