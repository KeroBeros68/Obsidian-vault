#python #rich-textual #rich #progress #status

## `track()` — le raccourci le plus simple

```python
from rich.progress import track
import time

for i in track(range(100), description="Traitement..."):
    time.sleep(0.02)
```

`rich.progress.track` enveloppe un itérable comme [[tqdm 02 — tqdm sur les itérables|tqdm]] : une seule ligne ajoute une barre de progression à une boucle `for` existante. Le vault couvre déjà `tqdm` en détail (voir [[tqdm — Index des fiches]]) — Rich n'est pas présenté ici comme un remplacement à `tqdm` pour ce cas simple, mais pour ce qui suit : plusieurs barres combinées à d'autres sorties Rich (tables, panels) dans une interface cohérente.

## `Progress` — plusieurs barres, colonnes personnalisées

```python
from rich.progress import Progress, BarColumn, TextColumn, TimeRemainingColumn

with Progress(
    TextColumn("[bold blue]{task.description}"),
    BarColumn(),
    TextColumn("{task.percentage:>3.0f}%"),
    TimeRemainingColumn(),
) as progress:
    tache1 = progress.add_task("Téléchargement", total=100)
    tache2 = progress.add_task("Traitement", total=50)

    while not progress.finished:
        progress.update(tache1, advance=0.5)
        progress.update(tache2, advance=0.3)
```

`Progress` gère plusieurs barres indépendantes simultanément (`add_task` pour chacune, `update(advance=...)` pour avancer chacune séparément) — utile pour un pipeline à plusieurs étapes dont certaines s'exécutent en parallèle, affichées comme des lignes distinctes plutôt qu'une seule barre globale.

## `Status` — indiquer une activité sans progression mesurable

```python
from rich.console import Console
import time

console = Console()
with console.status("[bold green]Connexion au serveur..."):
    time.sleep(2)
console.print("[green]✓[/green] Connecté")
```

Contrairement à une barre de progression, qui suppose une quantité totale connue à l'avance, `console.status()` affiche un simple spinner animé — adapté à une attente dont la durée n'est pas prévisible (connexion réseau, requête externe), là où une barre figée à 0% ou 100% donnerait une fausse impression de mesure.

> [!tip] Rich pour une interface combinée, tqdm pour une boucle isolée
> Une boucle de traitement simple, scriptée, sans autre sortie Rich autour → `tqdm` reste plus direct (voir [[tqdm — Pièges classiques]] pour ses propres pièges). Dès que la progression doit cohabiter avec des tables, panels ou plusieurs barres simultanées dans une même console, l'API `Progress` de Rich évite de mélanger deux bibliothèques d'affichage différentes dans le même script.

## Prérequis & suite

- [[Rich & Textual — Index des fiches]] ← retour à l'index du module
- [[Rich Textual 02 — Tables, panels & mise en page]] ← fiche précédente du module
- [[tqdm — Index des fiches]] ← lien : bibliothèque dédiée pour la progression simple d'un itérable
- [[Rich Textual 04 — Inspection, tracebacks & logging]] ← suite

Sources : [Rich, embellir la sortie terminal en Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/rich/)
