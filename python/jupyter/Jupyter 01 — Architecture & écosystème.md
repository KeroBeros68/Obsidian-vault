#python #jupyter #notebook #architecture

## Qu'est-ce que Jupyter

Un **notebook** mélange code exécutable, texte formaté, équations et graphiques dans un seul document. Le nom vient de **Ju**lia, **Pyt**hon et **R**, les trois langages d'origine — aujourd'hui des dizaines de langages sont supportés via des *kernels*, mais Python domine largement l'usage. Jupyter est l'héritier direct d'**IPython**, la console Python interactive dont il réutilise le moteur d'exécution.

## Architecture — trois composants

```
Navigateur (cellules éditées/exécutées)
        │
        ▼
Serveur Jupyter (orchestre, sert l'interface)
        │
        ▼
Kernel (exécute réellement le code — Python, R...)
        │
        ▼
Résultat ──────────────────→ remonte jusqu'au navigateur
```

- **Serveur** : processus local (ou distant) qui orchestre tout et sert l'interface web.
- **Interface web** : où les cellules sont éditées et lancées, dans le navigateur.
- **Kernel** : exécute réellement le code et renvoie le résultat.
- **Fichier `.ipynb`** : le notebook sauvegardé par le serveur — un JSON contenant code, texte, résultats et métadonnées. C'est ce fichier qui est partagé ou versionné.

## État et environnement du kernel

> [!info] Les variables persistent entre les cellules, tant que le kernel vit
> Une variable créée dans une cellule reste disponible dans les suivantes — le kernel maintient un état mémoire continu. Redémarrer le kernel repart d'un état propre ; c'est la première chose à essayer quand un notebook se comporte de façon incohérente.

> [!warning] Le kernel est l'interpréteur Python d'un environnement conda précis
> Le kernel actif correspond à l'environnement conda dans lequel Jupyter (via le paquet `ipykernel`) a été installé — il apparaît dans l'interface comme « Python 3 (ipykernel) ». Si un `import` fonctionne dans un terminal mais échoue dans le notebook, c'est presque toujours que le kernel pointe vers un environnement différent de celui attendu — voir [[Outillage Python 09 — Conda & environnements reproductibles]].

## L'écosystème Jupyter

| Outil | Rôle |
|---|---|
| **Jupyter Notebook** | Interface classique, simple, un notebook à la fois |
| **JupyterLab** | Interface moderne : onglets, explorateur de fichiers, éditeur — pour des projets structurés |
| **JupyterHub** | Jupyter centralisé multi-utilisateur, pour équipes/enseignement |
| **Voilà** | Transforme un notebook en application web (dashboard partageable) |
| **Google Colab** | Jupyter dans le cloud, GPU gratuit, PyTorch/TensorFlow préinstallés — dépendant de Google, sessions limitées |

> [!tip] JupyterLab par défaut
> Les deux interfaces ouvrent les mêmes fichiers `.ipynb` — la différence est purement ergonomique. JupyterLab offre tout ce que fait Notebook, en ajoutant onglets, explorateur et terminal : commencer directement par JupyterLab évite de changer d'outil en cours de route quand un projet grossit.

## Usages typiques

- **Data science** : explorer, nettoyer, visualiser, entraîner un modèle étape par étape.
- **Recherche** : un cahier de laboratoire numérique reproductible.
- **Enseignement** : théorie, code et résultats dans un seul document.
- **Prototypage** : tester rapidement une API, une bibliothèque, un algorithme.

## Les limites de Jupyter

> [!warning] Pas un IDE complet
> Le débogage reste limité (pas de points d'arrêt riches), le suivi Git est pénible (les diffs JSON d'un `.ipynb` sont illisibles bruts — l'outil `nbdime` existe pour les nettoyer), et passer en production nécessite généralement de convertir le notebook en script. Pour du développement d'application structuré, un éditeur comme VS Code (qui sait aussi ouvrir des notebooks) reste préférable.

## Prérequis & suite

- [[Jupyter — Index des fiches]] ← retour à l'index du module
- [[Outillage Python 09 — Conda & environnements reproductibles]] ← prérequis : l'environnement qui alimente le kernel
- [[Jupyter 02 — Premier notebook]] ← suite logique, mise en pratique
