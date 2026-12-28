#python #requests #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **`backoff_factor`** | Paramètre de `Retry` qui espace de manière croissante les tentatives successives. |
| **`ConnectionError`** | Exception levée quand le serveur est injoignable (DNS, connexion refusée, réseau coupé). |
| **`HTTPAdapter`** | Adaptateur de transport monté sur une `Session` (`session.mount`), utilisé notamment pour configurer les relances. |
| **`HTTPError`** | Exception levée par `raise_for_status()` sur un code 4xx ou 5xx. |
| **httpx** | Client HTTP à l'API proche de `requests`, avec support `async` et HTTP/2. Voir [[requests 04 — Retries, téléchargements & alternatives]]. |
| **Idempotent** | Se dit d'une requête qui produit le même effet si elle est rejouée (`GET`, `PUT`, `DELETE`), contrairement à un `POST` de création. |
| **`iter_content`** | Méthode de `Response` qui lit le corps par blocs, avec `stream=True`, pour ne pas tout charger en mémoire. |
| **`params=`** | Dictionnaire converti automatiquement en query string encodée (`?cle=valeur`). |
| **`raise_for_status()`** | Méthode de `Response` levant `HTTPError` si le code de statut indique une erreur (4xx/5xx). |
| **`RequestException`** | Classe parente de toutes les exceptions de `requests`. |
| **`Response`** | Objet représentant une réponse HTTP : `status_code`, `headers`, `text`, `content`, `json()`. |
| **`Retry`** | Classe de `urllib3` décrivant une stratégie de relance (nombre de tentatives, codes concernés, délai). |
| **`Session`** | Objet réutilisant la connexion TCP et les réglages (en-têtes, cookies, authentification) entre plusieurs requêtes. Voir [[requests 03 — Sessions, en-têtes & authentification]]. |
| **`stream=True`** | Option qui diffère le téléchargement du corps, lu ensuite par blocs. |
| **`timeout=`** | Délai maximal de connexion et d'attente entre deux paquets ; aucune limite par défaut dans `requests`. Voir [[requests 02 — Erreurs, exceptions & timeouts]]. |
