#python #requests #http #session #auth

## En-têtes personnalisés

```python
reponse = requests.get(
    "https://api.exemple.com/profil",
    headers={"Accept": "application/json", "User-Agent": "mon-outil/1.0"},
    timeout=5,
)
```

Les en-têtes passés via `headers=` s'ajoutent à ceux que `requests` positionne lui-même (`User-Agent`, `Accept-Encoding`...) et les remplacent en cas de doublon.

## Authentification

```python
# Basic auth (identifiant/mot de passe encodés dans l'en-tête Authorization)
requests.get(url, auth=("alice", "secret"), timeout=5)

# Jeton Bearer (cas le plus courant pour une API moderne)
requests.get(url, headers={"Authorization": f"Bearer {jeton}"}, timeout=5)
```

> [!warning] Ne jamais écrire un jeton en dur dans le code
> Un jeton committé dans un dépôt Git reste dans l'historique même après suppression. Le lire depuis une variable d'environnement (`os.environ["API_TOKEN"]`) ou un gestionnaire de secrets (voir [[Secrets — Index des fiches]]).

## `Session` — réutiliser connexion et réglages

```python
with requests.Session() as session:
    session.headers.update({"Authorization": f"Bearer {jeton}"})

    profil = session.get("https://api.exemple.com/profil", timeout=5)
    commandes = session.get("https://api.exemple.com/commandes", timeout=5)
```

Une `Session` conserve en-têtes, cookies et authentification d'un appel à l'autre, et surtout **réutilise la connexion TCP** (et la poignée de main TLS) vers le même hôte. Sur une série d'appels à la même API, le gain de temps est réel, pas seulement une commodité d'écriture.

| Sans `Session` | Avec `Session` |
|---|---|
| Nouvelle connexion TCP + TLS à chaque appel | Connexion réutilisée |
| En-têtes répétés dans chaque appel | En-têtes définis une fois |
| Cookies à recopier à la main | Cookies conservés automatiquement |

> [!tip] Le `with` ferme les connexions ouvertes
> Utiliser la `Session` comme gestionnaire de contexte (voir [[Bases Python 11 — Gestionnaires de contexte (context managers)]]) libère les connexions du pool à la sortie du bloc, y compris en cas d'exception.

> [!warning] `timeout` ne se règle pas sur la Session
> `session.timeout = 5` ne produit aucun effet : `requests` ignore cet attribut. Le délai doit être passé à chaque appel (ou via un adaptateur personnalisé, voir [[requests 04 — Retries, téléchargements & alternatives]]).

## Prérequis & suite

- [[requests — Index des fiches]] ← retour à l'index du module
- [[requests 02 — Erreurs, exceptions & timeouts]] ← fiche précédente du module
- [[Secrets — Index des fiches]] ← lien : stocker un jeton d'API hors du code
- [[requests 04 — Retries, téléchargements & alternatives]] ← suite

Sources : [requests, le client HTTP de référence — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/requests/)
