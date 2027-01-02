#python #sqlalchemy #orm #bdd

## Le problème : du SQL en chaînes de caractères

Avec `sqlite3` (voir [[SQLite 02 — SQLite avec Python]]), chaque requête est une chaîne SQL et chaque résultat un tuple. Ça va pour un script, mais sur une application entière :

- les noms de tables et de colonnes sont répétés partout sous forme de texte, sans vérification ;
- les tuples perdent le nom des colonnes (`row[2]` au lieu de `user.email`) ;
- changer de base (SQLite → PostgreSQL) oblige à relire les requêtes qui utilisent des syntaxes propres au moteur.

Un **ORM** (*Object-Relational Mapper*) fait correspondre une classe Python à une table, une instance à une ligne et un attribut à une colonne. SQLAlchemy génère le SQL adapté au moteur utilisé.

## Deux niveaux : Core et ORM

| | Core | ORM |
|---|---|---|
| Unité manipulée | `Table`, lignes (`Row`) | classes, objets |
| Requêtes | `select(table)` | `select(User)` |
| Exécution | `Connection` | `Session` |
| Usage typique | requêtes analytiques, scripts d'import, SQL proche du moteur | logique applicative, relations entre objets |

L'ORM est construit **au-dessus** de Core : les deux partagent la même fonction `select()` et le même moteur (`Engine`). Ce module couvre l'ORM, qui est l'usage courant dans une application.

> [!info] SQLAlchemy 2.0, « style 2.0 »
> Depuis la version 2.0, l'API recommandée est la même pour Core et l'ORM : `select()` exécuté par `session.execute()` ou `session.scalars()`. Les anciens tutoriels utilisent `session.query(User)`, `declarative_base()` et `Column(Integer)` : ce code fonctionne encore, mais c'est l'API **legacy**. Toutes les fiches de ce module utilisent le style 2.0.

## Installation

```bash
pip install sqlalchemy            # ou : uv add sqlalchemy
python -c "import sqlalchemy; print(sqlalchemy.__version__)"
```

SQLite est pris en charge sans rien installer de plus. Pour un autre moteur, il faut un **pilote** (DBAPI) :

| Moteur | Pilote à installer | URL de connexion |
|---|---|---|
| SQLite | aucun (module `sqlite3` de Python) | `sqlite:///app.db` |
| PostgreSQL | `psycopg[binary]` (psycopg 3) | `postgresql+psycopg://user:mdp@hote/base` |
| MySQL / MariaDB | `pymysql` | `mysql+pymysql://user:mdp@hote/base` |

L'URL suit toujours la forme `dialecte+pilote://utilisateur:mot_de_passe@hôte:port/base`.

> [!warning] SQLite : trois ou quatre barres obliques
> `sqlite:///app.db` désigne un chemin **relatif** (3 barres), `sqlite:////var/data/app.db` un chemin **absolu** (4 barres). `sqlite://` sans chemin crée une base en mémoire, perdue à la fin du programme.

## Versions : 2.0 et 2.1

La série actuelle est la **2.1** (2.1.10, décembre 2026). La 2.0 est encore maintenue. Le code de ce module fonctionne sur les deux. Ce qui change avec la 2.1 :

- Python 3.11 minimum (la 2.0 accepte 3.7+) ;
- pour PostgreSQL, le pilote par défaut devient psycopg 3 : une URL `postgresql://` sans pilote explicite n'utilise plus psycopg2 ;
- `greenlet`, nécessaire au mode asynchrone, ne s'installe plus automatiquement (voir [[SQLAlchemy 07 — SQLAlchemy asynchrone]]).

> [!tip] Figer la version
> Dans un projet, figer la version (`sqlalchemy==2.1.10` dans les dépendances, ou un fichier de verrouillage `uv.lock`) évite qu'une mise à jour change un comportement sans prévenir. Voir [[Outillage Python 05 — uv]].

## Structure d'un petit projet

```text
projet/
├── db.py          # engine, fabrique de sessions, classe Base
├── models.py      # classes mappées (User, Article…)
└── main.py        # code applicatif
```

Séparer `db.py` et `models.py` évite les imports circulaires : les modèles importent `Base` depuis `db.py`, et le code applicatif importe les deux.

## Prérequis & suite

- [[SQLAlchemy — Index des fiches]] ← retour à l'index du module
- [[SQL — Index des fiches]] ← prérequis : SQL (SELECT, JOIN, clés étrangères)
- [[OOP Python — Index des fiches]] ← prérequis : classes et attributs
- [[SQL 12 — SQL + Python]] ← aperçu de `create_engine` et `text()` avec Pandas
- [[SQLAlchemy 02 — Modèles déclaratifs]] ← suite

Sources : [Stéphane Robert — SQLAlchemy, l'ORM Python](https://www.stephane-robert.info/docs/developper/programmation/python/sqlachemy-1/) · [SQLAlchemy 2.0 — ORM Quick Start](https://docs.sqlalchemy.org/en/20/orm/quickstart.html) · [What's New in SQLAlchemy 2.1](https://docs.sqlalchemy.org/en/21/changelog/migration_21.html)
