#python #sqlalchemy #orm #relations

## Un-à-plusieurs : un utilisateur, plusieurs articles

```python
from sqlalchemy import ForeignKey, String
from sqlalchemy.orm import Mapped, mapped_column, relationship

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(50))

    articles: Mapped[list["Article"]] = relationship(back_populates="author")

class Article(Base):
    __tablename__ = "articles"
    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str]
    author_id: Mapped[int] = mapped_column(ForeignKey("users.id"))

    author: Mapped["User"] = relationship(back_populates="articles")
```

Deux éléments distincts :

- la **clé étrangère** `author_id` est une vraie colonne, créée dans la table `articles` ;
- `relationship()` n'est pas une colonne : c'est un attribut Python qui charge les objets liés (`user.articles`, `article.author`).

`back_populates` relie les deux côtés : ajouter un article à `user.articles` renseigne aussi `article.author`, avant même le commit.

```python
with SessionLocal.begin() as session:
    alice = User(name="alice", articles=[Article(title="Premier"), Article(title="Second")])
    session.add(alice)               # les deux articles sont ajoutés avec elle
```

> [!info] Noms entre guillemets
> `Mapped[list["Article"]]` : la classe `Article` n'est pas encore définie quand `User` est lue, d'où la chaîne. SQLAlchemy résout le nom plus tard, une fois toutes les classes déclarées.

## Plusieurs-à-un facultatif

Le côté `Article.author` est un plusieurs-à-un. Si un article peut exister sans auteur, la nullabilité s'exprime comme pour toute colonne :

```python
author_id: Mapped[int | None] = mapped_column(ForeignKey("users.id"))
author: Mapped["User | None"] = relationship(back_populates="articles")
```

## Plusieurs-à-plusieurs : table d'association

Un article a plusieurs tags, un tag concerne plusieurs articles. La table d'association ne contient que les deux clés étrangères ; on la déclare avec `Table` (Core) et non comme une classe :

```python
from sqlalchemy import Column, Table

article_tag = Table(
    "article_tag",
    Base.metadata,
    Column("article_id", ForeignKey("articles.id"), primary_key=True),
    Column("tag_id", ForeignKey("tags.id"), primary_key=True),
)

class Article(Base):
    # ...
    tags: Mapped[list["Tag"]] = relationship(secondary=article_tag, back_populates="articles")

class Tag(Base):
    __tablename__ = "tags"
    id: Mapped[int] = mapped_column(primary_key=True)
    label: Mapped[str] = mapped_column(unique=True)
    articles: Mapped[list["Article"]] = relationship(secondary=article_tag, back_populates="tags")
```

`article.tags.append(tag)` insère la ligne d'association, `article.tags.remove(tag)` la supprime : on ne manipule jamais `article_tag` à la main. La clé primaire composée empêche les doublons.

> [!tip] Association avec des données : l'objet d'association
> Si le lien porte une information (date d'ajout, rôle, quantité), la table d'association devient une classe mappée à part entière, reliée aux deux autres par deux relations un-à-plusieurs. `secondary` n'est alors plus utilisé.

## Cascades : que deviennent les enfants ?

Par défaut (`cascade="save-update, merge"`), ajouter un utilisateur à la session ajoute aussi ses articles, mais le **supprimer ne supprime pas** ses articles : SQLAlchemy met leur `author_id` à `NULL`, ce qui échoue si la colonne est `NOT NULL`.

```python
articles: Mapped[list["Article"]] = relationship(
    back_populates="author",
    cascade="all, delete-orphan",
)
```

| Option | Effet |
|---|---|
| `all` | regroupe `save-update, merge, refresh-expire, expunge, delete` : supprimer le parent supprime les enfants |
| `delete-orphan` | un enfant retiré de la collection (`user.articles.remove(a)`) est supprimé, même si le parent reste |

`delete-orphan` convient quand l'enfant n'a aucun sens sans son parent (lignes d'une commande). Pour des objets qui peuvent changer de parent, s'en tenir à `delete`.

## Cascade ORM ou cascade de la base

```python
author_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"))

articles: Mapped[list["Article"]] = relationship(
    back_populates="author",
    cascade="all, delete",
    passive_deletes=True,
)
```

- `ondelete="CASCADE"` écrit `ON DELETE CASCADE` dans la table : c'est la base qui supprime les enfants, y compris pour un `DELETE` exécuté hors de Python.
- `passive_deletes=True` dit à l'ORM de ne pas charger les enfants pour les supprimer un par un : il laisse la base faire.

Sans `passive_deletes`, supprimer un utilisateur qui a 10 000 articles commence par un `SELECT` de ces 10 000 articles.

> [!warning] SQLite et les clés étrangères
> SQLite n'applique les contraintes de clé étrangère (dont `ON DELETE CASCADE`) que si `PRAGMA foreign_keys = ON` est exécuté sur **chaque** connexion (voir [[SQLite 02 — SQLite avec Python]]). Avec SQLAlchemy, un écouteur d'événement s'en charge à l'ouverture de chaque connexion du pool :
> ```python
> from sqlalchemy import event
>
> @event.listens_for(engine, "connect")
> def activer_fk(dbapi_conn, _record):
>     cur = dbapi_conn.cursor()
>     cur.execute("PRAGMA foreign_keys = ON")
>     cur.close()
> ```

## Prérequis & suite

- [[SQLAlchemy — Index des fiches]] ← retour à l'index du module
- [[SQLAlchemy 04 — Requêtes & CRUD]] ← fiche précédente
- [[SQL 06 — JOIN]] ← prérequis : clés étrangères et jointures
- [[SQLAlchemy 06 — Chargement des relations & N+1]] ← suite : comment `user.articles` est chargé

Sources : [Stéphane Robert — SQLAlchemy, l'ORM Python](https://www.stephane-robert.info/docs/developper/programmation/python/sqlachemy-1/) · [SQLAlchemy 2.0 — Basic Relationship Patterns](https://docs.sqlalchemy.org/en/20/orm/basic_relationships.html) · [Cascades](https://docs.sqlalchemy.org/en/20/orm/cascades.html)
