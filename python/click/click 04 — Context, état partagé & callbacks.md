#python #click #cli #context #callbacks

## `click.Context` — l'objet qui traverse toute l'invocation

```python
import click

@click.command()
@click.pass_context
def cmd(ctx):
    click.echo(ctx.info_name)        # nom du programme tel qu'invoqué
    click.echo(str(ctx.params))      # dict de tous les paramètres résolus
```

Chaque invocation de commande Click construit un objet `Context`, accessible via `@click.pass_context` — il porte les paramètres déjà résolus, le nom du programme, et surtout `ctx.obj`, un espace libre pour transmettre un état arbitraire entre un groupe et ses sous-commandes (voir [[click 03 — Groupes de commandes & sous-commandes]]).

## `ctx.obj` — partager une ressource construite une seule fois

```python
import click

@click.group()
@click.option("--db-url", default="sqlite:///app.db")
@click.pass_context
def cli(ctx, db_url):
    ctx.ensure_object(dict)
    ctx.obj["connexion"] = creer_connexion(db_url)   # construite une seule fois

@cli.command()
@click.pass_context
def migrate(ctx):
    connexion = ctx.obj["connexion"]
    connexion.executer_migrations()
```

`ctx.ensure_object(dict)` garantit que `ctx.obj` existe avant d'y écrire — sans cet appel, `ctx.obj` vaut `None` par défaut et toute écriture dedans lève une erreur. Une ressource coûteuse à construire (connexion base de données, client HTTP) se construit une seule fois au niveau du groupe, puis se retrouve identique dans chaque sous-commande via `ctx.obj`.

## `callback=` — valider ou transformer une valeur avant qu'elle n'atteigne la fonction

```python
def valider_port(ctx, param, value):
    if not (1 <= value <= 65535):
        raise click.BadParameter("le port doit être entre 1 et 65535")
    return value

@click.command()
@click.option("--port", type=int, callback=valider_port)
def serve(port):
    click.echo(f"Écoute sur le port {port}")
```

```bash
python script.py --port=99999
# → Error: Invalid value for '--port': le port doit être entre 1 et 65535
```

Un `callback` s'exécute après la conversion de type (`int`) mais avant l'appel de la fonction de commande — il peut valider (lever `click.BadParameter`), transformer (retourner une valeur différente), ou calculer une valeur dérivée. Centraliser la validation dans un callback réutilisable évite de la dupliquer dans chaque fonction de commande qui utilise la même option.

> [!tip] `raise click.BadParameter` plutôt qu'une exception générique
> Lever `click.BadParameter` produit un message d'erreur formaté comme les erreurs natives de Click (avec le nom de l'option concernée) et un code de sortie non nul cohérent — une exception Python générique produirait une trace complète, bien moins lisible pour l'utilisateur du CLI.

## Prérequis & suite

- [[click — Index des fiches]] ← retour à l'index du module
- [[click 03 — Groupes de commandes & sous-commandes]] ← fiche précédente du module
- [[Bases Python 07 — Gestion d'erreurs]] ← prérequis : lever et structurer des exceptions
- [[click 05 — Aide, prompts & complétion]] ← suite

Sources : [Click, construire des interfaces en ligne de commande — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/click/)
