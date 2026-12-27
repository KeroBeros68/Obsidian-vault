#python #outillage #uv #performance

## Un seul outil pour venv, pyenv et Poetry

```bash
uv venv                      # équivalent de python -m venv, en bien plus rapide
uv pip install requests      # équivalent de pip install, dans le venv courant
uv python install 3.12       # équivalent de pyenv install
```

`uv` (Astral, les créateurs de [[Outillage Python 07 — Ruff]]) est écrit en Rust et vise à remplacer la chaîne d'outils `pip` + `venv` + `pyenv` + en partie `Poetry` par un seul binaire, avec des commandes volontairement proches de celles de `pip` pour rester familières. L'argument principal n'est pas fonctionnel mais la vitesse : résolution de dépendances et installations plusieurs dizaines de fois plus rapides, grâce à l'implémentation native et à un cache global partagé entre projets.

## Mode projet : l'équivalent de Poetry

```bash
uv init mon-projet           # crée pyproject.toml
uv add requests              # ajoute une dépendance, résout, écrit uv.lock
uv sync                      # installe exactement ce que uv.lock décrit
uv run python script.py      # exécute dans le venv du projet, géré automatiquement
```

Comme Poetry, `uv` en mode projet maintient un fichier de verrouillage (`uv.lock`) à côté de `pyproject.toml` et gère lui-même le venv associé — `uv sync` et `poetry install` jouent le même rôle, avec un format de lock différent et non interchangeable.

> [!tip] `uv` lit aussi les projets Poetry existants
> `uv` sait installer depuis un `pyproject.toml` qui suit le standard `[project]` (PEP 621), que le projet ait été initié par Poetry, `uv` ou un autre outil — la migration d'un projet existant ne nécessite pas toujours de tout réécrire.

> [!warning] Écosystème encore jeune (par rapport à pip/Poetry)
> `uv` évolue vite et certaines intégrations tierces (plugins IDE, CI préconfigurées) supposent encore `pip` ou `Poetry` par défaut. Vérifier la compatibilité d'un workflow existant avant de migrer un projet en production, plutôt que de supposer une parité totale.

## Prérequis & suite

- [[Outillage Python — Index des fiches]] ← retour à l'index du module
- [[Outillage Python 02 — pyenv]] ← prérequis : le problème de gestion de versions que uv absorbe
- [[Outillage Python 04 — Poetry]] ← prérequis : le problème de gestion de dépendances que uv absorbe aussi
- [[Outillage Python 07 — Ruff]] ← lien : même éditeur (Astral), même philosophie de rapidité

Sources : [uv, le gestionnaire de paquets Python nouvelle génération — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/uv/)
