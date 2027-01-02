#python #connexion #api #validation #erreurs

## La validation vient de la spécification

Chaque requête est comparée au fichier OpenAPI **avant** l'appel de la fonction Python. Avec le paramètre `lang` déclaré `enum: [en, fr, es]` (voir [[Connexion 02 — Application & routage]]) :

```bash
curl -X POST "http://localhost:8000/api/greeting/Alice?lang=it" \
     -H "Content-Type: application/json" -d '{"custom_message": "Salut"}'
```

```json
{
  "type": "about:blank",
  "title": "Bad Request",
  "detail": "'it' is not one of ['en', 'fr', 'es']",
  "status": 400
}
```

La fonction n'a jamais été appelée. Elle n'a donc pas à revérifier les types, les valeurs autorisées ni la présence des champs obligatoires : elle reçoit des données déjà conformes au contrat.

| Ce qui est vérifié | Échec |
|---|---|
| paramètres de chemin, de query, d'en-tête (type, format, `enum`, bornes) | 400 |
| corps JSON ou formulaire, contre le JSON Schema du `requestBody` | 400 |
| `Content-Type` de la requête, s'il est déclaré | 415 |

## Les contraintes s'écrivent en JSON Schema

```yaml
components:
  schemas:
    User:
      type: object
      required: [email, age]
      properties:
        email: {type: string, format: email}
        age: {type: integer, minimum: 0, maximum: 150}
        role: {type: string, enum: [user, admin], default: user}
      additionalProperties: false      # refuse tout champ non déclaré
```

Le schéma est déclaré une fois dans `components/schemas` et référencé par `$ref: "#/components/schemas/User"` dans chaque opération qui l'utilise. C'est l'équivalent, côté spécification, d'un modèle Pydantic (voir [[Pydantic 02 — Field & contraintes]]).

## Options de validation

```python
app.add_api(
    "openapi.yaml",
    strict_validation=True,      # paramètre de query ou de formulaire non déclaré → 400
    validate_responses=True,     # vérifie aussi ce que renvoient les fonctions
)
```

- **`strict_validation`** (désactivé par défaut) : sans lui, `?page=2&pgae=3` passe sans erreur et la faute de frappe reste invisible.
- **`validate_responses`** (désactivé par défaut) : une réponse non conforme au schéma déclaré devient une erreur 500. Utile en développement et en test pour garder code et contrat alignés ; le coût en production dépend de la taille des réponses.

> [!warning] Code de retour non déclaré
> Une fonction qui renvoie `201` alors que la spécification ne déclare que `200` n'est pas bloquée tant que `validate_responses` est désactivé. Le client reçoit un code que le contrat ne mentionne pas. Activer la validation des réponses en test repère ces écarts.

## Format des erreurs : Problem Details

Les erreurs de Connexion suivent la RFC 7807 (*Problem Details for HTTP APIs*), avec le type de contenu `application/problem+json` :

| Champ | Rôle |
|---|---|
| `type` | URI identifiant le type d'erreur (`about:blank` par défaut) |
| `title` | résumé court, le même pour toutes les erreurs de ce type |
| `status` | code HTTP |
| `detail` | explication propre à cette occurrence |
| `instance` | URI de l'occurrence (facultatif) |

Pour renvoyer une erreur métier au même format depuis une fonction :

```python
from connexion.problem import problem

def get_user(user_id: int):
    user = users.get(user_id)
    if user is None:
        return problem(status=404, title="Not Found", detail=f"Utilisateur {user_id} inconnu")
    return user
```

## Gestionnaires d'erreurs

Pour transformer une exception de l'application en réponse HTTP :

```python
from connexion.lifecycle import ConnexionRequest, ConnexionResponse
from connexion.problem import problem

class StockInsuffisant(Exception):
    pass

def stock_insuffisant(request: ConnexionRequest, exc: StockInsuffisant) -> ConnexionResponse:
    return problem(status=409, title="Conflict", detail=str(exc))

app.add_error_handler(StockInsuffisant, stock_insuffisant)
```

> [!warning] Signature changée en Connexion 3
> Un gestionnaire reçoit `(request, exc)` et renvoie une `ConnexionResponse`. Il s'enregistre sur l'application Connexion, pas sur l'application Flask sous-jacente : les `@flask_app.errorhandler` de Connexion 2 ne voient plus les erreurs de validation.

## Prérequis & suite

- [[Connexion — Index des fiches]] ← retour à l'index du module
- [[Connexion 02 — Application & routage]] ← fiche précédente
- [[FastAPI 04 — Erreurs & codes HTTP]] ← le même sujet côté FastAPI (422 au lieu de 400)
- [[Connexion 04 — Sécurité & JWT]] ← suite

Sources : [Stéphane Robert — Développement d'API REST avec Connexion, partie 1](https://www.stephane-robert.info/docs/developper/programmation/python/connexion-1/) · [Connexion — Validation](https://connexion.readthedocs.io/en/stable/validation.html) · [Exception Handling](https://connexion.readthedocs.io/en/stable/exceptions.html) · [RFC 7807](https://www.rfc-editor.org/rfc/rfc7807)
