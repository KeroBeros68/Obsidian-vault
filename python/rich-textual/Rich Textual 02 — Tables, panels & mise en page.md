#python #rich-textual #rich #tables #panels

## `Table` — tableaux formatés automatiquement

```python
from rich.console import Console
from rich.table import Table

console = Console()
table = Table(title="Utilisateurs")

table.add_column("Nom", style="cyan")
table.add_column("Rôle", style="magenta")
table.add_column("Actif", justify="center")

table.add_row("Kevin", "admin", "✓")
table.add_row("Alice", "éditeur", "✗")

console.print(table)
```

`Table` calcule automatiquement la largeur de chaque colonne en fonction du contenu le plus large — pas d'alignement manuel à calculer, contrairement à un formatage par `f-string` et padding fait à la main.

## `Panel` — encadrer un contenu

```python
from rich.panel import Panel

console.print(Panel("Déploiement terminé avec succès.", title="Statut", border_style="green"))
console.print(Panel.fit("Texte court"))   # cadre ajusté à la taille du contenu, pas pleine largeur
```

Un `Panel` encadre n'importe quel contenu (texte, mais aussi une autre `Table` ou un autre composant Rich) dans une bordure avec titre optionnel — utile pour distinguer visuellement une section (résumé, avertissement, résultat final) du reste de la sortie.

## Composer plusieurs éléments — `Columns` et `Group`

```python
from rich.columns import Columns
from rich.console import Group

console.print(Columns([Panel("A"), Panel("B"), Panel("C")]))   # côte à côte

console.print(Group(Panel("Un"), Panel("Deux")))                 # empilés verticalement
```

`Columns` dispose plusieurs éléments côte à côte en répartissant l'espace disponible ; `Group` les empile verticalement comme un seul bloc imprimable — les deux se combinent avec `Table` et `Panel` pour construire une mise en page plus riche qu'une suite de `print()`.

> [!tip] Tout ce qui est « renderable » Rich se compose
> `Table`, `Panel`, `Columns`, `Group` partagent tous le même protocole interne (`__rich_console__`) — n'importe lequel peut en contenir un autre (un `Panel` autour d'une `Table`, des `Columns` de `Panel`), ce qui permet d'empiler ces briques plutôt que d'apprendre une API de mise en page séparée pour chaque combinaison.

> [!warning] Une `Table` très large déborde dans un terminal étroit
> Rich tronque ou retourne à la ligne selon la largeur détectée du terminal — une table avec beaucoup de colonnes reste lisible dans un terminal large mais devient difficile à lire une fois compressée dans un terminal réduit. Réduire le nombre de colonnes affichées ou utiliser `overflow="fold"` sur les colonnes concernées limite le problème.

## Prérequis & suite

- [[Rich & Textual — Index des fiches]] ← retour à l'index du module
- [[Rich Textual 01 — Console & sortie stylisée]] ← fiche précédente du module
- [[Rich Textual 03 — Progress bars & status]] ← suite

Sources : [Rich, embellir la sortie terminal en Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/rich/)
