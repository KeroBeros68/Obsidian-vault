#python #jupyter #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **IPython** | Console Python interactive dont Jupyter réutilise le moteur d'exécution. |
| **Jupyter** | Projet open source pour mélanger code exécutable, texte et graphiques dans un document appelé notebook. Voir [[Jupyter 01 — Architecture & écosystème]]. |
| **JupyterLab** | Interface Jupyter moderne avec onglets, explorateur de fichiers et terminal. |
| **Kernel** | Processus qui exécute réellement le code d'un notebook et renvoie les résultats ; correspond à l'interpréteur Python d'un environnement conda précis. |
| **`nbconvert --execute`** | Commande relançant un notebook dans un kernel neuf, cellule par cellule, pour vérifier qu'il s'exécute de bout en bout sans erreur — utile en CI. |
| **Notebook (`.ipynb`)** | Document Jupyter mêlant cellules de code et de texte ; stocké en JSON (code, texte, résultats, métadonnées). |
