#python #rich-textual #rich #console #markup

## Installation et premier affichage

```bash
pip install rich
```

```python
from rich import print
print("[bold red]Erreur[/bold red] : fichier introuvable")
print("[green]✓[/green] Tests passés : [bold]42[/bold]/42")
```

`rich.print` remplace `print()` et interprète un langage de balisage entre crochets (`[style]texte[/style]`) pour colorer et styler la sortie — pas besoin de manipuler des codes ANSI bruts (`\033[1;31m...`) à la main.

## `Console` — le point d'entrée principal

```python
from rich.console import Console

console = Console()
console.print("Texte normal")
console.print("Texte [italic cyan]stylisé[/italic cyan]")
console.rule("Section")                       # ligne de séparation avec titre centré
console.print({"clé": "valeur", "n": 42})       # structures Python affichées lisiblement
```

`rich.print` est un raccourci pratique ; `Console()` est l'objet complet, à préférer dès qu'un script a besoin de plusieurs sorties cohérentes (même largeur, même détection de terminal, redirection vers un fichier) plutôt que d'appels isolés.

| Style | Effet |
|---|---|
| `bold`, `italic`, `underline` | Emphase typographique |
| `red`, `green`, `blue`, ... | Couleur de premier plan |
| `on red`, `on blue`, ... | Couleur de fond |
| `dim` | Texte atténué |

> [!tip] Rich détecte automatiquement les terminaux non compatibles
> Dans un terminal qui ne supporte pas les couleurs (CI, redirection vers un fichier), `Console` désactive automatiquement les codes de style plutôt que d'écrire des séquences ANSI illisibles dans la sortie — aucune détection manuelle à écrire.

## Mise en forme de structures Python

```python
from rich.pretty import pprint

pprint({"utilisateur": "kevin", "roles": ["admin", "editeur"], "actif": True})
```

`rich.pretty.pprint` affiche dictionnaires, listes et objets imbriqués avec une indentation et une coloration par type de valeur — un remplacement direct du `pprint` de la bibliothèque standard, avec coloration en plus.

> [!warning] Les balises `[...]` ne sont interprétées que par Rich
> `console.print("[bold]texte[/bold]")` affiche le style voulu, mais faire la même chose avec un `print()` natif affiche les crochets littéralement — les balises Rich ne sont du balisage que pour les fonctions Rich (`print` de Rich, `Console.print`), pas une syntaxe Python générale.

## Prérequis & suite

- [[Rich & Textual — Index des fiches]] ← retour à l'index du module
- [[Rich Textual 02 — Tables, panels & mise en page]] ← suite

Sources : [Rich, embellir la sortie terminal en Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/rich/)
