#python #connexion #api #openapi

## Deux façons d'écrire une API

| | Code-first | Spec-first |
|---|---|---|
| Source de vérité | le code Python | un fichier OpenAPI (YAML ou JSON) |
| La documentation | est générée à partir du code | est écrite avant le code |
| Exemple en Python | [[FastAPI — Index des fiches\|FastAPI]] : routes et modèles Pydantic produisent le schéma OpenAPI | **Connexion** : le fichier OpenAPI déclare les routes, le code ne contient que les fonctions |

En spec-first, le contrat de l'API (routes, paramètres, formats, codes de retour) est rédigé et relu **avant** l'implémentation. Une équipe front peut commencer à travailler sur le contrat pendant que le back l'implémente, et le contrat ne dérive pas du code, puisque c'est lui qui pilote le code.

**Connexion** est un framework Python spec-first, créé par Zalando en 2015. À partir du fichier OpenAPI, il :

- associe chaque opération à une fonction Python ;
- valide les requêtes entrantes (types, valeurs autorisées, champs obligatoires) avant d'appeler la fonction ;
- renvoie des erreurs HTTP normalisées ;
- sert une interface Swagger UI pour explorer et tester l'API ;
- applique les schémas d'authentification déclarés dans le fichier.

## Rappel : API REST

Une API REST expose des **ressources** (`/users`, `/users/42`) manipulées par les méthodes HTTP, sans état côté serveur entre deux requêtes :

| Méthode | Usage | Code de succès typique |
|---|---|---|
| `GET` | lire | 200 |
| `POST` | créer | 201 |
| `PUT` / `PATCH` | remplacer / modifier en partie | 200 |
| `DELETE` | supprimer | 204 |

Les codes d'erreur courants : 400 (requête invalide), 401 (non authentifié), 403 (interdit), 404 (ressource absente), 500 (erreur du serveur). Voir aussi [[FastAPI 04 — Erreurs & codes HTTP]].

## OpenAPI

**OpenAPI** (anciennement *Swagger*) est un format standard de description d'API HTTP, en YAML ou en JSON. Un fichier OpenAPI décrit :

- les chemins (`paths`) et leurs méthodes ;
- les paramètres : dans le chemin (`in: path`), la query string (`in: query`), les en-têtes, et le corps (`requestBody`) ;
- les schémas de données, en JSON Schema ;
- les réponses possibles et leurs codes ;
- les schémas de sécurité.

```yaml
openapi: "3.0.0"
info:
  title: API de salutation
  version: "1.0"
servers:
  - url: /api
paths:
  /greeting/{name}:
    get:
      operationId: app.get_greeting       # fonction Python appelée
      summary: Salue une personne
      parameters:
        - name: name
          in: path
          required: true
          schema:
            type: string
      responses:
        "200":
          description: Message de salutation
          content:
            text/plain:
              schema:
                type: string
```

- `servers[].url` fixe le préfixe des routes : l'opération ci-dessus répond sur `/api/greeting/{name}`.
- `operationId` est le lien avec le code : le chemin pointé vers la fonction Python (voir [[Connexion 02 — Application & routage]]).
- Les réponses sont indexées par code HTTP, **entre guillemets** : en YAML, `200` sans guillemets est un entier, alors que la spécification attend une chaîne.

> [!tip] Un fichier qui sert à tout
> Le même fichier OpenAPI peut générer des clients (dans d'autres langages), des serveurs factices pour le front, et des tests de contrat. C'est l'intérêt principal du spec-first : un seul document fait foi pour toutes les équipes.

## Quand choisir Connexion plutôt que FastAPI

- Le contrat OpenAPI existe déjà, ou doit être validé par d'autres équipes avant tout code.
- L'API est partagée entre plusieurs langages et le schéma est le point de rencontre.
- Une application Flask existante doit gagner la validation OpenAPI sans tout réécrire (voir `FlaskApp` dans [[Connexion 02 — Application & routage]]).

FastAPI reste plus direct quand Python est la seule source et que le schéma peut être déduit du code.

## Prérequis & suite

- [[Connexion — Index des fiches]] ← retour à l'index du module
- [[FastAPI 01 — Première API]] ← l'approche code-first, pour comparer
- [[Connexion 02 — Application & routage]] ← suite

Sources : [Stéphane Robert — Développement d'API REST avec Connexion, partie 1](https://www.stephane-robert.info/docs/developper/programmation/python/connexion-1/) · [Connexion — documentation](https://connexion.readthedocs.io/en/stable/) · [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
