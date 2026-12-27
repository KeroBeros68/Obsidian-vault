#python #outillage #linting #qualite

## Trouver des problèmes sans exécuter le code

```python
import os          # import jamais utilisé plus bas dans le fichier

def calculer(valeurs=[]):   # argument par défaut mutable — piège classique
    valeurs.append(1)
    return valeurs
```

Un *linter* analyse le code source statiquement — sans le lancer — pour repérer des problèmes qu'un simple test ne verrait pas forcément : imports inutilisés, variables jamais lues, arguments par défaut mutables (voir [[Bases Python 05 — Fonctions]]), style incohérent, complexité excessive d'une fonction. C'est une catégorie d'outil différente du test unitaire (qui vérifie un comportement attendu à l'exécution) et du *type checker* comme mypy (voir [[Typing 12 — Outils — mypy, pyright, reveal_type]], qui vérifie la cohérence des annotations).

## Linter vs formatter : deux rôles distincts

| Rôle | Fait quoi | Exemple |
|---|---|---|
| **Linter** | Signale les problèmes, parfois sans les corriger | imports inutilisés, variables non définies |
| **Formatter** | Réécrit le code selon un style fixe, sans changer son comportement | indentation, longueur de ligne, guillemets |

Un même outil peut assurer les deux rôles ([[Outillage Python 07 — Ruff]] le fait), mais ce sont des responsabilités différentes : le linter *décide* si le code a un problème, le formatter *réécrit* sans jugement sur la logique.

> [!tip] Le linting attrape des bugs, pas seulement du style
> Au-delà des règles esthétiques (longueur de ligne, espaces), un linter configuré sérieusement détecte des erreurs réelles avant l'exécution : variable utilisée avant assignation, comparaison toujours vraie/fausse, exception `except:` trop large qui masque des bugs. Le réduire à « formatage » sous-estime ce qu'il apporte.

## Intégration dans le flux de travail

```bash
ruff check .              # lance le lint manuellement
```

Un linter n'a de valeur durable que s'il est exécuté systématiquement — en pré-commit (voir `pre-commit` hooks) ou en CI, pour bloquer une pull request qui introduit une régression de style ou un motif à risque, plutôt que découvert au hasard d'une relecture.

> [!warning] Le linting ne remplace ni les tests ni la revue de code
> Un linter vérifie des motifs connus à l'avance (imports, style, quelques erreurs structurelles) — il ne sait rien de l'intention métier du code. Un code sans erreur de lint peut rester entièrement faux fonctionnellement ; le lint est un filtre rapide et systématique, pas une garantie de correction.

## Prérequis & suite

- [[Outillage Python — Index des fiches]] ← retour à l'index du module
- [[Outillage Python 07 — Ruff]] ← suite directe : l'outil de linting (et formatting) de référence actuel
- [[Typing 12 — Outils — mypy, pyright, reveal_type]] ← lien : catégorie d'outil voisine mais distincte (vérification de types, pas de style)

Sources : [Le linting en Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/linting/)
