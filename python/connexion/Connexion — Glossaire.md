#python #connexion #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **AsyncApp** | Classe d'application de Connexion 3, légère et asynchrone native ; le choix pour un nouveau projet. |
| **Code-first** | Approche où le code est la source de vérité et la spécification OpenAPI en est générée (FastAPI). |
| **components** | Section d'un fichier OpenAPI qui regroupe les éléments réutilisables : schémas, paramètres, schémas de sécurité. |
| **ConnexionMiddleware** | Classe qui ajoute le routage, la validation et la sécurité de Connexion devant une application ASGI ou WSGI existante. |
| **FlaskApp** | Classe d'application de Connexion 3 construite sur Flask ; pour migrer depuis Connexion 2 ou utiliser l'écosystème Flask. |
| **JSON Schema** | Langage de description de la structure d'un document JSON (types, champs obligatoires, bornes, `enum`), utilisé par OpenAPI pour les schémas de données. |
| **JWT** | *JSON Web Token* (RFC 7519) : jeton signé `en-tête.charge.signature` qui transporte des claims (`sub`, `exp`…). Signé, pas chiffré. |
| **OpenAPI** | Format standard (YAML ou JSON), anciennement Swagger, qui décrit une API HTTP : chemins, paramètres, schémas, réponses, sécurité. |
| **operationId** | Identifiant d'une opération OpenAPI ; pour Connexion, le chemin pointé de la fonction Python qui l'implémente (`app.routes.users.get_users`). |
| **Problem Details** | Format d'erreur normalisé par la RFC 7807 (`type`, `title`, `status`, `detail`, `instance`), de type `application/problem+json`. |
| **pythonic_params** | Option d'`add_api()` qui convertit les paramètres camelCase en snake_case et suffixe d'un `_` les noms qui masqueraient une fonction native. |
| **requestBody** | Partie d'une opération OpenAPI qui décrit le corps de la requête ; Connexion le passe à la fonction dans l'argument `body`. |
| **RestyResolver** | Résolveur qui déduit la fonction du chemin et de la méthode (`GET /users` → `api.users.search`), rendant l'`operationId` facultatif. |
| **securitySchemes** | Section de `components` qui déclare les schémas d'authentification (Basic, Bearer, clé d'API, OAuth2). |
| **Spec-first** | Approche où la spécification OpenAPI est écrite et relue avant le code, qui s'y conforme (Connexion). |
| **strict_validation** | Option d'`add_api()` qui refuse (400) les paramètres de query ou de formulaire absents de la spécification. |
| **Swagger UI** | Interface web générée à partir de la spécification, pour explorer et appeler l'API ; servie sous `<préfixe>/ui/`. |
| **validate_responses** | Option d'`add_api()` qui vérifie les réponses des fonctions contre le schéma déclaré ; une réponse non conforme devient une erreur 500. |
| **x-bearerInfoFunc** | Extension OpenAPI de Connexion qui désigne la fonction de vérification d'un jeton Bearer ; elle renvoie les claims, ou `None` pour un refus (401). |
| **x-openapi-router-controller** | Extension OpenAPI de Connexion qui fixe le module préfixé aux `operationId` d'un chemin. |
