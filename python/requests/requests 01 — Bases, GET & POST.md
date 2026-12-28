#python #requests #http #bases

## Installation

```bash
pip install requests
```

`requests` n'est pas dans la bibliothèque standard, mais s'est imposée comme le client HTTP de référence en Python : nettement plus simple d'usage que le module standard `urllib.request`, qui oblige à encoder la query string, gérer les en-têtes et décoder le corps à la main.

## `GET` — lire une ressource

```python
import requests

reponse = requests.get(
    "https://api.exemple.com/utilisateurs",
    params={"page": 2, "tri": "nom"},
    timeout=5,
)
print(reponse.url)   # https://api.exemple.com/utilisateurs?page=2&tri=nom
```

`params=` construit et encode la query string automatiquement : pas de concaténation de chaînes, pas d'oubli d'échappement d'un caractère spécial. Le `timeout=5` est expliqué dans [[requests 02 — Erreurs, exceptions & timeouts]] : il fait partie de toute requête bien écrite.

## `POST` — envoyer des données

```python
reponse = requests.post(
    "https://api.exemple.com/utilisateurs",
    json={"nom": "Alice", "age": 30},
    timeout=5,
)
```

| Paramètre | Corps envoyé | `Content-Type` positionné |
|---|---|---|
| `json=` | Objet Python sérialisé en JSON | `application/json` |
| `data=` (dict) | Formulaire encodé | `application/x-www-form-urlencoded` |
| `files=` | Fichier(s) en multipart | `multipart/form-data` |

`json=` évite d'appeler `json.dumps` soi-même (voir [[Stdlib Pratique 03 — JSON, sérialisation & désérialisation]]) et positionne le bon en-tête. Les autres verbes suivent la même forme : `requests.put`, `requests.patch`, `requests.delete`.

## L'objet `Response`

```python
reponse.status_code    # 200, 404, 500...
reponse.ok             # True si status_code < 400
reponse.headers        # en-têtes de la réponse (dict insensible à la casse)
reponse.text           # corps décodé en str
reponse.content        # corps brut en bytes (image, fichier binaire)
reponse.json()         # corps désérialisé depuis du JSON
```

> [!warning] `reponse.json()` lève si le corps n'est pas du JSON
> Une API qui renvoie une page d'erreur HTML (proxy, maintenance) fait échouer `.json()` avec une exception de décodage. Vérifier le statut avant de décoder (voir [[requests 02 — Erreurs, exceptions & timeouts]]) évite de confondre « erreur serveur » et « JSON invalide ».

> [!tip] `.text` pour du texte, `.content` pour du binaire
> `.text` décode les octets selon l'encodage annoncé par le serveur ; pour une image ou une archive, ce décodage n'a pas de sens et corrompt les données : utiliser `.content`.

## Prérequis & suite

- [[requests — Index des fiches]] ← retour à l'index du module
- [[Stdlib Pratique 03 — JSON, sérialisation & désérialisation]] ← prérequis : le format d'échange le plus courant avec une API
- [[requests 02 — Erreurs, exceptions & timeouts]] ← suite

Sources : [requests, le client HTTP de référence — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/requests/)
