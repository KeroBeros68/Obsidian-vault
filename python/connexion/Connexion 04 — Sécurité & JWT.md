#python #connexion #api #sécurité #jwt

## La sécurité est déclarée dans la spécification

Comme les routes et la validation, l'authentification se décrit dans le fichier OpenAPI. Connexion prend en charge les schémas HTTP Basic, HTTP Bearer, clé d'API et OAuth2. Pour chacun, la spécification désigne une fonction Python chargée de vérifier le secret reçu.

| Schéma OpenAPI | Extension qui désigne la fonction | Arguments reçus |
|---|---|---|
| `type: http`, `scheme: basic` | `x-basicInfoFunc` | `username, password` |
| `type: http`, `scheme: bearer` | `x-bearerInfoFunc` | `token` |
| `type: apiKey` | `x-apikeyInfoFunc` | `apikey` |
| `type: oauth2` | `x-tokenInfoFunc` | `token` |

Chaque fonction reçoit aussi, si elle les déclare, `required_scopes` et `request`. Elle renvoie un dictionnaire d'informations sur l'appelant si le secret est valide, `None` sinon : Connexion répond alors **401** sans appeler la fonction de l'opération.

## Rappel : le JWT

Un **JWT** (RFC 7519) est un jeton signé en trois parties, `en-tête.charge.signature`, encodées en base64url. La charge contient des *claims* : `sub` (l'identité), `exp` (l'expiration), `iat` (la date d'émission), plus des claims propres à l'application (`role`). La signature prouve que le serveur a émis le jeton ; elle ne le **chiffre pas** : n'importe qui peut lire la charge.

La génération et la vérification avec PyJWT sont détaillées dans [[FastAPI 07 — Authentification (OAuth2 & JWT)]] ; le code est le même ici.

## Module de jetons

```python
# app/utils/jwt_auth.py     ← surtout pas jwt.py (voir l'encadré)
import os
from datetime import datetime, timedelta, timezone
import jwt

SECRET_KEY = os.environ["JWT_SECRET"]          # au moins 32 octets, jamais dans le code
ALGORITHM = "HS256"

def create_token(email: str, role: str) -> str:
    now = datetime.now(timezone.utc)
    payload = {"sub": email, "role": role, "iat": now, "exp": now + timedelta(hours=1)}
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

def verify_bearer_token(token: str) -> dict | None:
    try:
        return jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])   # vérifie signature et exp
    except jwt.PyJWTError:
        return None
```

> [!warning] Un module nommé `jwt.py` s'importe lui-même
> Dans un fichier `jwt.py`, la ligne `import jwt` importe ce fichier, pas PyJWT : `jwt.encode` lève `AttributeError`. Donner au module un autre nom (`jwt_auth.py`).

> [!warning] Toujours passer `algorithms=` à `decode`
> La liste explicite des algorithmes acceptés empêche un jeton forgé avec `"alg": "none"` (sans signature) ou avec un autre algorithme d'être accepté.

## Déclarer le schéma et protéger les opérations

```yaml
components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      x-bearerInfoFunc: app.utils.jwt_auth.verify_bearer_token

paths:
  /login:
    post:
      operationId: app.routes.auth.login
      security: []                  # route publique
      # requestBody : email + password …
  /users:
    get:
      operationId: app.routes.users.get_users
      security:
        - BearerAuth: []            # jeton obligatoire
```

Une section `security` placée à la racine du fichier s'applique à **toutes** les opérations. `security: []` sur une opération l'en dispense : c'est ainsi qu'on laisse `/login` publique quand toute l'API est protégée.

## Endpoint de connexion

```python
# app/routes/auth.py
import bcrypt
from app.utils.jwt_auth import create_token

def login(body: dict):
    user = trouver_utilisateur(body["email"])                  # accès à la base (voir SQLAlchemy)
    if user is None or not bcrypt.checkpw(body["password"].encode(), user.password_hash):
        return {"detail": "Identifiants invalides"}, 401
    return {"access_token": create_token(user.email, user.role), "token_type": "bearer"}
```

Le mot de passe n'est jamais stocké en clair : seul son hachage est comparé (voir [[FastAPI 07 — Authentification (OAuth2 & JWT)]] pour le hachage avec Argon2).

## Utiliser l'identité dans l'opération

Le dictionnaire renvoyé par la fonction de vérification est mis à disposition de l'opération. Si elle déclare les paramètres correspondants, Connexion lui passe les claims (`token_info`) et la valeur de `sub` (`user`) :

```python
def get_users(user: str, token_info: dict):
    if token_info.get("role") != "admin":
        return {"detail": "Réservé aux administrateurs"}, 403
    return lister_utilisateurs()
```

- **401** : pas de jeton, ou jeton invalide ou expiré (géré par Connexion) ;
- **403** : jeton valide mais droits insuffisants (géré par l'application, ou par les *scopes* OAuth2).

## Tester

```bash
TOKEN=$(curl -s -X POST http://localhost:8000/login \
  -H "Content-Type: application/json" \
  -d '{"email": "alice@exemple.org", "password": "motdepasse"}' | jq -r .access_token)

curl http://localhost:8000/users -H "Authorization: Bearer $TOKEN"
```

## Limites du JWT

- **Révocation difficile** : un jeton volé reste valide jusqu'à son `exp`. D'où une durée courte (minutes ou une heure), éventuellement complétée par un jeton de rafraîchissement.
- Pour une révocation immédiate (déconnexion forcée, compte bloqué), il faut une liste noire en base ou en cache, ce qui réintroduit un état côté serveur. Une session classique peut alors être plus simple.
- Quand plusieurs services vérifient les jetons, préférer **RS256** (clé privée pour signer, clé publique pour vérifier) à HS256, où chaque service détiendrait le secret de signature.

## Prérequis & suite

- [[Connexion — Index des fiches]] ← retour à l'index du module
- [[Connexion 03 — Validation & erreurs]] ← fiche précédente
- [[FastAPI 07 — Authentification (OAuth2 & JWT)]] ← PyJWT, hachage des mots de passe, OAuth2
- [[SQLAlchemy — Index des fiches]] ← stocker les utilisateurs
- [[Secrets — Index des fiches]] ← gérer `JWT_SECRET` hors du code

Sources : [Stéphane Robert — Sécuriser une API Connexion avec JWT](https://www.stephane-robert.info/docs/developper/programmation/python/connexion-4/) · [Connexion — Security](https://connexion.readthedocs.io/en/stable/security.html) · [PyJWT — Usage](https://pyjwt.readthedocs.io/en/stable/usage.html)
