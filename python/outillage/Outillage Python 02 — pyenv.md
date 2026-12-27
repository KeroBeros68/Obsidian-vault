#python #outillage #pyenv #versions

## Un problème différent de celui de venv

```bash
pyenv install 3.12.1
pyenv versions
```

[[Outillage Python 01 — Environnements virtuels (venv)|venv]] isole les **paquets** d'un projet, mais suppose qu'un interpréteur Python est déjà installé sur la machine — et il n'y en a généralement qu'une seule version système. `pyenv` résout un problème complémentaire : installer et faire cohabiter plusieurs **versions de Python** elles-mêmes (3.10, 3.11, 3.12...), sans toucher à l'installation système ni nécessiter les droits administrateur.

## Choisir la version active

```bash
pyenv global 3.12.1      # version par défaut de la machine
pyenv local 3.11.6       # version pour ce dossier (et ses sous-dossiers) uniquement
pyenv shell 3.10.13      # version pour la session de terminal courante seulement
```

`pyenv local` écrit un fichier `.python-version` dans le dossier courant — `pyenv` le lit automatiquement à chaque commande pour savoir quelle version activer, ce qui permet à chaque projet du disque d'utiliser sa propre version sans configuration manuelle à chaque `cd`.

> [!tip] Priorité : shell > local > global
> Les trois commandes coexistent à des portées différentes. `pyenv version` (singulier) affiche la version effectivement active à l'endroit courant et explique quelle règle s'applique — utile pour diagnostiquer pourquoi la mauvaise version se lance.

## pyenv + venv : les deux se combinent

```bash
pyenv local 3.12.1                      # fixe la version de Python du projet
python -m venv .venv                     # crée un venv avec CETTE version
source .venv/bin/activate
```

`pyenv` choisit *quel* interpréteur `python` pointe vers quoi sur le système ; `venv`, lancé ensuite, capture cet interpréteur dans un environnement isolé pour le projet. Les deux outils ne sont pas concurrents : `pyenv` répond à « quelle version de Python ? », `venv` répond à « quels paquets, isolés d'où ? ».

> [!warning] pyenv ne gère aucun paquet
> Installer une version avec `pyenv install` ne touche à aucune dépendance de projet (`requests`, `numpy`...) — seulement à l'interpréteur lui-même. Sans `venv` (ou [[Outillage Python 05 — uv]]) par-dessus, les paquets installés avec `pip` vont dans le `site-packages` de cette version-là, partagé entre tous les projets qui l'utilisent.

## Prérequis & suite

- [[Outillage Python — Index des fiches]] ← retour à l'index du module
- [[Outillage Python 01 — Environnements virtuels (venv)]] ← fiche précédente du module
- [[Outillage Python 05 — uv]] ← suite : un outil qui réunit gestion de version et gestion de paquets

Sources : [pyenv, gérer plusieurs versions de Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/pyenv/)
