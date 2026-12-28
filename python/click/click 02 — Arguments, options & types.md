#python #click #cli #arguments #types

## Types intégrés

```python
import click

@click.command()
@click.option("--count", type=int, default=1)
@click.option("--ratio", type=float, default=1.0)
@click.option("--path", type=click.Path(exists=True))
@click.option("--level", type=click.Choice(["debug", "info", "warning"]))
def run(count, ratio, path, level):
    click.echo(f"{count} {ratio} {path} {level}")
```

Contrairement à [[fire 02 — Arguments, flags & types|Fire]], qui déduit le type depuis l'annotation Python de la fonction, Click déclare le type explicitement sur chaque `option`/`argument` via `type=` — `click.Path(exists=True)` valide par exemple qu'un chemin existe réellement sur le disque *avant* d'appeler la fonction, en rejetant l'exécution avec un message d'erreur clair sinon.

| `type=` | Effet |
|---|---|
| `int`, `float`, `str` | Conversion simple, erreur claire si impossible |
| `click.Choice([...])` | Valeur restreinte à une liste fermée |
| `click.Path(exists=True)` | Valide l'existence du chemin sur le disque |
| `click.File("r")` | Ouvre directement le fichier, le passe déjà ouvert à la fonction |

## `multiple` et `nargs` — plusieurs valeurs

```python
@click.option("--tag", multiple=True)          # --tag a --tag b --tag c → ("a", "b", "c")
@click.argument("coords", nargs=2, type=float)  # 2 valeurs positionnelles fixes → (x, y)
```

```bash
python script.py --tag=urgent --tag=bug        # tag = ("urgent", "bug")
python script.py 3.0 4.5                       # coords = (3.0, 4.5)
```

## Flags booléens

```python
@click.option("--verbose/--quiet", default=False)   # deux formes explicites
@click.option("--debug", is_flag=True)               # présence = True, absence = False
```

```bash
python script.py --verbose   # verbose=True
python script.py --quiet     # verbose=False
python script.py --debug     # debug=True (flag simple, pas de forme négative déclarée)
```

> [!warning] Flag simple vs flag à deux formes
> `is_flag=True` ne crée qu'une seule forme (`--debug`), sans opposé déclaré. `--verbose/--quiet` crée une paire explicite où les deux formes sont documentées dans l'aide — à préférer dès qu'un flag a un sens naturellement binaire (verbeux/silencieux), plutôt qu'un simple drapeau à activer.

## Valeurs requises, variables d'environnement, valeurs par défaut

```python
@click.option("--api-key", required=True, envvar="API_KEY")
@click.option("--timeout", default=30, show_default=True)
```

```bash
export API_KEY=secret
python script.py                    # lit API_KEY depuis l'environnement
python script.py --help             # affiche "--timeout INTEGER [default: 30]"
```

> [!tip] `envvar=` évite de reposer la même variable sensible à chaque appel
> Une clé d'API ou un token passé en clair sur la ligne de commande apparaît dans l'historique du shell (`history`) et dans la liste des processus (`ps`). `envvar=` permet de la fournir une fois via l'environnement, sans qu'elle transite par les arguments visibles.

## Prérequis & suite

- [[click — Index des fiches]] ← retour à l'index du module
- [[click 01 — Bases & installation]] ← fiche précédente du module
- [[fire 02 — Arguments, flags & types]] ← lien : même besoin, coercition explicite plutôt que déduite du type annoté
- [[click 03 — Groupes de commandes & sous-commandes]] ← suite

Sources : [Click, construire des interfaces en ligne de commande — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/click/)
