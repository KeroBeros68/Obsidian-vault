#python #environnements #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **Anaconda** | Distribution Python complète avec interface graphique, utilisant le canal `defaults`. |
| **Canal (channel)** | Dépôt de paquets conda — `defaults` (Anaconda, conditions payantes pour certaines organisations) ou `conda-forge` (communautaire, gratuit). |
| **Conda** | Gestionnaire d'environnements et de paquets isolant Python lui-même ainsi que les dépendances non-Python (bibliothèques C, CUDA...). Voir [[Environnements 01 — Conda & environnements reproductibles]]. |
| **Environnement épinglé (pinned)** | Environnement dont chaque paquet a une version exacte fixée (`numpy=2.5.4`), garantissant la reproductibilité. |
| **Export `--explicit --md5`** | Export conda exhaustif et spécifique à une plateforme, avec hashes MD5, pour une réplique exacte. |
| **Export `--from-history`** | Export conda portable entre systèmes, ne gardant que les paquets explicitement demandés, sans dépendances transitives. |
| **IPython** | Console Python interactive dont Jupyter réutilise le moteur d'exécution. |
| **Jupyter** | Projet open source pour mélanger code exécutable, texte et graphiques dans un document appelé notebook. Voir [[Environnements 02 — Jupyter — architecture & écosystème]]. |
| **JupyterLab** | Interface Jupyter moderne avec onglets, explorateur de fichiers et terminal. |
| **Kernel** | Processus qui exécute réellement le code d'un notebook et renvoie les résultats ; correspond à l'interpréteur Python d'un environnement conda précis. |
| **Miniconda** | Installeur minimal officiel d'Anaconda, utilisant le canal `defaults`. |
| **Miniforge** | Installeur minimal communautaire de conda, utilisant uniquement le canal `conda-forge`. |
| **`nbconvert --execute`** | Commande relançant un notebook dans un kernel neuf, cellule par cellule, pour vérifier qu'il s'exécute de bout en bout sans erreur — utile en CI. |
| **Notebook (`.ipynb`)** | Document Jupyter mêlant cellules de code et de texte ; stocké en JSON (code, texte, résultats, métadonnées). |
| **`sha256sum -c`** | Vérification d'intégrité d'un fichier téléchargé par comparaison d'empreinte — prouve l'intégrité, pas l'authenticité. |
