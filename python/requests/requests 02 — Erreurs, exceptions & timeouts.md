#python #requests #http #erreurs

## Un 404 n'est pas une exception

```python
reponse = requests.get("https://api.exemple.com/utilisateurs/999", timeout=5)
print(reponse.status_code)   # 404 — aucune exception levée
```

Pour `requests`, un code 404 ou 500 est une réponse HTTP parfaitement valide : le serveur a répondu. Seules les erreurs **réseau** (serveur injoignable, délai dépassé) lèvent une exception automatiquement.

## `raise_for_status()` — transformer un code d'erreur en exception

```python
reponse = requests.get("https://api.exemple.com/utilisateurs/999", timeout=5)
reponse.raise_for_status()   # ne fait rien si 2xx/3xx, lève HTTPError si 4xx/5xx
donnees = reponse.json()     # jamais atteint en cas d'erreur
```

> [!warning] Sans vérification, un corps d'erreur passe pour une réponse normale
> Sans `raise_for_status()` ni test de `status_code`, le code continue et traite le message d'erreur de l'API comme des données valides, ou échoue plus loin sur un `KeyError` sans rapport apparent avec la vraie cause.

## La hiérarchie des exceptions

```
RequestException                 ← parente commune, capture tout
 ├── ConnectionError            ← serveur injoignable, DNS, connexion refusée
 ├── Timeout
 │    ├── ConnectTimeout       ← connexion non établie à temps
 │    └── ReadTimeout          ← connecté, mais réponse trop lente
 ├── HTTPError                  ← levée par raise_for_status()
 └── TooManyRedirects
```

```python
try:
    reponse = requests.get("https://api.exemple.com/", timeout=5)
    reponse.raise_for_status()
except requests.exceptions.Timeout:
    print("le serveur n'a pas répondu à temps")
except requests.exceptions.ConnectionError:
    print("impossible de joindre le serveur")
except requests.exceptions.HTTPError as e:
    print(f"réponse d'erreur : {e.response.status_code}")
except requests.exceptions.RequestException as e:
    print(f"échec de la requête : {e}")
```

L'ordre des `except` compte : du plus précis au plus général, `RequestException` en dernier (voir [[Bases Python 07 — Gestion d'erreurs]]).

## `timeout` — à préciser systématiquement

```python
requests.get(url)                  # ❌ aucune limite : peut bloquer indéfiniment
requests.get(url, timeout=5)       # ✅ 5 s pour la connexion, 5 s entre deux paquets reçus
requests.get(url, timeout=(3, 30)) # ✅ 3 s pour se connecter, 30 s pour lire la réponse
```

> [!warning] `requests` n'impose aucun délai par défaut
> Un serveur qui accepte la connexion mais ne répond jamais bloque l'appel pour toujours, et avec lui tout le programme. `timeout=` doit apparaître sur chaque requête, pas seulement « quand l'API est lente ».

> [!tip] Le timeout de lecture n'est pas une durée totale
> `timeout=30` limite le temps d'**attente entre deux paquets**, pas la durée complète du téléchargement : un gros fichier qui arrive lentement mais régulièrement peut prendre bien plus de 30 secondes sans lever `ReadTimeout`.

## Prérequis & suite

- [[requests — Index des fiches]] ← retour à l'index du module
- [[requests 01 — Bases, GET & POST]] ← fiche précédente du module
- [[Bases Python 07 — Gestion d'erreurs]] ← prérequis : `try`/`except` et hiérarchie d'exceptions
- [[requests 03 — Sessions, en-têtes & authentification]] ← suite

Sources : [requests, le client HTTP de référence — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/requests/)
