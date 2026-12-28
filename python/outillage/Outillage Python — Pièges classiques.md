#python #outillage #pièges #erreurs #debugging

## 🪤 Piège 1 — `pip install` sans venv activé

```bash
pip install requests   # ❌ si .venv n'est pas activé, installe globalement
```

> [!warning] Le script continue à chercher dans `.venv`
> Si l'environnement virtuel du projet n'est pas activé, `pip install` installe dans l'environnement global (ou système) — le script du projet, lui, s'exécute avec l'interpréteur de `.venv` et ne trouve pas le paquet : `ModuleNotFoundError` malgré une installation apparemment réussie.

---

## 🪤 Piège 2 — Confondre pyenv et venv

[[Outillage Python 02 — pyenv]] choisit *quelle version* de Python est utilisée ; [[Outillage Python 01 — Environnements virtuels (venv)]] isole *les paquets* installés pour un projet avec cette version. Installer une version avec `pyenv install` ne crée aucune isolation de paquets — sans `venv` (ou `uv`) par-dessus, tout `pip install` va dans le `site-packages` partagé de cette version.

> [!tip] Les deux se combinent, ne se remplacent pas
> `pyenv local 3.12.1` puis `python -m venv .venv` est la séquence correcte : la version d'abord, l'isolation des paquets ensuite.

---

## 🪤 Piège 3 — `.venv` commité par erreur

```bash
# .gitignore
.venv/
```

> [!warning] Chemins absolus et binaires propres à une machine
> Un `.venv` commité embarque des chemins absolus et des binaires compilés pour l'OS de la machine qui l'a créé — inutilisable tel quel ailleurs, et gonfle l'historique Git pour rien. Seul le fichier de dépendances (`requirements.txt`, `pyproject.toml` + lock) se commite.

---

## 🪤 Piège 4 — `requirements.txt` sans versions figées

```
requests        # ❌ installe la dernière version à chaque fois, non reproductible
requests==2.31.0  # ✅ version exacte
```

`pip freeze > requirements.txt` fige les versions ; éditer le fichier à la main en retirant les numéros de version réintroduit le problème que le fichier est censé résoudre — deux installations à des dates différentes peuvent alors obtenir des versions différentes.

---

## 🪤 Piège 5 — `pipx` pour une dépendance de projet

`pipx install requests` isole `requests` dans son propre venv, invisible — `import requests` dans le code d'un projet ne le trouvera pas. `pipx` cible des outils exécutables en CLI (`ruff`, `poetry`, `httpie`), pas des bibliothèques à importer : celles-ci vont dans le `venv` du projet lui-même.

---

## 🪤 Piège 6 — Oublier de committer le lock file

`poetry.lock` ou `uv.lock` garantissent la reproductibilité exacte des installations — les omettre du dépôt (ou les ignorer dans `.gitignore` par réflexe, comme `.venv`) fait perdre cette garantie : chaque installation peut résoudre des versions transitives légèrement différentes.

---

## 🪤 Piège 7 — Republier une version déjà sur PyPI

PyPI refuse tout ré-upload sous un numéro de version déjà existant, même pour corriger une erreur triviale dans le paquet. Voir [[Outillage Python 08 — Packaging & PyPI]] — la seule issue est d'incrémenter la version avant de republier.

---

## 🪤 Piège 8 — `curl | bash` sans vérifier le hash

```bash
curl -fsSL https://exemple.com/install.sh | bash   # ❌ exécute à l'aveugle, sans vérification
```

Télécharger, vérifier le SHA-256, puis exécuter — voir [[Outillage Python 09 — Conda & environnements reproductibles]].

---

## 🪤 Piège 9 — Créer un environnement sans épingler les versions

```bash
conda create -n data numpy pandas   # ⚠️ versions "dernière disponible au moment de l'exécution"
```

`numpy=2.5.4 pandas=3.0.6` pour une reproductibilité réelle — voir [[Outillage Python 09 — Conda & environnements reproductibles]].

---

## 🪤 Piège 10 — Oublier `source activate` dans un nouveau terminal

```bash
conda activate data   # ❌ CondaError: Run 'conda init' before 'conda activate'
```

`source "$HOME/miniforge3/bin/activate"` à refaire dans chaque nouveau terminal — voir [[Outillage Python 09 — Conda & environnements reproductibles]].

---

## 🪤 Piège 11 — Partager un `environment.yml` avec la ligne `prefix:`

```yaml
prefix: /home/alice/miniforge3/envs/data   # ⚠️ chemin local, sans intérêt pour un autre utilisateur
```

Retirer cette ligne avant de committer ou partager le fichier — voir [[Outillage Python 09 — Conda & environnements reproductibles]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `pip install` sans venv activé | Vérifier `(.venv)` dans le prompt avant d'installer |
| Confondre pyenv et venv | pyenv = version, venv = isolation des paquets — les deux ensemble |
| `.venv` commité | `.venv/` dans `.gitignore`, systématiquement |
| `requirements.txt` sans versions | Toujours figer via `pip freeze`, ne pas éditer les versions à la main |
| `pipx` pour une dépendance de projet | `pipx` = outils CLI, `venv`/Poetry/uv = dépendances importées |
| Lock file non commité | `poetry.lock`/`uv.lock` dans le dépôt, jamais dans `.gitignore` |
| Republier une version PyPI existante | Incrémenter la version avant chaque publication |
| `curl \| bash` sans vérification | Vérifier le SHA-256 avant d'exécuter |
| Environnement sans versions épinglées | `paquet=version` systématiquement |
| `conda activate` sans activation préalable | `source .../activate` dans chaque nouveau terminal |
| `environment.yml` partagé avec `prefix:` | Retirer la ligne avant de partager |
