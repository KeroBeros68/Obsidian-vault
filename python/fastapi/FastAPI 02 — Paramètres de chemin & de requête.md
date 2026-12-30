#python #fastapi #paramètres #validation

## Paramètres de chemin

Une variable entre accolades dans le chemin devient un paramètre de la fonction. Son annotation de type déclenche la conversion et la validation.

```python
@app.get("/serveurs/{serveur_id}")
def lire_serveur(serveur_id: int):
    return {"id": serveur_id}
```

```text
GET /serveurs/3     → {"id": 3}           (la chaîne "3" a été convertie en int)
GET /serveurs/abc   → 422, "type": "int_parsing"
```

## L'ordre des routes compte

Les routes sont testées **dans l'ordre de déclaration**. La première qui correspond gagne.

```python
# ❌ /utilisateurs/moi est capturé par la route précédente → 422 ("moi" n'est pas un int)
@app.get("/utilisateurs/{user_id}")
def lire_utilisateur(user_id: int): ...

@app.get("/utilisateurs/moi")
def lire_moi(): ...
```

```python
# ✅ la route fixe d'abord, la route paramétrée ensuite
@app.get("/utilisateurs/moi")
def lire_moi(): ...

@app.get("/utilisateurs/{user_id}")
def lire_utilisateur(user_id: int): ...
```

## Restreindre les valeurs avec un Enum

```python
from enum import StrEnum

class Environnement(StrEnum):
    dev = "dev"
    staging = "staging"
    prod = "prod"

@app.get("/serveurs/env/{env}")
def par_environnement(env: Environnement):
    if env is Environnement.prod:
        return {"env": env, "attention": "production"}
    return {"env": env.value}
```

Toute autre valeur donne un 422, et Swagger UI affiche une liste déroulante des valeurs permises. Rappel sur les énumérations : [[OOP Python 10 — Énumérations (Enum)]].

## Paramètres de requête (query string)

Tout paramètre de la fonction qui **n'apparaît pas dans le chemin** est lu dans la query string (`?cle=valeur&...`).

```python
@app.get("/serveurs")
def lister(env: str, skip: int = 0, limit: int = 10, actif: bool | None = None):
    ...
```

| Déclaration | Comportement |
|---|---|
| `env: str` | **Obligatoire** — absent → 422 `"type": "missing"` |
| `skip: int = 0` | Facultatif, valeur par défaut 0 |
| `actif: bool \| None = None` | Facultatif, `None` si absent |

```text
GET /serveurs?env=prod&limit=5&actif=yes
```

Pour un `bool`, FastAPI accepte `1`, `true`, `on`, `yes` (et leurs contraires), sans tenir compte de la casse.

> [!warning] `str | None` ne rend pas un paramètre facultatif
> C'est la **valeur par défaut** `= None` qui le rend facultatif. `q: str | None` sans défaut reste obligatoire : il accepte seulement `null`… qu'une query string ne peut pas exprimer.

## Valider plus finement : `Annotated` + `Path` / `Query`

La forme recommandée par la documentation officielle place les contraintes dans `Annotated` (voir [[Typing 09 — Annotated & metadata]]) :

```python
from typing import Annotated
from fastapi import FastAPI, Path, Query

@app.get("/serveurs/{serveur_id}")
def lire_serveur(serveur_id: Annotated[int, Path(ge=1, title="Identifiant du serveur")]):
    ...

@app.get("/recherche")
def rechercher(
    q: Annotated[str | None, Query(min_length=3, max_length=50)] = None,
    tags: Annotated[list[str] | None, Query()] = None,
    page: Annotated[int, Query(ge=1, le=1000)] = 1,
):
    ...
```

```text
GET /recherche?q=web&tags=prod&tags=linux   → tags = ["prod", "linux"]
```

| Contrainte | Types | Exemple |
|---|---|---|
| `gt`, `ge`, `lt`, `le` | Nombres | `Path(ge=1)`, `Query(gt=0, lt=10.5)` |
| `min_length`, `max_length` | Chaînes | `Query(max_length=50)` |
| `pattern` | Chaînes | `Query(pattern="^[a-z-]+$")` |
| `alias` | Tous | `Query(alias="item-query")` pour un nom invalide en Python |
| `deprecated=True` | Tous | Barré dans la documentation |

> [!warning] Une liste en query string exige `Query()` explicite
> Sans `Query()`, FastAPI interprète un paramètre `list[str]` comme un **corps de requête**, pas comme `?tags=a&tags=b`.

> [!info] Ancienne syntaxe encore rencontrée
> `q: str | None = Query(default=None, max_length=50)` fonctionne toujours et se voit dans beaucoup de code existant. La documentation recommande `Annotated` : la valeur par défaut reste une vraie valeur Python, et la fonction reste appelable normalement hors de FastAPI.

## Prérequis & suite

- [[FastAPI — Index des fiches]] ← retour à l'index du module
- [[FastAPI 01 — Première API]] ← fiche précédente du module
- [[Typing 09 — Annotated & metadata]] ← prérequis : le mécanisme `Annotated`
- [[Typing 03 — Optional, Union & None]] ← prérequis : `X | None`
- [[FastAPI 03 — Corps de requête & modèles de réponse]] ← suite

Sources : [FastAPI — Path Parameters](https://fastapi.tiangolo.com/tutorial/path-params/) · [Query Parameters](https://fastapi.tiangolo.com/tutorial/query-params/) · [Query Parameters and String Validations](https://fastapi.tiangolo.com/tutorial/query-params-str-validations/)
