#python #outillage #conda #reproductibilite

## Le problème que conda résout

```
pip/venv  : isole les paquets Python              — une seule "couche"
conda     : isole Python LUI-MÊME + paquets Python + dépendances non-Python
            (bibliothèques C, CUDA, compilateurs)
```

`pip` dans un `venv` isole les paquets Python, mais suppose qu'un interpréteur Python et les bibliothèques système (C, CUDA...) existent déjà sur la machine. `conda` gère tout cet ensemble — Python lui-même compris — ce qui compte dès qu'un projet dépend de bibliothèques non-Python (calcul scientifique, deep learning).

## Anaconda, Miniconda ou Miniforge

| | Contenu | Canal par défaut |
|---|---|---|
| **Anaconda** | Distribution complète + interface graphique | `defaults` |
| **Miniconda** | Installeur minimal, officiel Anaconda | `defaults` |
| **Miniforge** | Installeur minimal, communautaire | `conda-forge` |

> [!warning] Le canal `defaults` a des conditions d'utilisation payantes pour certaines organisations
> `defaults` (Anaconda/Miniconda) est soumis aux conditions d'utilisation d'Anaconda, qui exigent une licence payante pour certaines organisations au-delà d'un usage individuel. `conda-forge` (Miniforge) est entièrement communautaire et gratuit — c'est le choix recommandé par défaut, sauf besoin spécifique d'Anaconda.

## Installer Miniforge — vérifier avant d'exécuter

```bash
uname -m                                    # vérifier l'architecture (x86_64, aarch64...)

curl -fsSL -O https://.../Miniforge3-26.7.2-0-Linux-x86_64.sh   # version épinglée, PAS "latest"
curl -fsSL -O https://.../Miniforge3-26.7.2-0-Linux-x86_64.sh.sha256

sha256sum -c Miniforge3-26.7.2-0-Linux-x86_64.sh.sha256   # FAILED = ne PAS exécuter

bash Miniforge3-26.7.2-0-Linux-x86_64.sh -b -p "$HOME/miniforge3"
```

> [!warning] Vérifier le hash, jamais `curl | bash`
> `sha256sum -c` confirme que le fichier téléchargé est bit-pour-bit identique à celui publié — un seul octet modifié change complètement l'empreinte. Ça prouve l'**intégrité** (rien n'a été corrompu/altéré), pas l'**authenticité** (que le fichier vient réellement de la source attendue). Exécuter un script téléchargé sans jamais le lire ni vérifier son empreinte (`curl ... | bash`) revient à faire confiance à l'aveugle à tout ce qui est servi par cette URL.

```bash
source "$HOME/miniforge3/bin/activate"   # à refaire dans CHAQUE nouveau terminal
```

> [!tip] `source activate` plutôt que `conda init`
> `conda init` modifie `.bashrc` pour activer conda automatiquement à chaque ouverture de terminal — pratique, mais invasif. `source "$HOME/miniforge3/bin/activate"` active conda pour la session de terminal en cours seulement, sans toucher à la configuration globale ; à refaire à chaque nouveau terminal.

## Créer un environnement avec des versions épinglées

```bash
conda create -n data python=3.12.15 jupyterlab=4.6.4 numpy=2.5.4 pandas=3.0.6 scikit-learn=1.9.1 matplotlib=3.11.2
conda activate data
```

> [!warning] Épingler les versions, pas juste les noms de paquets
> `conda create -n data numpy` installe la dernière version disponible au moment de l'exécution — deux installations à deux dates différentes peuvent donner deux versions différentes, donc des résultats potentiellement différents. `numpy=2.5.4` fixe une version exacte : le même environnement, recréé des mois plus tard, donne les mêmes bibliothèques.

```bash
conda env list          # lister les environnements existants
conda deactivate         # quitter l'environnement actif
```

## Ajouter un paquet, et mélanger avec pip

```bash
conda install nom-du-paquet=1.2.3   # dans un environnement déjà activé
```

> [!tip] Conda d'abord, pip ensuite si nécessaire
> Un paquet absent des canaux conda peut s'installer avec `pip` **à l'intérieur** d'un environnement conda déjà activé — mais installer d'abord `pip` lui-même via `conda install pip` (plutôt que d'utiliser un pip système) garantit que les paquets atterrissent dans le bon environnement, pas ailleurs. Règle générale : conda pour tout ce qui est disponible par ce biais, pip seulement en complément.

## Reproduire un environnement — deux méthodes

```bash
# Méthode 1 — portable entre systèmes, ne garde que ce qui a été demandé explicitement
conda env export --from-history > environment.yml
conda env create -n data -f environment.yml

# Méthode 2 — réplique exacte, spécifique à la plateforme (hashes MD5 inclus)
conda list -n data --explicit --md5 > data-linux-64.txt
conda create -n data --file data-linux-64.txt
```

| Méthode | Portable entre OS | Usage |
|---|---|---|
| `--from-history` | ✅ | Partager un projet, reproduire sur une autre machine/OS |
| `--explicit --md5` | ❌ (lié à la plateforme) | Réplique exacte (CI, reproduire des résultats sur la même plateforme) |

> [!warning] Retirer la ligne `prefix:` avant de partager un `environment.yml`
> `conda env export --from-history` inclut une ligne `prefix:` pointant vers le chemin local de la machine qui a généré le fichier — sans intérêt pour quiconque d'autre, à retirer avant de committer ou partager le fichier.

## Commandes essentielles

| Commande | Rôle |
|---|---|
| `conda create -n <nom> ...` | Créer un environnement |
| `conda activate <nom>` | Activer |
| `conda deactivate` | Quitter l'environnement actif |
| `conda env list` | Lister les environnements |
| `conda install <paquet>=<version>` | Installer un paquet dans l'environnement actif |
| `conda env export --from-history` | Export portable |
| `conda list --explicit --md5` | Export réplique exacte |
| `conda env remove -n <nom>` | Supprimer un environnement |

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| `conda: command not found` | Conda non activé dans ce terminal | `source "$HOME/miniforge3/bin/activate"` |
| `CondaError: Run 'conda init' before 'conda activate'` | Shell non initialisé | Exécuter la ligne `source` ci-dessus avant `conda activate` |
| `sha256sum -c` renvoie `FAILED` | Fichier corrompu ou altéré | Retélécharger — ne jamais exécuter un script dont le hash ne correspond pas |
| `PackagesNotFoundError` | Version ou canal incorrect | Vérifier avec `conda search <paquet>` et `conda config --show channels` |

## Prérequis & suite

- [[Outillage Python — Index des fiches]] ← retour à l'index du module
- [[Outillage Python 01 — Environnements virtuels (venv)]] ← lien : venv isole les paquets Python, conda isole aussi l'interpréteur et les dépendances non-Python
- [[Outillage Python 05 — uv]] ← lien : alternative quand aucune dépendance non-Python n'est nécessaire
- [[Jupyter 01 — Architecture & écosystème]] ← suite : lancer des notebooks dans un environnement conda
