#python #sqlalchemy #alembic #migrations

## Le problème : faire évoluer un schéma existant

`Base.metadata.create_all()` crée les tables absentes mais ne modifie jamais une table existante (voir [[SQLAlchemy 02 — Modèles déclaratifs]]). Dès qu'une base contient des données, ajouter une colonne ou renommer une table demande un `ALTER TABLE`, appliqué dans le même ordre sur chaque poste de développement, en test et en production.

Une **migration** est un script versionné qui fait passer le schéma d'une version à la suivante (`upgrade`) et sait revenir en arrière (`downgrade`). **Alembic**, écrit par l'auteur de SQLAlchemy, gère ces scripts.

## Installation et initialisation

```bash
pip install alembic              # version 1.20 en décembre 2026
alembic init alembic
```

```text
projet/
├── alembic.ini                  # configuration (URL de la base, journaux)
├── alembic/
│   ├── env.py                   # branche Alembic sur vos modèles
│   ├── script.py.mako           # gabarit des scripts de migration
│   └── versions/                # une migration par fichier
├── db.py
└── models.py
```

D'autres gabarits existent : `alembic init --template async alembic` pour un moteur asynchrone (voir [[SQLAlchemy 07 — SQLAlchemy asynchrone]]), `--template pyproject` pour placer la configuration dans `pyproject.toml`. `alembic list_templates` les liste.

## Brancher Alembic sur les modèles

Dans `alembic.ini`, l'URL de la base :

```ini
sqlalchemy.url = sqlite:///app.db
```

Dans `alembic/env.py`, le catalogue des tables, pour que l'autogénération compare les modèles à la base :

```python
from db import Base
import models                           # enregistre les classes dans Base.metadata

target_metadata = Base.metadata
```

Et, pour SQLite, dans la fonction `run_migrations_online()` :

```python
context.configure(
    connection=connection,
    target_metadata=target_metadata,
    render_as_batch=True,               # indispensable avec SQLite
)
```

> [!warning] SQLite et `ALTER TABLE`
> SQLite ne sait presque rien modifier avec `ALTER TABLE` : ni changer le type d'une colonne, ni la supprimer sur les anciennes versions, ni ajouter une contrainte. Avec `render_as_batch=True`, Alembic génère des blocs `batch_alter_table` qui recréent la table (nouvelle table, copie des données, suppression de l'ancienne, renommage). Sur PostgreSQL ou MySQL, ce mode émet des `ALTER` ordinaires : on peut le laisser activé partout.

## Première migration

```bash
alembic revision --autogenerate -m "tables users et articles"
alembic upgrade head
```

- `revision --autogenerate` compare `Base.metadata` à la base réelle et écrit un script dans `alembic/versions/`.
- `upgrade head` applique toutes les migrations jusqu'à la plus récente.
- Alembic crée une table `alembic_version` qui contient l'identifiant de la révision appliquée.

> [!warning] Retirer `create_all` du code
> Une fois Alembic en place, c'est lui qui crée les tables. Garder `Base.metadata.create_all()` au démarrage crée des tables hors migrations, et la migration suivante échoue parce que la table existe déjà.

## Faire évoluer le schéma

On ajoute `email: Mapped[str | None]` au modèle `User`, puis :

```bash
alembic revision --autogenerate -m "ajout email"
```

Le script généré :

```python
def upgrade() -> None:
    with op.batch_alter_table("users", schema=None) as batch_op:
        batch_op.add_column(sa.Column("email", sa.String(), nullable=True))

def downgrade() -> None:
    with op.batch_alter_table("users", schema=None) as batch_op:
        batch_op.drop_column("email")
```

**Relire le script** avant de l'appliquer, puis `alembic upgrade head`.

## Ce que l'autogénération ne voit pas

| Détecté | Non détecté ou mal interprété |
|---|---|
| tables et colonnes ajoutées ou supprimées | **renommage** de table ou de colonne : vu comme une suppression + un ajout |
| changement de nullabilité | contraintes sans nom |
| changement de type (par défaut depuis Alembic 1.12) | changement de `server_default` (désactivé par défaut) |
| index, contraintes uniques nommées, clés étrangères | certains types spéciaux (`Enum` sur une base sans ENUM natif) |

