#python #connexion #pièges #erreurs #debugging

## 🪤 Piège 1 — Suivre un tutoriel Connexion 2

```python
import connexion

app = connexion.FlaskApp(__name__)
app.add_api("openapi.yaml")
app.app.run()          # ❌ habitude de Connexion 2 : lance l'application Flask seule, sans le middleware Connexion
```

> [!tip] Correction
> En Connexion 3 : `AsyncApp` (ou `FlaskApp`), lancée par `app.run()` en développement et `uvicorn app:app` en production. Voir [[Connexion 02 — Application & routage]].

---

## 🪤 Piège 2 — `operationId` qui ne correspond à aucune fonction

```yaml
operationId: app.get_greting      # ❌ faute de frappe : l'application refuse de démarrer
```

> [!tip] Correction
> Vérifier le chemin pointé `module.fonction`. En développement, `add_api(..., resolver_error=501)` laisse démarrer l'application et fait répondre 501 aux opérations non résolues.

---

## 🪤 Piège 3 — Lancer le script sans passer par `module:app`

```python
if __name__ == "__main__":
    app.run()          # ⚠️ pas de rechargement automatique
```

> [!tip] Correction
> `app.run(f"{Path(__file__).stem}:app")` : uvicorn réimporte le module sous son nom, ce qui permet le rechargement et garde la résolution des `operationId` cohérente.

---

## 🪤 Piège 4 — Code de réponse YAML sans guillemets

```yaml
responses:
  200:                 # ❌ entier YAML : la spécification OpenAPI attend une chaîne
    description: OK
```

> [!tip] Correction
> `"200":` entre guillemets. Voir [[Connexion 01 — Spec-first & OpenAPI]].

---

## 🪤 Piège 5 — Paramètre mal orthographié accepté en silence

```bash
curl "http://localhost:8000/api/items?pgae=2"     # ❌ 200, page 1 : pgae est ignoré
```

> [!tip] Correction
> `add_api(..., strict_validation=True)` : tout paramètre de query non déclaré renvoie 400. Voir [[Connexion 03 — Validation & erreurs]].

---

## 🪤 Piège 6 — Réponse qui s'écarte du contrat

```python
def post_greeting(name: str):
    return f"Bonjour {name}", 201      # ❌ la spécification ne déclare que 200 : aucune erreur
```

> [!tip] Correction
> Déclarer chaque code renvoyé dans `responses`, et activer `validate_responses=True` au moins en test.

---

## 🪤 Piège 7 — Gestionnaire d'erreurs enregistré sur Flask

```python
@flask_app.errorhandler(400)          # ❌ en Connexion 3, n'intercepte pas les erreurs de validation
def erreur(e): ...
```

> [!tip] Correction
> `app.add_error_handler(Exception, handler)` sur l'application Connexion, avec la signature `(request, exc)` et une `ConnexionResponse` en retour.

---

## 🪤 Piège 8 — Module de jetons nommé `jwt.py`

```python
# jwt.py
import jwt                            # ❌ importe ce fichier lui-même
jwt.encode(...)                       # AttributeError
```

> [!tip] Correction
> Renommer le module (`jwt_auth.py`). Voir [[Connexion 04 — Sécurité & JWT]].

---

## 🪤 Piège 9 — `jwt.decode` sans liste d'algorithmes, jeton sans expiration

```python
jwt.decode(token, SECRET, options={"verify_signature": False})   # ❌ accepte n'importe quel jeton
payload = {"sub": email}                                         # ❌ jamais expiré
```

> [!tip] Correction
> `jwt.decode(token, SECRET, algorithms=["HS256"])`, un claim `exp` court, et un secret d'au moins 32 octets lu dans l'environnement.

---

## 🪤 Piège 10 — Route de connexion protégée par la sécurité globale

```yaml
security:
  - BearerAuth: []          # s'applique à toutes les opérations…
paths:
  /login:
    post: ...               # ❌ … y compris /login : impossible d'obtenir un premier jeton
```

> [!tip] Correction
> `security: []` sur l'opération `/login` pour la rendre publique.

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Tutoriel Connexion 2 (serveur Flask lancé directement) | `AsyncApp` / `FlaskApp`, `app.run()` ou uvicorn |
| `operationId` introuvable | Corriger le chemin, `resolver_error=501` en développement |
| `app.run()` sans `module:app` | `app.run(f"{Path(__file__).stem}:app")` |
| Code de réponse sans guillemets | `"200":` |
| Paramètre inconnu accepté | `strict_validation=True` |
| Réponse hors contrat | Déclarer les codes, `validate_responses=True` en test |
| Gestionnaire d'erreurs Flask | `app.add_error_handler`, signature `(request, exc)` |
| Module `jwt.py` | Renommer (`jwt_auth.py`) |
| Décodage laxiste, pas d'`exp` | `algorithms=["HS256"]`, `exp` court |
| `/login` protégé par la sécurité globale | `security: []` sur l'opération |
