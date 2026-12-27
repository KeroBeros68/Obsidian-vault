#python #outillage #pipx #cli

## Installer un outil, pas une bibliothèque

```bash
pipx install ruff
ruff --version        # exécutable disponible partout, sans venv à activer
```

`pip install` dans l'environnement global pollue le `site-packages` système et finit par créer des conflits entre les dépendances des différents outils installés (`black` veut une version de `click`, `poetry` une autre). `pipx` installe chaque outil dans son **propre venv isolé**, invisible à l'usage, et n'expose globalement que son exécutable — l'isolation de `venv` sans l'étape d'activation manuelle, réservée aux outils qu'on *utilise* plutôt qu'aux bibliothèques qu'on *importe*.

## À qui ça s'adresse

| Besoin | Outil |
|---|---|
| Utiliser un outil en ligne de commande (`ruff`, `poetry`, `httpie`, `black`) | `pipx install` |
| Importer une bibliothèque dans le code d'un projet (`requests`, `numpy`) | [[Outillage Python 01 — Environnements virtuels (venv)]] du projet |
| Exécuter un outil une seule fois, sans l'installer durablement | `pipx run outil` |

```bash
pipx run cowsay "test ponctuel"   # télécharge, exécute, puis nettoie — rien d'installé après
```

> [!warning] `pipx` n'est pas un remplaçant de venv pour un projet
> Un outil installé via `pipx` est isolé *de lui-même*, pas disponible comme dépendance importable dans le code d'un autre projet. Installer `requests` avec `pipx` ne le rend pas utilisable par `import requests` ailleurs — `pipx` cible des programmes exécutables en CLI, pas des bibliothèques Python.

## Gérer les outils installés

```bash
pipx list                 # tous les outils installés et leur venv associé
pipx upgrade ruff         # met à jour un outil précis
pipx upgrade-all          # met à jour tous les outils installés via pipx
pipx uninstall ruff       # supprime l'outil et son venv dédié
```

## Prérequis & suite

- [[Outillage Python — Index des fiches]] ← retour à l'index du module
- [[Outillage Python 01 — Environnements virtuels (venv)]] ← prérequis : le principe d'isolation que pipx automatise
- [[Outillage Python 07 — Ruff]] ← exemple concret d'outil généralement installé via pipx

Sources : [pipx, installer des outils Python en CLI — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/pipx/)
