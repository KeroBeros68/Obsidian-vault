#python #stdlib-pratique #requests #http

## Une bibliothèque tierce, comme PyYAML

`requests` n'est pas dans la bibliothèque standard — comme PyYAML (voir [[Stdlib Pratique 04 — YAML, PyYAML]]), elle s'installe séparément et s'est imposée comme le client HTTP de référence en Python, nettement plus simple d'usage que le module standard `urllib.request`.

```bash
pip install requests
```

## `GET` et `POST` — les deux verbes les plus courants

```python
import requests

reponse = requests.get("https://api.exemple.com/utilisateurs", params={"page": 2})
# construit automatiquement l'URL avec la query string : ?page=2

reponse = requests.post(
    "https://api.exemple.com/utilisateurs",
    json={"nom": "Alice", "age": 30},   # sérialise en JSON, fixe Content-Type automatiquement
)
```

`json=...` sérialise l'objet Python en JSON et positionne l'en-tête `Content-Type: application/json` — pas besoin d'appeler `json.dumps` soi-même (voir [[Stdlib Pratique 03 — JSON, sérialisation & désérialisation]]). `data=...` envoie plutôt un corps `application/x-www-form-urlencoded`, pour une API qui attend ce format.

## L'objet `Response`

```python
reponse.status_code     # 200, 404, 500...
reponse.text             # corps brut, en str
reponse.json()           # corps désérialisé depuis du JSON — lève si le corps n'est pas du JSON valide
reponse.headers          # en-têtes de la réponse, dict-like
reponse.ok                # True si status_code < 400
```

```python
reponse = requests.get("https://api.exemple.com/utilisateurs/999")
if reponse.status_code == 404:
    print("utilisateur introuvable")
```

## `raise_for_status()` — transformer un code d'erreur en exception

```python
reponse = requests.get("https://api.exemple.com/utilisateurs/999")
reponse.raise_for_status()   # ne fait rien si 2xx, lève HTTPError sinon
donnees = reponse.json()      # jamais atteint si la ligne précédente a levé
```

> [!warning] `requests` ne lève jamais d'exception sur un 404 ou un 500 par défaut
> Un code 404 ou 500 est une réponse HTTP parfaitement valide du point de vue de `requests` — aucune exception n'est levée automatiquement, contrairement à une erreur réseau. Sans vérifier `status_code` ou appeler `raise_for_status()` soi-même, du code peut continuer à traiter un corps d'erreur comme si la requête avait réussi.

## Exceptions réseau

```python
try:
    reponse = requests.get("https://api.exemple.com/", timeout=5)
    reponse.raise_for_status()
except requests.exceptions.Timeout:
    print("le serveur n'a pas répondu à temps")
except requests.exceptions.ConnectionError:
    print("impossible de joindre le serveur")
except requests.exceptions.HTTPError as e:
    print(f"réponse d'erreur : {e}")
except requests.exceptions.RequestException as e:
    print(f"échec de la requête : {e}")   # capture tout le reste (classe parente commune)
```

## `timeout` — à préciser systématiquement

```python
requests.get("https://api.exemple.com/")              # ❌ pas de limite — peut bloquer indéfiniment
requests.get("https://api.exemple.com/", timeout=5)    # ✅ lève Timeout après 5 secondes
```

> [!warning] Sans `timeout`, une requête peut bloquer le programme indéfiniment
> Contrairement à l'intuition, `requests` n'impose aucune limite de temps par défaut — un serveur qui ne répond jamais (mais ne coupe pas la connexion) bloque l'appel pour toujours. Préciser `timeout=` doit être systématique, pas une option de confort.

## `Session` — réutiliser une connexion et des réglages

```python
with requests.Session() as session:
    session.headers.update({"Authorization": "Bearer token123"})

    reponse1 = session.get("https://api.exemple.com/profil")
    reponse2 = session.get("https://api.exemple.com/commandes")
    # les deux requêtes réutilisent la même connexion TCP et les mêmes en-têtes,
    # sans les répéter à chaque appel
```

Une `Session` évite de répéter les en-têtes, cookies ou l'authentification à chaque appel, et réutilise la connexion TCP sous-jacente entre plusieurs requêtes vers le même hôte — un vrai gain de performance dès que plusieurs appels successifs visent la même API, pas seulement une commodité d'écriture.

## Prérequis & suite

- [[Stdlib Pratique — Index des fiches]] ← retour à l'index du module
- [[Stdlib Pratique 06 — datetime, création, arithmétique & fuseaux horaires]] ← fiche précédente du module
- [[Stdlib Pratique 03 — JSON, sérialisation & désérialisation]] ← prérequis : le format d'échange le plus courant avec une API HTTP
- [[Bases Python 07 — Gestion d'erreurs]] ← prérequis : le `try`/`except` sous-jacent à la gestion des exceptions réseau
- [[Stdlib Pratique 08 — Jinja, moteur de templates]] ← suite

Sources : [requests, le client HTTP de référence — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/requests/)
