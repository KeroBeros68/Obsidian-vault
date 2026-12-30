#python #fastapi #erreurs #http

## `HTTPException` — signaler une erreur au client

```python
from fastapi import FastAPI, HTTPException, status

@app.get("/serveurs/{serveur_id}")
def lire_serveur(serveur_id: int) -> Serveur:
    if serveur_id not in serveurs:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Serveur introuvable",
        )
    return serveurs[serveur_id]
```

```json
{"detail": "Serveur introuvable"}
```

L'exception est **levée**, pas renvoyée : elle interrompt la requête où qu'elle se produise, y compris au fond d'une fonction utilitaire ou d'une dépendance (voir [[FastAPI 05 — Dépendances]]).

```python
# ❌ renvoie un 200 dont le corps est la représentation de l'exception
return HTTPException(status_code=404, detail="Serveur introuvable")

# ✅
raise HTTPException(status_code=404, detail="Serveur introuvable")
```

`detail` accepte toute valeur sérialisable en JSON (chaîne, dict, liste). `headers=` ajoute des en-têtes à la réponse, par exemple `WWW-Authenticate` sur un 401 (voir [[FastAPI 07 — Authentification (OAuth2 & JWT)]]).

## Choisir le bon code

| Code | Constante | Quand |
|---|---|---|
| 400 | `HTTP_400_BAD_REQUEST` | Requête incohérente, refusée par une règle métier |
| 401 | `HTTP_401_UNAUTHORIZED` | Non authentifié (pas de jeton, jeton invalide) |
| 403 | `HTTP_403_FORBIDDEN` | Authentifié, mais pas autorisé |
| 404 | `HTTP_404_NOT_FOUND` | Ressource inexistante |
| 409 | `HTTP_409_CONFLICT` | Conflit : doublon, version obsolète |
| 422 | — | Données invalides : produit automatiquement par la validation |
| 500 | — | Exception non gérée dans le code serveur |

> [!tip] 401 ou 403
> 401 répond à « qui es-tu ? » : l'identité manque ou est invalide. 403 répond à « tu n'as pas le droit » : l'identité est connue mais insuffisante. Renvoyer 404 au lieu de 403 est une pratique courante pour ne pas révéler l'existence d'une ressource privée.

## Exceptions métier et gestionnaires personnalisés

Lever des `HTTPException` partout couple le code métier au protocole HTTP. Une alternative : des exceptions métier, traduites en réponses HTTP à un seul endroit.

```python
from fastapi import Request
from fastapi.responses import JSONResponse

class QuotaDepasse(Exception):
    def __init__(self, utilisateur: str):
        self.utilisateur = utilisateur

@app.exception_handler(QuotaDepasse)
async def gerer_quota(request: Request, exc: QuotaDepasse):
    return JSONResponse(
        status_code=429,
        content={"detail": f"Quota dépassé pour {exc.utilisateur}"},
    )

def reserver(utilisateur: str):     # code métier, sans dépendance à FastAPI
    raise QuotaDepasse(utilisateur)
```

## Personnaliser les erreurs de validation (422)

```python
from fastapi.exceptions import RequestValidationError

@app.exception_handler(RequestValidationError)
async def erreurs_validation(request: Request, exc: RequestValidationError):
    return JSONResponse(
        status_code=422,
        content={"erreurs": [
            {"champ": ".".join(map(str, e["loc"])), "message": e["msg"]}
            for e in exc.errors()
        ]},
    )
```

> [!warning] Capturer toutes les erreurs HTTP : la classe de Starlette
> `fastapi.HTTPException` hérite de `starlette.exceptions.HTTPException`. Les 404 de routes inexistantes ou les 405 de méthodes interdites sont levés par Starlette. Un gestionnaire enregistré pour la classe de FastAPI ne les voit pas : pour tout capturer, enregistrer le gestionnaire sur la classe de **Starlette**.

Pour garder le comportement par défaut tout en ajoutant un traitement (journalisation par exemple), réutiliser les gestionnaires d'origine :

```python
from fastapi.exception_handlers import http_exception_handler
from starlette.exceptions import HTTPException as StarletteHTTPException

@app.exception_handler(StarletteHTTPException)
async def journaliser(request: Request, exc: StarletteHTTPException):
    logger.warning("HTTP %s sur %s", exc.status_code, request.url.path)
    return await http_exception_handler(request, exc)
```

Mise en place du `logger` : [[Stdlib Pratique 05 — Logging, niveaux, handlers & getLogger]].

## Prérequis & suite

- [[FastAPI — Index des fiches]] ← retour à l'index du module
- [[FastAPI 03 — Corps de requête & modèles de réponse]] ← fiche précédente du module
- [[Bases Python 07 — Gestion d'erreurs]] ← prérequis : lever et définir des exceptions
- [[FastAPI 05 — Dépendances]] ← suite

Sources : [FastAPI — Handling Errors](https://fastapi.tiangolo.com/tutorial/handling-errors/)
