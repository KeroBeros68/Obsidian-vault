#python #click #cli #groupes #sous-commandes

## `@click.group` — un CLI à plusieurs sous-commandes

```python
import click

@click.group()
def cli():
    """Outil de gestion de projet."""
    pass

@cli.command()
def build():
    click.echo("Construction...")

@cli.command()
@click.option("--force", is_flag=True)
def deploy(force):
    click.echo(f"Déploiement (force={force})")

if __name__ == "__main__":
    cli()
```

```bash
python script.py build              # → Construction...
python script.py deploy --force     # → Déploiement (force=True)
python script.py --help             # → liste build, deploy comme sous-commandes
python script.py build --help       # → aide spécifique à build
```

`@click.group()` transforme une fonction en point d'entrée qui ne fait rien par elle-même ; `@cli.command()` enregistre chaque sous-commande auprès de ce groupe — équivalent à ce que [[fire 01 — Bases & installation|Fire]] obtient en passant directement une classe ou un dict de fonctions à `fire.Fire()`, mais avec une déclaration explicite de chaque sous-commande plutôt qu'une inspection automatique.

## Groupes imbriqués — sous-commandes de sous-commandes

```python
@click.group()
def cli():
    pass

@cli.group()
def db():
    """Commandes liées à la base de données."""
    pass

@db.command()
def migrate():
    click.echo("Migration...")

@db.command()
def seed():
    click.echo("Peuplement...")
```

```bash
python script.py db migrate    # → Migration...
python script.py db seed       # → Peuplement...
```

Un groupe peut lui-même contenir d'autres groupes — la hiérarchie `outil db migrate` (trois niveaux) se construit en empilant des `@click.group()` les uns dans les autres, chacun pouvant avoir ses propres options partagées par ses sous-commandes.

## Partager un état entre sous-commandes

```python
@click.group()
@click.option("--verbose", is_flag=True)
@click.pass_context
def cli(ctx, verbose):
    ctx.ensure_object(dict)
    ctx.obj["verbose"] = verbose

@cli.command()
@click.pass_context
def build(ctx):
    if ctx.obj["verbose"]:
        click.echo("Mode verbeux activé")
    click.echo("Construction...")
```

```bash
python script.py --verbose build   # → Mode verbeux activé / Construction...
```

Une option déclarée sur le groupe (`--verbose`) doit être passée *avant* le nom de la sous-commande — elle s'applique à l'invocation entière, pas à une sous-commande précise. Voir [[click 04 — Context, état partagé & callbacks]] pour approfondir `ctx.obj` et `pass_context`.

> [!warning] Ordre des options par rapport à la sous-commande
> `python script.py build --verbose` échoue ou ignore `--verbose` si cette option est déclarée sur le groupe et non sur `build` lui-même — chaque option n'est reconnue qu'à l'endroit de la ligne de commande correspondant au niveau (groupe ou sous-commande) où elle a été déclarée.

## Prérequis & suite

- [[click — Index des fiches]] ← retour à l'index du module
- [[click 02 — Arguments, options & types]] ← fiche précédente du module
- [[fire 04 — Composants imbriqués & chaînage]] ← lien : équivalent Fire pour une hiérarchie de sous-commandes
- [[click 04 — Context, état partagé & callbacks]] ← suite

Sources : [Click, construire des interfaces en ligne de commande — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/click/)
