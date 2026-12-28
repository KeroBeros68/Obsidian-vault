#python #requests #http #retry #httpx

## Relancer automatiquement les requêtes qui échouent

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.retry import Retry

strategie = Retry(
    total=3,                                   # 3 nouvelles tentatives au maximum
    backoff_factor=1,                          # attente croissante entre deux tentatives
    status_forcelist=[429, 500, 502, 503, 504],
    allowed_methods=["GET", "HEAD"],
)

session = requests.Session()
session.mount("https://", HTTPAdapter(max_retries=strategie))

reponse = session.get("https://api.exemple.com/donnees", timeout=5)
```

`requests` ne relance rien par défaut. Un `HTTPAdapter` monté sur la session, configuré avec un `Retry` de `urllib3` (la bibliothèque sur laquelle repose `requests`), relance les erreurs passagères : surcharge du serveur (503), limitation de débit (429), coupure réseau.

> [!warning] Ne relancer que les requêtes idempotentes
> Rejouer un `GET` est sans risque. Rejouer un `POST` qui a peut-être déjà été traité côté serveur peut créer une commande ou un paiement en double. `allowed_methods` limite les relances aux verbes sans effet de bord.

> [!tip] Le backoff évite d'aggraver la surcharge
> Relancer immédiatement un serveur déjà saturé l'enfonce davantage. `backoff_factor` espace les tentatives de manière croissante, ce qui laisse au service le temps de se rétablir.

## Télécharger un gros fichier sans tout charger en mémoire

```python
with requests.get("https://exemple.com/archive.zip", stream=True, timeout=(3, 30)) as r:
    r.raise_for_status()
    with open("archive.zip", "wb") as f:
        for bloc in r.iter_content(chunk_size=8192):
            f.write(bloc)
```

Sans `stream=True`, `requests` télécharge tout le corps en mémoire avant de rendre la main : un fichier de plusieurs Go peut saturer la RAM. Avec `stream=True`, le corps est lu par blocs au fil de `iter_content` (voir [[Stdlib Pratique 01 — Fichiers, lecture & écriture]] pour l'écriture en mode binaire). Une barre de progression s'ajoute facilement avec [[tqdm — Index des fiches]].

## `requests` ou `httpx` ?

| Besoin | Outil |
|---|---|
| Scripts, outils CLI, appels synchrones simples | `requests` |
| Code `async` (FastAPI, `asyncio`) | `httpx` (`httpx.AsyncClient`) |
| HTTP/2 | `httpx` |
| Timeout par défaut | `httpx` en impose un (5 s), `requests` aucun |

`httpx` reprend volontairement une API très proche de celle de `requests` (`httpx.get`, `Client` à la place de `Session`) et ajoute un client asynchrone. Dans du code `async` (voir [[asyncio — Index des fiches]]), `requests` bloque toute la boucle d'événements pendant l'attente réseau : c'est le cas où il faut changer d'outil.

## Prérequis & suite

- [[requests — Index des fiches]] ← retour à l'index du module
- [[requests 03 — Sessions, en-têtes & authentification]] ← fiche précédente du module
- [[asyncio — Index des fiches]] ← lien : pourquoi `requests` ne convient pas dans du code asynchrone
- [[Python — Home]] ← retour module Python

Sources : [requests, le client HTTP de référence — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/requests/)
