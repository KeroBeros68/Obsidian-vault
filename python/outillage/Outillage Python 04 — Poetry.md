#python #outillage #poetry #dependances

## Un seul fichier pour tout décrire

```toml
# pyproject.toml
[tool.poetry]
name = "mon-projet"
version = "0.1.0"

[tool.poetry.dependencies]
python = "^3.12"
requests = "^2.31"

[tool.poetry.group.dev.dependencies]
pytest = "^8.0"
```

`Poetry` remplace la combinaison `requirements.txt` + `setup.py` + `venv` géré à la main par un seul fichier, `pyproject.toml`, qui décrit à la fois les dépendances de production, les dépendances de développement, et les métadonnées du paquet (nom, version) utilisées pour le publier — voir [[Outillage Python 08 — Packaging & PyPI]].

## Le fichier de verrouillage (`poetry.lock`)

```bash
poetry add requests        # ajoute la dépendance, résout les versions, met à jour poetry.lock
poetry install              # installe exactement ce que poetry.lock décrit
```

`pyproject.toml` exprime des contraintes (`^2.31` = compatible avec 2.31, jusqu'à la prochaine version majeure) ; `poetry.lock` fige les versions **exactes** réellement installées, dépendances transitives comprises. Deux machines qui installent depuis le même `poetry.lock` obtiennent un arbre de dépendances identique au paquet près — ce que `requirements.txt` seul ne garantit pas.

> [!tip] `poetry.lock` se commite, `pyproject.toml` aussi
> Contrairement à `.venv` (jamais commité), le lock file fait partie du dépôt : c'est lui qui garantit que toute l'équipe (ou soi-même sur une autre machine) installe exactement les mêmes versions.

## venv géré automatiquement

```bash
poetry install               # crée son propre venv si aucun n'est actif
poetry run python script.py  # exécute dans le venv de Poetry, sans l'activer manuellement
poetry shell                 # ouvre un sous-shell avec le venv déjà activé
```

Poetry crée et gère son propre environnement virtuel en coulisses — pas besoin d'appeler `python -m venv` séparément ; `poetry run` ou `poetry shell` suffisent pour exécuter du code dans le bon environnement.

> [!warning] Dépendances de prod et de dev mélangées sans groupes
> Sans `[tool.poetry.group.dev.dependencies]`, une dépendance de test (`pytest`) ajoutée avec `poetry add pytest` finit dans les dépendances de production par défaut — installée inutilement partout où le paquet est déployé. Les groupes de dépendances séparent explicitement ce qui est nécessaire à l'exécution de ce qui ne sert qu'au développement.

## Prérequis & suite

- [[Outillage Python — Index des fiches]] ← retour à l'index du module
- [[Outillage Python 01 — Environnements virtuels (venv)]] ← prérequis : le problème que Poetry automatise
- [[Outillage Python 05 — uv]] ← suite : une alternative plus rapide au même problème
- [[Outillage Python 08 — Packaging & PyPI]] ← suite : publier le paquet décrit par pyproject.toml

Sources : [Poetry, gestion de dépendances Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/poetry/)
