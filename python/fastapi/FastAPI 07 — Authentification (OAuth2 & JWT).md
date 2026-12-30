#python #fastapi #sécurité #jwt #authentification

## Le principe

1. Le client envoie identifiant et mot de passe à `POST /token`.
2. L'API vérifie le mot de passe et renvoie un **jeton d'accès** signé (JWT).
3. Le client joint ce jeton à chaque requête suivante : `Authorization: Bearer <jeton>`.
4. L'API vérifie la signature du jeton, sans consulter de session côté serveur.

```bash
uv add "fastapi[standard]" pyjwt "pwdlib[argon2]"
```

| Bibliothèque | Rôle |
|---|---|
| `pyjwt` (s'importe `jwt`) | Créer et vérifier les jetons JWT |
| `pwdlib[argon2]` | Hacher les mots de passe (Argon2, recommandé par la documentation) |
| `python-multipart` | Lire le formulaire de connexion — inclus dans `fastapi[standard]` |

## Qu'est-ce qu'un JWT

Un JWT est une chaîne `entête.charge.signature`, chaque partie encodée en base64url. La charge contient des informations (*claims*) comme `sub` (le sujet, l'utilisateur) et `exp` (l'expiration).

> [!warning] Un JWT est signé, pas chiffré
> N'importe qui peut décoder la charge d'un JWT et la lire. La signature garantit seulement qu'elle n'a **pas été modifiée**. Ne jamais y mettre de mot de passe ni de donnée confidentielle.

## Hacher les mots de passe

```python
from pwdlib import PasswordHash

password_hash = PasswordHash.recommended()       # Argon2

hache = password_hash.hash("motdepasse")         # à stocker en base
password_hash.verify("motdepasse", hache)        # True
```

Un mot de passe ne se stocke jamais en clair ni avec un simple SHA-256 : Argon2 est volontairement lent et salé, ce qui rend les attaques par dictionnaire coûteuses. `passlib`, très présent dans les anciens tutoriels, n'est plus le choix par défaut de la documentation.

## Créer le jeton

```python
from datetime import datetime, timedelta, UTC
import jwt

SECRET_KEY = "..."            # openssl rand -hex 32 — à lire depuis l'environnement
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

def creer_jeton(donnees: dict, duree: timedelta) -> str:
    a_encoder = donnees.copy()
    a_encoder["exp"] = datetime.now(UTC) + duree
    return jwt.encode(a_encoder, SECRET_KEY, algorithm=ALGORITHM)
```

La clé secrète ne doit jamais être écrite dans le code : la charger depuis la configuration (voir [[FastAPI 09 — Configuration & déploiement]]) et [[Secrets 01 — Le problème des secrets en clair]].

## La route de connexion

```python
from typing import Annotated
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordRequestForm
from pydantic import BaseModel

class Token(BaseModel):
    access_token: str
    token_type: str

@app.post("/token")
def connexion(form: Annotated[OAuth2PasswordRequestForm, Depends()]) -> Token:
    user = authentifier(form.username, form.password)
    if not user:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Identifiant ou mot de passe incorrect",
            headers={"WWW-Authenticate": "Bearer"},
        )
    jeton = creer_jeton({"sub": user.username},
                        timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES))
    return Token(access_token=jeton, token_type="bearer")
```

`OAuth2PasswordRequestForm` lit un **formulaire** (`username`, `password`), pas du JSON : c'est ce qu'impose la spécification OAuth2, et ce qu'attend le bouton *Authorize* de `/docs`.

> [!tip] Même temps de réponse si l'utilisateur n'existe pas
> Si `authentifier` répond instantanément quand l'utilisateur est inconnu mais prend 100 ms pour vérifier un mot de passe, un attaquant peut deviner quels comptes existent en mesurant le temps de réponse. La documentation vérifie le mot de passe contre un hachage factice dans ce cas, pour que les deux chemins durent autant.

## Protéger les routes : l'utilisateur courant

```python
from fastapi.security import OAuth2PasswordBearer
from jwt.exceptions import InvalidTokenError

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")   # lit "Authorization: Bearer ..."

def utilisateur_courant(token: Annotated[str, Depends(oauth2_scheme)]) -> Utilisateur:
    erreur = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Identifiants invalides",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        charge = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        username = charge.get("sub")
    except InvalidTokenError:            # signature fausse, jeton expiré, malformé…
        raise erreur
    if username is None or (user := trouver(username)) is None:
        raise erreur
    return user

UtilisateurDep = Annotated[Utilisateur, Depends(utilisateur_courant)]

@app.get("/moi")
def moi(user: UtilisateurDep) -> UtilisateurSortie:
    return user
```

`OAuth2PasswordBearer` ne vérifie rien lui-même : il extrait le jeton de l'en-tête et répond 401 s'il est absent. La vérification réelle est dans `utilisateur_courant`, une dépendance ordinaire (voir [[FastAPI 05 — Dépendances]]).

> [!warning] Toujours fixer `algorithms=[...]` au décodage
> Sans liste d'algorithmes explicite, un jeton forgé pourrait imposer son propre algorithme (dont `none`, sans signature). `pyjwt` exige d'ailleurs ce paramètre.

## Prérequis & suite

- [[FastAPI — Index des fiches]] ← retour à l'index du module
- [[FastAPI 06 — Structurer une application]] ← fiche précédente du module
- [[FastAPI 05 — Dépendances]] ← prérequis : l'utilisateur courant est une dépendance
- [[Secrets 01 — Le problème des secrets en clair]] ← complément : où ranger `SECRET_KEY`
- [[FastAPI 08 — async, tâches de fond & tests]] ← suite

Sources : [FastAPI — Security, First Steps](https://fastapi.tiangolo.com/tutorial/security/first-steps/) · [OAuth2 with Password (and hashing), Bearer with JWT tokens](https://fastapi.tiangolo.com/tutorial/security/oauth2-jwt/)
