#python #fastapi #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **APIRouter** | Groupe de routes avec préfixe, tags et dépendances communs, inclus dans l'application par `include_router()`. Voir [[FastAPI 06 — Structurer une application]]. |
| **ASGI** | *Asynchronous Server Gateway Interface* : interface standard entre un serveur web Python et une application asynchrone, successeur asynchrone de WSGI. |
| **BackgroundTasks** | Objet injecté dans une route pour planifier des fonctions exécutées après l'envoi de la réponse, dans le même processus. |
| **CORS** | *Cross-Origin Resource Sharing* : règles, appliquées par le navigateur, qui autorisent une page d'un domaine à appeler une API d'un autre domaine. |
| **`dependency_overrides`** | Dictionnaire de l'application qui remplace une dépendance par une autre, surtout dans les tests. |
| **`Depends`** | Marqueur qui déclare une dépendance : FastAPI appelle la fonction indiquée et injecte son résultat. Voir [[FastAPI 05 — Dépendances]]. |
| **`fastapi dev` / `fastapi run`** | Commandes de lancement : développement (rechargement, écoute locale) ou production (sans rechargement, écoute sur toutes les interfaces). |
| **`HTTPException`** | Exception qui interrompt la requête et renvoie au client un code HTTP et un `detail`. Voir [[FastAPI 04 — Erreurs & codes HTTP]]. |
| **JWT** | *JSON Web Token* : jeton `entête.charge.signature` signé, mais non chiffré, transportant des informations comme `sub` et `exp`. Voir [[FastAPI 07 — Authentification (OAuth2 & JWT)]]. |
| **Lifespan** | Gestionnaire de contexte asynchrone exécuté au démarrage (avant `yield`) et à l'arrêt (après `yield`) de l'application. |
| **Middleware** | Fonction qui enveloppe chaque requête : elle agit avant la route et sur la réponse. |
| **OAuth2PasswordBearer** | Schéma de sécurité qui extrait le jeton de l'en-tête `Authorization: Bearer …` et répond 401 s'il est absent. |
| **OpenAPI** | Spécification standard de description d'API ; FastAPI génère le schéma (`/openapi.json`) et les documentations `/docs` et `/redoc`. |
| **Opération de chemin** | *Path operation* : une méthode HTTP associée à un chemin, implémentée par une fonction décorée (`@app.get("/…")`). |
| **`response_model`** | Modèle qui valide, filtre et documente la réponse ; équivalent à l'annotation de type de retour. Voir [[FastAPI 03 — Corps de requête & modèles de réponse]]. |
| **Starlette** | Framework ASGI léger sur lequel FastAPI est construit (routage, requêtes, middleware). |
| **`TestClient`** | Client de test basé sur httpx qui appelle l'application directement, sans serveur. Voir [[FastAPI 08 — async, tâches de fond & tests]]. |
| **Uvicorn** | Serveur ASGI qui exécute une application FastAPI ; utilisé par la commande `fastapi`. |
| **Worker** | Processus serveur indépendant ; plusieurs workers ne partagent pas leur mémoire. |
