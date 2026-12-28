#python #stdlib-pratique #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **`basicConfig`** | Configuration rapide du logging (niveau, format, destination) — n'a d'effet qu'au premier appel, sauf `force=True`. |
| **`datetime` aware / naïf** | Un `datetime` *aware* porte une information de fuseau horaire (`tzinfo`) ; un `datetime` *naïf* non — comparer les deux lève `TypeError`. |
| **`default` (json)** | Paramètre de `json.dumps` appelé pour tout objet non nativement sérialisable, doit retourner une valeur convertible en JSON. |
| **`dump` / `dumps`** | `dump` écrit directement dans un fichier déjà ouvert ; `dumps` produit une chaîne JSON en mémoire. |
| **Formatter (logging)** | Objet définissant la mise en forme d'un message de log (`%(asctime)s`, `%(levelname)s`...). |
| **`getLogger(__name__)`** | Pattern standard pour obtenir un logger nommé d'après le module courant, plutôt que le logger racine implicite. |
| **Handler (logging)** | Objet définissant où un log est envoyé (console, fichier) — possède son propre seuil de niveau, indépendant du logger. |
| **`JSONDecodeError`** | Exception levée par `json.loads`/`json.load` sur un JSON syntaxiquement invalide — sous-classe de `ValueError`. |
| **Mode binaire (`"rb"`/`"wb"`)** | Mode d'ouverture de fichier manipulant des `bytes` plutôt que des `str` — aucun encodage de texte appliqué. |
| **Niveau de log** | Gravité d'un message (`DEBUG` < `INFO` < `WARNING` < `ERROR` < `CRITICAL`) — filtre les messages en dessous d'un seuil configuré. |
| **`object_hook`** | Paramètre de `json.loads` permettant de reconstruire un type personnalisé à partir de chaque objet JSON décodé. |
| **`Path`** | Classe de `pathlib` représentant un chemin de fichier comme un objet, avec l'opérateur `/` pour le construire. |
| **PyYAML** | Bibliothèque tierce (hors stdlib) de référence pour lire/écrire du YAML en Python. |
| **`safe_load` (YAML)** | Fonction de PyYAML restreignant le chargement aux types natifs — à préférer systématiquement à `yaml.load` sans `Loader` explicite, qui peut exécuter du code arbitraire. |
| **`timedelta`** | Type représentant un écart entre deux instants (une durée), pas un instant lui-même — résultat d'une soustraction entre deux `datetime`. |
| **`zoneinfo`** | Module standard (Python 3.9+) fournissant les fuseaux horaires IANA (`ZoneInfo("Europe/Paris")`), remplace l'ancienne bibliothèque tierce `pytz`. |
