#python #sqlalchemy #orm #performance #n-plus-1

## Chargement paresseux par défaut

Par défaut (`lazy="select"`), une relation n'est **pas** chargée avec l'objet. Le premier accès à `user.articles` déclenche une requête :

```python
users = session.scalars(select(User)).all()     # 1 requête
for user in users:
    print(user.name, len(user.articles))         # 1 requête par utilisateur
```

## Le problème N+1

Avec 100 utilisateurs, la boucle émet **1 + 100** requêtes : une pour la liste, puis une par utilisateur. Chaque requête est rapide, mais leur nombre fait exploser le temps de réponse, surtout quand la base est sur une autre machine (chaque requête paie un aller-retour réseau).

Le problème est invisible à la lecture du code : rien dans `user.articles` ne ressemble à une requête. `echo=True` (voir [[SQLAlchemy 03 — Engine & sessions]]) le rend évident : la même requête défile cent fois.

## Charger en avance : `selectinload` et `joinedload`

On indique dans la requête quelles relations charger tout de suite :

```python
from sqlalchemy.orm import selectinload, joinedload

users = session.scalars(
    select(User).options(selectinload(User.articles))
).all()                                          # 2 requêtes au total, quel que soit le nombre d'utilisateurs
```

| Stratégie | SQL émis | À utiliser pour |
|---|---|---|
| `selectinload` | une 2ᵉ requête `... WHERE author_id IN (1, 2, 3, ...)` | les **collections** (un-à-plusieurs, plusieurs-à-plusieurs) : le choix par défaut |
| `joinedload` | un `LEFT OUTER JOIN` dans la même requête | les relations **plusieurs-à-un** (`article.author`) : une seule ligne jointe par objet |

```python
articles = session.scalars(
    select(Article).options(joinedload(Article.author))
).all()                                          # 1 requête, auteur joint
```

> [!warning] `joinedload` sur une collection exige `.unique()`
> Une jointure vers une collection renvoie une ligne par article : l'utilisateur apparaît plusieurs fois. SQLAlchemy refuse de renvoyer ces doublons et lève une erreur tant qu'on n'appelle pas `.unique()` :
> ```python
> session.scalars(select(User).options(joinedload(User.articles))).unique().all()
> ```
> C'est une raison de plus de préférer `selectinload` pour les collections.

Les options se chaînent pour charger plusieurs niveaux :

```python
select(User).options(selectinload(User.articles).selectinload(Article.tags))
```

## Stratégie fixée dans le modèle

Si une relation est presque toujours utilisée, la stratégie peut être déclarée une fois pour toutes :

```python
articles: Mapped[list["Article"]] = relationship(back_populates="author", lazy="selectin")
```

Une option dans la requête reste prioritaire sur ce réglage.

## Interdire le chargement paresseux : `raiseload`

Pour **détecter** les N+1 plutôt que les subir, on peut faire échouer tout chargement paresseux :

```python
select(User).options(selectinload(User.articles), raiseload("*"))   # toute autre relation lève une erreur

articles: Mapped[list["Article"]] = relationship(lazy="raise")      # ou dans le modèle
```

L'accès à une relation non chargée lève alors une `InvalidRequestError` au lieu d'émettre une requête silencieuse. C'est utile en test, et indispensable en asynchrone, où le chargement paresseux est de toute façon impossible (voir [[SQLAlchemy 07 — SQLAlchemy asynchrone]]).

## Sérialisation et session fermée

Une API qui sérialise un objet avec Pydantic après avoir fermé la session accède aux relations trop tard : l'objet est détaché et le chargement paresseux échoue (`DetachedInstanceError`). La solution est la même : charger en avance avec `selectinload` ou `joinedload` **avant** de fermer la session. Voir [[Pydantic 14 — Pydantic + SQLAlchemy ORM]].

## Prérequis & suite

- [[SQLAlchemy — Index des fiches]] ← retour à l'index du module
- [[SQLAlchemy 05 — Relations]] ← fiche précédente
- [[SQL 06 — JOIN]] ← ce que fait `joinedload` en SQL
- [[SQLAlchemy 07 — SQLAlchemy asynchrone]] ← suite

Sources : [SQLAlchemy 2.0 — Relationship Loading Techniques](https://docs.sqlalchemy.org/en/20/orm/queryguide/relationships.html)