> [!warning] Un renommage autogénéré efface les données
> Renommer `name` en `full_name` dans le modèle produit `drop_column("name")` puis `add_column("full_name")` : appliqué tel quel, le script supprime toute la colonne et son contenu. Remplacer ces deux lignes par `batch_op.alter_column("name", new_column_name="full_name")`.

## Nommer les contraintes

Sans nom, une contrainte reçoit un nom choisi par la base, différent d'un moteur à l'autre, et Alembic ne peut pas la retrouver pour la supprimer. La documentation recommande une convention de nommage sur la `MetaData` de `Base` :

```python
from sqlalchemy import MetaData
from sqlalchemy.orm import DeclarativeBase

convention = {
    "ix": "ix_%(column_0_label)s",
    "uq": "uq_%(table_name)s_%(column_0_name)s",
    "ck": "ck_%(table_name)s_%(constraint_name)s",
    "fk": "fk_%(table_name)s_%(column_0_name)s_%(referred_table_name)s",
    "pk": "pk_%(table_name)s",
}

class Base(DeclarativeBase):
    metadata = MetaData(naming_convention=convention)
```

À mettre en place **dès le début** du projet : l'ajouter plus tard renomme toutes les contraintes existantes.

## Commandes courantes

| Commande | Effet |
|---|---|
| `alembic upgrade head` | appliquer toutes les migrations en attente |
| `alembic upgrade +1` | appliquer la migration suivante seulement |
| `alembic downgrade -1` | annuler la dernière migration |
| `alembic downgrade base` | tout annuler (schéma vide) |
| `alembic current` | révision actuellement appliquée |
| `alembic history --verbose` | liste des révisions |
| `alembic heads` | révisions terminales (plusieurs = branches à fusionner) |
| `alembic merge -m "fusion" heads` | fusionner deux branches |
| `alembic upgrade head --sql > migration.sql` | écrire le SQL sans l'exécuter (mode hors ligne, pour un DBA) |

> [!warning] `downgrade` peut détruire des données
> Annuler un `add_column` supprime la colonne et ce qu'elle contient. En production, on corrige une erreur par une **nouvelle** migration plutôt que par un `downgrade`.

## Deux développeurs, deux migrations

Deux branches Git qui créent chacune une migration à partir de la même révision produisent deux « têtes » : `alembic upgrade head` refuse de choisir. `alembic merge heads` crée une révision de fusion dont le `down_revision` est un tuple des deux parents.

## En production

- Générer et relire les migrations en développement, les committer avec le code.
- En production, n'exécuter que `alembic upgrade head`, de préférence depuis la CI/CD et **après une sauvegarde** de la base.
- Ne pas laisser l'URL de production avec son mot de passe dans `alembic.ini` : la lire dans `env.py` depuis une variable d'environnement (`os.environ["DATABASE_URL"]`). Voir [[Secrets — Index des fiches]].

## Prérequis & suite

- [[SQLAlchemy — Index des fiches]] ← retour à l'index du module
- [[SQLAlchemy 07 — SQLAlchemy asynchrone]] ← fiche précédente
- [[SQL 11 — Modifier les données]] ← prérequis : `ALTER TABLE`, contraintes
- [[FastAPI 09 — Configuration & déploiement]] ← appliquer les migrations au déploiement

Sources : [Stéphane Robert — Alembic : gérer les migrations SQLAlchemy](https://www.stephane-robert.info/docs/developper/programmation/python/sqlachemy-2/) · [Alembic — Tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html) · [Auto Generating Migrations](https://alembic.sqlalchemy.org/en/latest/autogenerate.html) · [Running "Batch" Migrations for SQLite](https://alembic.sqlalchemy.org/en/latest/batch.html) · [The Importance of Naming Constraints](https://alembic.sqlalchemy.org/en/latest/naming.html)
