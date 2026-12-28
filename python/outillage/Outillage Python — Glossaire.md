#python #outillage #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **Anaconda** | Distribution Python complète avec interface graphique, utilisant le canal `defaults`. |
| **backend de build** | Outil réellement chargé de construire le paquet (`hatchling`, `setuptools`, `poetry-core`), désigné dans `[build-system]` de `pyproject.toml`. |
| **Canal (channel)** | Dépôt de paquets conda — `defaults` (Anaconda, conditions payantes pour certaines organisations) ou `conda-forge` (communautaire, gratuit). |
| **Conda** | Gestionnaire d'environnements et de paquets isolant Python lui-même ainsi que les dépendances non-Python (bibliothèques C, CUDA...). Voir [[Outillage Python 09 — Conda & environnements reproductibles]]. |
| **Environnement épinglé (pinned)** | Environnement dont chaque paquet a une version exacte fixée (`numpy=2.5.4`), garantissant la reproductibilité. |
| **Export `--explicit --md5`** | Export conda exhaustif et spécifique à une plateforme, avec hashes MD5, pour une réplique exacte. |
| **Export `--from-history`** | Export conda portable entre systèmes, ne gardant que les paquets explicitement demandés, sans dépendances transitives. |
| **formatter** | Outil qui réécrit le style du code (indentation, longueur de ligne) sans changer son comportement. Voir [[Outillage Python 06 — Linting]]. |
| **lint** | Analyse statique du code (sans l'exécuter) pour repérer des problèmes : imports inutilisés, style incohérent, motifs à risque. |
| **lock file** | Fichier qui fige les versions exactes de toutes les dépendances, transitives comprises (`poetry.lock`, `uv.lock`) — garantit une installation reproductible, contrairement à `requirements.txt` seul. |
| **Miniconda** | Installeur minimal officiel d'Anaconda, utilisant le canal `defaults`. |
| **Miniforge** | Installeur minimal communautaire de conda, utilisant uniquement le canal `conda-forge`. |
| **pipx** | Installe des outils CLI Python dans des environnements isolés automatiquement, en n'exposant globalement que leur exécutable. Voir [[Outillage Python 03 — pipx]]. |
| **Poetry** | Gestionnaire de dépendances et de packaging basé sur `pyproject.toml` et un fichier `poetry.lock`. Voir [[Outillage Python 04 — Poetry]]. |
| **pyenv** | Gère plusieurs versions de Python installées en parallèle sur une même machine, sans toucher à l'installation système. Voir [[Outillage Python 02 — pyenv]]. |
| **PyPI** | Python Package Index — dépôt public officiel des paquets installables via `pip install nom-paquet`. |
| **pyproject.toml** | Fichier de configuration standard (PEP 517/518/621) décrivant dépendances, métadonnées et backend de build d'un projet Python. |
| **Ruff** | Linter et formatter Python écrit en Rust, remplace `flake8` + `isort` + `black` en un seul outil rapide. Voir [[Outillage Python 07 — Ruff]]. |
| **sdist** | Source distribution — archive du code source d'un paquet, nécessitant une étape de build à l'installation. |
| **`sha256sum -c`** | Vérification d'intégrité d'un fichier téléchargé par comparaison d'empreinte — prouve l'intégrité, pas l'authenticité. |
| **TestPyPI** | Instance séparée de PyPI dédiée aux publications d'essai, sans consommer le nom ou la version sur l'index réel. |
| **twine** | Outil de publication qui envoie les paquets construits (`dist/*`) vers PyPI ou TestPyPI. |
| **uv** | Gestionnaire Python nouvelle génération (Rust, Astral) visant à remplacer `pip`/`venv`/`pyenv`/une partie de Poetry par un seul binaire rapide. Voir [[Outillage Python 05 — uv]]. |
| **venv** | Module standard créant un environnement virtuel isolé, avec son propre `site-packages`, pour les dépendances d'un projet. Voir [[Outillage Python 01 — Environnements virtuels (venv)]]. |
| **wheel** | Format binaire de distribution Python, prêt à installer directement sans étape de build côté utilisateur. |
