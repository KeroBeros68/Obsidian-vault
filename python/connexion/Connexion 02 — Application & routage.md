#python #connexion #api #asgi #routage

## Installation

```bash
pip install "connexion[swagger-ui,uvicorn]"       # Connexion 3.4, Python 3.10+
```

| Extra | Apporte |
|---|---|
| `swagger-ui` | l'interface Swagger UI |
| `uvicorn` | `app.run()` pour le développement |
| `flask` | la classe `FlaskApp` |

> [!warning] Connexion 2 et Connexion 3
> La version 3 (2023) a réécrit Connexion sur **ASGI** (Starlette). Beaucoup de tutoriels montrent `connexion.App(__name__)` lancé par le serveur de développement de Flask : c'est la syntaxe de la 2.x, qui ne s'applique plus telle quelle. En 3.x, on lance l'application Connexion elle-même (`app.run()` ou un serveur ASGI), jamais l'application Flask sous-jacente.

## Trois façons de créer l'application

| Classe | Quand l'utiliser |
|---|---|
| `AsyncApp` | nouveau projet : application légère, asynchrone native |
| `FlaskApp` | migration depuis Connexion 2, ou besoin de l'écosystème Flask |
| `ConnexionMiddleware` | ajouter Connexion devant une application ASGI ou WSGI existante |

## Application minimale

```python
# app.py
from pathlib import Path
from connexion import AsyncApp

app = AsyncApp(__name__)
app.add_api("openapi.yaml")

def get_greeting(name: str) -> str:
    return f"Bonjour {name}"

if __name__ == "__main__":
    app.run(f"{Path(__file__).stem}:app")      # "app:app" : module:variable, permet le rechargement
```

```bash
python app.py
curl http://localhost:8000/api/greeting/Alice      # Bonjour Alice
```

Avec la spécification de [[Connexion 01 — Spec-first & OpenAPI]], l'`operationId: app.get_greeting` désigne la fonction `get_greeting` du module `app`. Il n'y a **aucun décorateur de route** dans le code : la route est entièrement définie par le fichier YAML.

> [!info] Pourquoi `app.run("app:app")`
> Passer une chaîne `module:variable` permet à uvicorn de réimporter le module, ce qu'exige le rechargement automatique. Comme le module est importé sous le nom `app` (et non `__main__`), l'`operationId` `app.get_greeting` se résout correctement.

## En production

`app.run()` affiche lui-même l'avertissement : il est optimisé pour le développement. En production, on lance un serveur ASGI :

```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --workers 4
```

Voir [[FastAPI 09 — Configuration & déploiement]] pour le reste du déploiement (conteneur, proxy, workers) : il est identique pour toute application ASGI.

## Swagger UI

L'interface est servie sous le préfixe de l'API : `http://localhost:8000/api/ui/`. Elle affiche chaque opération avec ses paramètres et permet de l'appeler depuis le navigateur. Le chemin se change avec `SwaggerUIOptions(swagger_ui_path="/docs")` passé à `add_api(..., swagger_ui_options=...)`.

## Des paramètres aux arguments

Connexion passe à la fonction les paramètres déclarés dans la spécification, **par leur nom** :

```yaml
  /greeting/{name}:
    post:
      operationId: app.post_greeting
      parameters:
        - name: name
          in: path
          required: true
          schema: {type: string}
        - name: lang
          in: query
          schema:
            type: string
            enum: [en, fr, es]
            default: en
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [custom_message]
              properties:
                custom_message: {type: string}
```

```python
def post_greeting(name: str, body: dict, lang: str = "en"):
    return {"message": f"{body['custom_message']} {name} ({lang})"}, 201
```

- paramètres de chemin et de query : argument du même nom, valeur par défaut reprise de la spécification ;
- corps JSON : argument `body` (le nom se change avec `x-body-name` dans la spécification) ;
- valeur de retour : le corps seul, `(corps, statut)`, ou `(corps, statut, en-têtes)`. Un `dict` est sérialisé en JSON.

> [!tip] Noms camelCase
> Une API publique utilise souvent des paramètres `pageSize`. `add_api(..., pythonic_params=True)` les convertit en `page_size` côté Python, et ajoute un `_` final aux noms qui masqueraient une fonction native (`id` → `id_`).

## Organiser les opérations

Écrire le chemin complet dans chaque `operationId` devient vite répétitif. Trois outils :

```yaml
paths:
  /users:
    x-openapi-router-controller: api.users     # préfixe pour les operationId de ce chemin
    get:
      operationId: search                      # → api.users.search
```

```python
from connexion.resolver import RestyResolver

app.add_api("openapi.yaml", resolver=RestyResolver("api"))
# GET  /users       → api.users.search
# POST /users       → api.users.post
# GET  /users/{id}  → api.users.get
```

Avec `RestyResolver`, l'`operationId` devient facultatif : il est déduit du chemin et de la méthode. Un `operationId` explicite reste prioritaire.

> [!warning] Une opération non implémentée empêche le démarrage
> Si un `operationId` pointe vers une fonction qui n'existe pas, l'application refuse de démarrer. Pendant le développement, `add_api(..., resolver_error=501)` fait répondre 501 (*Not Implemented*) à ces opérations au lieu de bloquer tout le reste.

## Prérequis & suite

- [[Connexion — Index des fiches]] ← retour à l'index du module
- [[Connexion 01 — Spec-first & OpenAPI]] ← fiche précédente
- [[asyncio — Index des fiches]] ← ASGI et fonctions `async def`
- [[Connexion 03 — Validation & erreurs]] ← suite

Sources : [Stéphane Robert — Développement d'API REST avec Connexion, partie 1](https://www.stephane-robert.info/docs/developper/programmation/python/connexion-1/) · [Connexion — Quickstart](https://connexion.readthedocs.io/en/stable/quickstart.html) · [Routing](https://connexion.readthedocs.io/en/stable/routing.html) · [Connexion 3 — changements](https://connexion.readthedocs.io/en/latest/v3.html)
