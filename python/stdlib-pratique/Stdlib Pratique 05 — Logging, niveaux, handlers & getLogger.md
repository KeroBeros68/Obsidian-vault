#python #stdlib-pratique #logging

## Pourquoi pas simplement `print()`

`print()` n'a qu'un seul niveau d'importance et qu'une seule destination (la sortie standard). `logging` ajoute ce qui manque pour un vrai diagnostic en production : un **niveau de gravité** par message, une **destination** configurable (console, fichier, les deux), et la possibilité de **désactiver** certains messages sans toucher au code qui les émet.

## Les cinq niveaux, du moins au plus grave

```python
import logging

logging.debug("détail technique, utile seulement en développement")
logging.info("événement normal — un processus a démarré")
logging.warning("situation inattendue, mais l'exécution continue")
logging.error("une opération a échoué")
logging.critical("le programme ne peut plus continuer normalement")
```

Chaque niveau a un ordre numérique croissant (`DEBUG=10`, `INFO=20`, `WARNING=30`, `ERROR=40`, `CRITICAL=50`) — configurer un seuil filtre tout message en dessous.

```python
logging.basicConfig(level=logging.INFO)
logging.debug("ceci n'apparaît pas — DEBUG < INFO")
logging.info("ceci apparaît")
```

## `getLogger(__name__)` plutôt que le logger racine directement

```python
# mon_module.py
import logging

logger = logging.getLogger(__name__)   # nom = "mon_module" (ou "package.mon_module")

def traiter(donnees):
    logger.info("traitement de %d éléments", len(donnees))
```

> [!tip] Pourquoi `__name__` et pas une chaîne arbitraire
> `__name__` donne au logger le nom du module où il est créé — les logs affichent d'où ils viennent sans effort supplémentaire, et la hiérarchie de noms (`package.sous_module`) permet de configurer un niveau différent par partie de l'application (ex. mettre `DEBUG` uniquement sur un sous-module en cours de diagnostic, sans toucher au reste).

> [!warning] Les appels directs `logging.info(...)` passent tous par le logger racine
> `logging.debug(...)`, `logging.info(...)` etc. au niveau module de `logging` utilisent un logger racine implicite partagé par tout le programme, y compris les bibliothèques tierces important `logging`. Dans du code destiné à être réutilisé (un module, un paquet), toujours créer et utiliser son propre `logger = logging.getLogger(__name__)` plutôt que les fonctions globales — un script ponctuel isolé peut se contenter du logger racine.

## Le message lui-même : passer les arguments, pas une f-string

```python
logger.info(f"traitement de {len(donnees)} éléments")   # ⚠️ toujours formaté, même si le log est filtré
logger.info("traitement de %d éléments", len(donnees))   # ✅ formaté seulement si le message est émis
```

Avec `%s`/`%d` et des arguments séparés, le formatage ne s'exécute que si le niveau du message passe le filtre — avec une f-string, la conversion en chaîne a déjà eu lieu avant même que `logger.info` ne décide de filtrer ou non, un coût inutile si le niveau est désactivé (notamment pour des arguments coûteux à afficher).

## `basicConfig` — configuration rapide

```python
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
    filename="app.log",   # omis : écrit sur la console (stderr) par défaut
)
```

> [!warning] `basicConfig` n'a d'effet qu'au premier appel
> Si le logger racine a déjà un handler configuré (par un import antérieur, une bibliothèque tierce), `basicConfig` appelé une seconde fois ne fait rien par défaut. Passer `force=True` pour réinitialiser explicitement la configuration si nécessaire.

## Handlers et formatters — plusieurs destinations à la fois

```python
logger = logging.getLogger(__name__)
logger.setLevel(logging.DEBUG)

handler_fichier = logging.FileHandler("app.log")
handler_fichier.setLevel(logging.WARNING)             # seuls WARNING+ vont dans le fichier

handler_console = logging.StreamHandler()
handler_console.setLevel(logging.DEBUG)                 # tout va sur la console

formatter = logging.Formatter("%(asctime)s [%(levelname)s] %(message)s")
handler_fichier.setFormatter(formatter)
handler_console.setFormatter(formatter)

logger.addHandler(handler_fichier)
logger.addHandler(handler_console)
```

Chaque handler a son propre seuil, indépendant du seuil du logger — le niveau du logger filtre d'abord, puis chaque handler filtre à nouveau pour sa destination. Un message peut ainsi apparaître sur la console (seuil bas) sans être écrit dans le fichier (seuil plus élevé).

## Logger une exception avec sa trace complète

```python
try:
    risque()
except Exception:
    logger.exception("échec du traitement")   # inclut automatiquement la stack trace
    # équivalent à logger.error("...", exc_info=True)
```

`logger.exception` ne s'utilise que dans un bloc `except` — il capture automatiquement la trace de l'exception en cours, sans avoir à la formater soi-même (voir [[Bases Python 07 — Gestion d'erreurs]] pour le rappel du bloc `try`/`except` sous-jacent).

## Prérequis & suite

- [[Stdlib Pratique — Index des fiches]] ← retour à l'index du module
- [[Stdlib Pratique 04 — YAML, PyYAML]] ← fiche précédente du module
- [[Bases Python 07 — Gestion d'erreurs]] ← prérequis : le `try`/`except` sous-jacent à `logger.exception`
- [[Stdlib Pratique 06 — datetime, création, arithmétique & fuseaux horaires]] ← suite

Sources : [Le module logging en Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/logging/)
