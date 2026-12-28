#python #click #cli #bases #installation

## Installation

```bash
pip install click
```

## Concept — décorer des fonctions pour en faire des commandes

Contrairement à [[fire 01 — Bases & installation|Fire]], qui inspecte une signature existante pour générer un CLI automatiquement, Click construit le CLI explicitement : chaque commande, option et argument se déclare via un décorateur dédié (voir [[Déco — Index des fiches]] pour le mécanisme général des décorateurs). Plus verbeux à l'écriture, mais le comportement CLI (types, aide, validation) est entièrement explicite plutôt que déduit.

```python
import click

@click.command()
@click.option("--name", default="World", help="Nom à saluer.")
def hello(name):
    """Salue quelqu'un."""
    click.echo(f"Hello {name}!")

if __name__ == "__main__":
    hello()
```

```bash
python script.py                 # → Hello World!
python script.py --name=Kevin    # → Hello Kevin!
python script.py --help          # → affiche la docstring + les options déclarées
```

## `click.echo` plutôt que `print`

```python
click.echo("texte")       # équivalent de print(), mais gère proprement l'encodage
                           # et le comportement quand la sortie n'est pas un vrai terminal
```

`click.echo` existe pour un détail d'ingénierie concret : rediriger la sortie d'un script Click vers un fichier ou un pipe ne doit pas planter sur un problème d'encodage ou de couleur ANSI — `click.echo` gère ce cas, un `print` nu non.

## Arguments positionnels vs options nommées

```python
import click

@click.command()
@click.argument("nom")                       # positionnel, obligatoire par défaut
@click.option("--greeting", default="Hello")  # nommé, optionnel par défaut
def greet(nom, greeting):
    click.echo(f"{greeting}, {nom}!")
```

```bash
python script.py Kevin                     # → Hello, Kevin!
python script.py Kevin --greeting=Bonjour  # → Bonjour, Kevin!
```

> [!tip] `@click.argument` pour l'essentiel, `@click.option` pour le reste
> Un `argument` est positionnel et généralement obligatoire — à réserver à la donnée centrale de la commande (un fichier, un nom). Une `option` est nommée, généralement optionnelle avec une valeur par défaut — pour tout ce qui module le comportement sans être la donnée principale.

## Prérequis & suite

- [[click — Index des fiches]] ← retour à l'index du module
- [[Bases Python 05 — Fonctions]] ← prérequis : paramètres, valeurs par défaut
- [[fire 01 — Bases & installation]] ← lien : approche alternative au même problème (inspection vs déclaration explicite)
- [[click 02 — Arguments, options & types]] ← suite

Sources : [Click, construire des interfaces en ligne de commande — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/click/)
