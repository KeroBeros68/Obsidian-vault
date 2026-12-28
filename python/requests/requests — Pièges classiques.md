#python #requests #pièges #erreurs #debugging

## 🪤 Piège 1 — Oublier `timeout`

```python
requests.get("https://api-lente.exemple.com/")              # ❌ peut bloquer indéfiniment
requests.get("https://api-lente.exemple.com/", timeout=5)   # ✅
```

> [!warning] Aucun délai par défaut
> Un serveur qui accepte la connexion sans jamais répondre bloque le programme pour toujours. Voir [[requests 02 — Erreurs, exceptions & timeouts]].

---

## 🪤 Piège 2 — Ignorer un code 404/500

```python
reponse = requests.get("https://api.exemple.com/utilisateurs/999", timeout=5)
donnees = reponse.json()   # ❌ traite un corps d'erreur comme une réponse normale
```

`requests` ne lève jamais d'exception sur un code d'erreur HTTP : `raise_for_status()` ou un test explicite de `status_code` sont nécessaires.

---

## 🪤 Piège 3 — `data=` au lieu de `json=`

```python
requests.post(url, data={"nom": "Alice"}, timeout=5)   # ❌ envoyé comme formulaire
requests.post(url, json={"nom": "Alice"}, timeout=5)   # ✅ envoyé en JSON
```

> [!tip] Lire ce que l'API attend
> Une API JSON qui reçoit un formulaire encodé répond souvent par une erreur 400 ou 415 peu explicite. `json=` sérialise et positionne `Content-Type: application/json`.

---

## 🪤 Piège 4 — Créer une connexion par appel dans une boucle

```python
for id_ in ids:
    requests.get(f"{base}/items/{id_}", timeout=5)   # ❌ nouvelle connexion TCP + TLS à chaque tour
```

Une `Session` réutilise la connexion vers le même hôte (voir [[requests 03 — Sessions, en-têtes & authentification]]) : sur des centaines d'appels, la différence se compte en secondes.

---

## 🪤 Piège 5 — Relancer automatiquement un `POST`

Une stratégie `Retry` appliquée à tous les verbes peut rejouer une création déjà traitée côté serveur (commande ou paiement en double). Limiter `allowed_methods` aux verbes idempotents — voir [[requests 04 — Retries, téléchargements & alternatives]].

---

## 🪤 Piège 6 — Télécharger un gros fichier sans `stream=True`

Sans `stream=True`, tout le corps est chargé en mémoire avant que le code ne reprenne la main. Pour un fichier volumineux : `stream=True` + `iter_content()`.

---

## 🪤 Piège 7 — Utiliser `requests` dans du code `async`

Un appel `requests.get` dans une coroutine bloque toute la boucle d'événements le temps de la réponse : les autres tâches attendent. Dans du code `async`, utiliser `httpx.AsyncClient`.

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `timeout` omis | Toujours `timeout=` sur chaque appel |
| Code d'erreur ignoré | `raise_for_status()` ou test de `status_code` |
| `data=` vers une API JSON | `json=` |
| Une connexion par appel | `requests.Session()` |
| Relance d'un `POST` | `allowed_methods` limité aux verbes idempotents |
| Gros fichier en mémoire | `stream=True` + `iter_content()` |
| `requests` dans du code `async` | `httpx.AsyncClient` |
