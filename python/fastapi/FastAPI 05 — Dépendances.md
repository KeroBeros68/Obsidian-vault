#python #fastapi #dépendances #injection

## Le problème : du code répété dans chaque route

Pagination, connexion à la base, utilisateur courant : beaucoup de routes ont besoin des mêmes éléments. Plutôt que de les recopier, FastAPI propose l'**injection de dépendances** : une fonction déclare ce dont elle a besoin, FastAPI l'appelle et lui fournit le résultat.

```python
from typing import Annotated
from fastapi import Depends, FastAPI

def pagination(skip: int = 0, limit: int = 100) -> dict:
    return {"skip": skip, "limit": limit}

@app.get("/serveurs")
def lister(page: Annotated[dict, Depends(pagination)]):
    return list(serveurs.values())[page["skip"] : page["skip"] + page["limit"]]
```

Une dépendance est une fonction ordinaire. Ses propres paramètres sont résolus comme ceux d'une route : ici, `skip` et `limit` sont lus dans la query string et apparaissent dans la documentation de **chaque** route qui l'utilise.

> [!warning] Passer la fonction, ne pas l'appeler
> `Depends(pagination)` ✅ — `Depends(pagination())` ❌. C'est FastAPI qui appelle la dépendance, à chaque requête, avec les bons paramètres.

## Un alias réutilisable

```python
PageDep = Annotated[dict, Depends(pagination)]

@app.get("/serveurs")
def lister_serveurs(page: PageDep): ...

@app.get("/utilisateurs")
def lister_utilisateurs(page: PageDep): ...
```

C'est l'avantage concret de la forme `Annotated` (voir [[Typing 09 — Annotated & metadata]]) : le type et sa dépendance voyagent ensemble sous un seul nom.

## Dépendances en chaîne

Une dépendance peut elle-même dépendre d'autres dépendances. FastAPI résout l'arbre et **met en cache** le résultat de chaque dépendance pour la durée d'une requête.

```python
from fastapi import Header, HTTPException

def jeton(x_token: Annotated[str, Header()]) -> str:      # lit l'en-tête X-Token
    return x_token

def utilisateur_courant(token: Annotated[str, Depends(jeton)]) -> str:
    if token != "secret":
        raise HTTPException(status_code=401, detail="Jeton invalide")
    return "alice"

UtilisateurDep = Annotated[str, Depends(utilisateur_courant)]

@app.get("/profil")
def profil(user: UtilisateurDep):
    return {"utilisateur": user}
```

Une `HTTPException` levée dans une dépendance interrompt la requête avant même l'exécution de la route (voir [[FastAPI 04 — Erreurs & codes HTTP]]).

## Dépendances avec `yield` : ouvrir et refermer une ressource

Le code avant `yield` s'exécute avant la route, le code après une fois la réponse produite. C'est le motif d'une session de base de données :

```python
from sqlmodel import Session

def get_session():
    with Session(engine) as session:     # ouverte avant la route
        yield session                     # injectée dans la route
                                          # refermée après, même en cas d'erreur

SessionDep = Annotated[Session, Depends(get_session)]

@app.get("/heros/{hero_id}")
def lire_hero(hero_id: int, session: SessionDep):
    return session.get(Hero, hero_id)
```

Le mécanisme est celui des générateurs ([[Générateurs 03 — Fonctions génératrices & yield]]) et des gestionnaires de contexte ([[Bases Python 11 — Gestionnaires de contexte (context managers)]]).

> [!warning] Ne pas avaler les exceptions après `yield`
> Un `try/except` autour du `yield` reçoit les exceptions levées par la route. Si le bloc `except` ne relance pas l'exception (`raise`), le client reçoit une erreur 500 et **rien n'apparaît dans les journaux**. Toujours relancer, ou lever une `HTTPException` explicite.

## Dépendances sans valeur de retour

Pour une vérification dont la route n'a pas besoin du résultat, déclarer la dépendance dans le décorateur, ou pour tout un groupe de routes :

```python
@app.get("/admin/stats", dependencies=[Depends(verifier_admin)])
def stats(): ...

app = FastAPI(dependencies=[Depends(verifier_jeton_global)])   # toutes les routes
```

Même chose au niveau d'un `APIRouter` (voir [[FastAPI 06 — Structurer une application]]).

## Remplacer une dépendance dans les tests

```python
def faux_utilisateur() -> str:
    return "testeur"

app.dependency_overrides[utilisateur_courant] = faux_utilisateur
# ... tests ...
app.dependency_overrides = {}     # remettre à zéro
```

Le remplacement s'applique partout où la dépendance est utilisée : c'est ce qui rend une API FastAPI testable sans vraie base ni vrai jeton (voir [[FastAPI 08 — async, tâches de fond & tests]]).

## Prérequis & suite

- [[FastAPI — Index des fiches]] ← retour à l'index du module
- [[FastAPI 04 — Erreurs & codes HTTP]] ← fiche précédente du module
- [[Générateurs 03 — Fonctions génératrices & yield]] ← prérequis : comprendre `yield`
- [[SQLAlchemy 03 — Engine & sessions]] ← la session injectée ici : commit, expiration, une session par requête
- [[FastAPI 06 — Structurer une application]] ← suite

Sources : [FastAPI — Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/) · [Dependencies with yield](https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/) · [Testing Dependencies with Overrides](https://fastapi.tiangolo.com/advanced/testing-dependencies/)
