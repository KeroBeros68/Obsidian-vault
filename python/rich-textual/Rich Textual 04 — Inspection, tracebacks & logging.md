#python #rich-textual #rich #debugging #logging

## `rich.inspect` — explorer un objet inconnu

```python
from rich import inspect

import requests
reponse = requests.get("https://example.com")
inspect(reponse, methods=True)
```

`inspect()` affiche attributs, valeurs, docstring et méthodes disponibles d'un objet Python directement dans le terminal, formaté et coloré — utile en exploration interactive pour comprendre rapidement un objet renvoyé par une bibliothèque tierce, sans ouvrir la documentation ou le code source.

## Tracebacks enrichis

```python
from rich.traceback import install
install(show_locals=True)

def diviser(a, b):
    return a / b

diviser(10, 0)
```

Une fois `install()` appelée, toute exception non interceptée s'affiche avec coloration syntaxique du code, chemin de fichier cliquable (selon le terminal) et, avec `show_locals=True`, la valeur des variables locales à chaque niveau de la pile — une trace Python standard n'affiche que les noms de fichiers, lignes et l'expression fautive, sans les valeurs qui ont mené à l'erreur.

> [!tip] `install()` une seule fois, au point d'entrée du programme
> Appeler `rich.traceback.install()` tôt (début de `main.py`, ou dans la configuration d'un script) remplace le gestionnaire d'exceptions non interceptées pour tout le programme — pas besoin de l'appeler à nouveau ailleurs.

## `RichHandler` — brancher Rich sur le module `logging`

```python
import logging
from rich.logging import RichHandler

logging.basicConfig(
    level="INFO",
    format="%(message)s",
    handlers=[RichHandler(rich_tracebacks=True)],
)

logger = logging.getLogger(__name__)
logger.info("Serveur démarré")
logger.warning("Configuration par défaut utilisée")
```

`RichHandler` s'intègre au système de `logging` de la bibliothèque standard exactement comme n'importe quel autre handler (voir [[Stdlib Pratique 05 — Logging, niveaux, handlers & getLogger]]) — seul le rendu change : niveau coloré, horodatage aligné, et `rich_tracebacks=True` applique le même traceback enrichi aux exceptions loguées via `logger.exception()`.

> [!warning] `RichHandler` remplace le rendu, pas la logique de niveaux
> `RichHandler` est un handler parmi d'autres : la hiérarchie de loggers, les niveaux (`DEBUG`/`INFO`/`WARNING`...) et la propagation fonctionnent exactement comme sans lui. Ne pas s'attendre à un comportement de filtrage différent — seule l'apparence de la sortie change.

## Prérequis & suite

- [[Rich & Textual — Index des fiches]] ← retour à l'index du module
- [[Rich Textual 03 — Progress bars & status]] ← fiche précédente du module
- [[Stdlib Pratique 05 — Logging, niveaux, handlers & getLogger]] ← prérequis : le système de logging que RichHandler enrichit
- [[Rich Textual 05 — Architecture d'une app Textual]] ← suite

Sources : [Rich, embellir la sortie terminal en Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/rich/)
