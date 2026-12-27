#python #outillage #venv #environnements-virtuels

## Pourquoi isoler les dépendances d'un projet

```bash
python -m venv .venv
```

Sans isolation, tous les projets partagent les mêmes paquets installés globalement (`site-packages` du système) : deux projets qui ont besoin de versions différentes d'une même bibliothèque entrent en conflit, et une montée de version pour l'un casse silencieusement l'autre. Un environnement virtuel crée un dossier contenant son propre interpréteur Python (en réalité un lien vers l'interpréteur système) et son propre `site-packages`, vide au départ — les paquets installés dedans n'affectent que ce projet.

## Activer, installer, désactiver

```bash
python -m venv .venv              # crée l'environnement dans ./.venv

source .venv/bin/activate         # Linux / macOS
.venv\Scripts\activate            # Windows (PowerShell/cmd)

pip install requests              # installé dans .venv, pas globalement
python script.py                  # utilise l'interpréteur de .venv

deactivate                        # retour à l'environnement système
```

Une fois activé, le prompt du terminal affiche généralement `(.venv)` en préfixe — rappel visuel que `pip` et `python` pointent vers l'environnement du projet, pas vers l'installation système.

> [!warning] Oublier d'activer avant `pip install`
> Sans activation, `pip install` installe dans l'environnement global (ou lève une erreur de permissions selon le système) — pas dans `.venv`. Le script du projet, lui, continuera à chercher le paquet dans `.venv` et lèvera `ModuleNotFoundError` même si l'installation globale a réussi.

## Figer et reproduire les dépendances

```bash
pip freeze > requirements.txt     # liste exacte des paquets installés (avec versions)
pip install -r requirements.txt   # réinstalle la même liste ailleurs
```

`requirements.txt` est le format historique de reproductibilité : il fige les versions installées à un instant donné, pour qu'une autre machine (ou le même projet plus tard) reparte du même état. Il ne distingue pas dépendances directes et transitives — voir [[Outillage Python 04 — Poetry]] et [[Outillage Python 05 — uv]] pour des fichiers de verrouillage (`lock`) qui font cette distinction.

> [!tip] `.venv` ne se commite jamais
> Le dossier contient des binaires et chemins absolus propres à la machine qui l'a créé — il va dans `.gitignore`, systématiquement. Seul `requirements.txt` (ou l'équivalent `lock`) se commite : il décrit *quoi* installer, pas l'installation elle-même.

## Prérequis & suite

- [[Outillage Python — Index des fiches]] ← retour à l'index du module
- [[Bases Python 06 — Modules & imports]] ← prérequis : `import` et résolution des paquets installés
- [[Outillage Python 02 — pyenv]] ← suite : gérer la version de Python elle-même, en complément de venv

Sources : [Les environnements virtuels en Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/environnements-virtuels/)
