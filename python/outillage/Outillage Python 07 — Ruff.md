#python #outillage #ruff #linting

## Un seul outil pour ce que plusieurs faisaient avant

```bash
ruff check .        # lint : signale les problèmes
ruff format .       # format : réécrit le style, sans changer le comportement
ruff check . --fix  # corrige automatiquement ce qui est corrigeable sans ambiguïté
```

`Ruff` (Astral, Rust) remplace en un seul binaire ce qui nécessitait auparavant plusieurs outils combinés — `flake8` pour le lint, `isort` pour trier les imports, `black` pour le formatage, et de nombreux plugins `flake8-*` pour des règles spécifiques — avec une exécution généralement plusieurs dizaines de fois plus rapide, grâce à son implémentation native plutôt qu'en Python pur.

## Choisir ses règles

```toml
# pyproject.toml
[tool.ruff]
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "I", "UP"]   # pycodestyle, pyflakes, isort, pyupgrade
ignore = ["E501"]                 # désactive une règle précise
```

Les règles de Ruff reprennent les codes historiques de `flake8` et de ses plugins (`E`/`W` pour le style PEP 8, `F` pour les erreurs logiques type pyflakes, `I` pour le tri des imports, et bien d'autres familles) — un projet qui migre depuis `flake8` retrouve des codes familiers plutôt qu'une nomenclature entièrement nouvelle à apprendre.

> [!tip] `--fix` ne corrige que ce qui est sans ambiguïté
> Un import inutilisé ou un ordre d'imports incorrect se corrige automatiquement sans risque. Une variable potentiellement non définie ou une complexité excessive, eux, restent signalés sans correction automatique — corriger la logique reste une décision humaine.

## Linter et formatter restent deux commandes séparées

```bash
ruff check . --fix && ruff format .
```

Même si un seul binaire fait les deux, `ruff check` (lint) et `ruff format` (formatage, voir [[Outillage Python 06 — Linting]] pour la distinction des deux rôles) restent des commandes distinctes — lancer l'une ne déclenche pas l'autre automatiquement, les deux s'intègrent typiquement ensemble dans un hook de pré-commit ou une étape de CI.

> [!warning] `ruff format` n'est pas pixel pour pixel identique à `black`
> Ruff vise la compatibilité avec le style de `black` mais ne garantit pas un résultat strictement identique dans tous les cas limites. Migrer un projet déjà formaté par `black` vers `ruff format` peut produire un diff ponctuel sur quelques lignes à la première exécution — normal, pas une régression.

## Prérequis & suite

- [[Outillage Python — Index des fiches]] ← retour à l'index du module
- [[Outillage Python 06 — Linting]] ← prérequis : la distinction linter/formatter et le rôle de l'analyse statique
- [[Outillage Python 03 — pipx]] ← lien : manière usuelle d'installer Ruff comme outil CLI global
- [[Outillage Python 05 — uv]] ← lien : même éditeur (Astral), même philosophie de rapidité native

Sources : [Ruff, le linter Python ultra-rapide — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/ruff/)
