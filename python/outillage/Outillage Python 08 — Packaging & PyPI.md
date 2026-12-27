#python #outillage #packaging #pypi

## De pyproject.toml au paquet distribuable

```toml
# pyproject.toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "mon-paquet"
version = "0.1.0"
dependencies = ["requests"]
```

Depuis la standardisation PEP 517/518, `pyproject.toml` est le point d'entrée unique pour construire un paquet Python — il remplace l'ancien `setup.py` exécuté comme un script arbitraire, en décrivant la configuration de façon déclarative. La section `[build-system]` choisit le *backend* qui fait réellement la construction (`hatchling`, `setuptools`, ou `poetry-core` si le projet utilise [[Outillage Python 04 — Poetry]]) — l'outil en surface change, le fichier qui pilote la construction reste le même standard.

## Construire : sdist et wheel

```bash
python -m build
# → dist/mon_paquet-0.1.0.tar.gz     (sdist : source, nécessite une étape de build à l'installation)
# → dist/mon_paquet-0.1.0-py3-none-any.whl   (wheel : déjà prêt à installer, pas de build côté utilisateur)
```

Un `wheel` est le format binaire préféré pour l'installation (`pip` le décompresse directement) ; une `sdist` (source distribution) contient le code source et sert de secours quand aucun wheel compatible n'existe pour la plateforme cible, ou de base pour en reconstruire un.

## Publier sur PyPI

```bash
pip install twine
twine upload --repository testpypi dist/*    # répétition / vérification, environnement de test
twine upload dist/*                           # publication réelle sur pypi.org
```

`TestPyPI` est une instance séparée de l'index officiel, dédiée à vérifier qu'un paquet s'installe correctement avant la publication définitive — un essai raté dessus ne consomme ni le nom du paquet ni le numéro de version sur l'index réel.

> [!warning] Un numéro de version déjà publié est définitif
> PyPI refuse de republier un paquet sous un numéro de version déjà existant, même pour corriger une erreur triviale — il faut incrémenter la version (`0.1.0` → `0.1.1`) avant de republier. Il n'existe aucune façon d'écraser une version déjà en ligne.

> [!tip] `__version__` unique, pas dupliqué
> Faire lire la version depuis un seul endroit (`pyproject.toml`, ou un attribut `__version__` que `pyproject.toml` référence dynamiquement) évite l'oubli classique : mettre à jour `pyproject.toml` mais pas la constante `__version__` du paquet, ou l'inverse — les deux finissant par diverger silencieusement.

## Prérequis & suite

- [[Outillage Python — Index des fiches]] ← retour à l'index du module
- [[Outillage Python 04 — Poetry]] ← prérequis : `poetry build`/`poetry publish` font la même chose via un backend différent
- [[Outillage Python 01 — Environnements virtuels (venv)]] ← lien : installer le paquet construit dans un environnement isolé pour le tester
- [[Python — Home]] ← retour module Python

Sources : [Packaging et publication sur PyPI — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/packaging-pypi/)
