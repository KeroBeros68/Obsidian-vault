#python #click #cli #aide #prompt #completion

## Aide personnalisée au-delà de la docstring

```python
@click.command(help="Déploie l'application sur l'environnement cible.")
@click.option("--env", help="Environnement cible (dev, staging, prod).")
def deploy(env):
    click.echo(f"Déploiement sur {env}")
```

```bash
python script.py --help
# Usage: script.py [OPTIONS]
#
#   Déploie l'application sur l'environnement cible.
#
# Options:
#   --env TEXT  Environnement cible (dev, staging, prod).
#   --help      Show this message and exit.
```

Comme [[fire 02 — Arguments, flags & types|Fire]], Click génère l'aide `--help` automatiquement — mais la source est explicite (`help=` sur chaque option, docstring de la fonction) plutôt que déduite de la signature et des annotations.

## `confirmation_option` et `click.confirm` — demander une confirmation

```python
@click.command()
@click.confirmation_option(prompt="Supprimer définitivement les données ?")
def purge():
    click.echo("Données supprimées.")
```

```bash
python script.py purge
# Supprimer définitivement les données ? [y/N]: y
# → Données supprimées.
```

```python
if click.confirm("Continuer malgré l'avertissement ?"):
    executer()
```

`@click.confirmation_option` protège une commande entière derrière une confirmation obligatoire ; `click.confirm()` s'utilise ponctuellement, à l'intérieur de la logique d'une commande, pour une confirmation conditionnelle à un point précis du code.

## `click.prompt` — demander une valeur manquante de façon interactive

```python
@click.command()
@click.option("--name", prompt="Votre nom")
def hello(name):
    click.echo(f"Bonjour {name} !")
```

```bash
python script.py
# Votre nom: Kevin
# → Bonjour Kevin !

python script.py --name=Kevin   # saute le prompt, valeur déjà fournie
```

`prompt=` ne redemande la valeur que si elle n'a pas été fournie sur la ligne de commande — un script reste utilisable aussi bien en interactif qu'en mode entièrement scripté (CI, automatisation) selon que l'option est passée ou non.

## Complétion shell

```bash
_SCRIPT_COMPLETE=bash_source script.py > script-complete.sh
source script-complete.sh
```

```bash
python script.py dep<TAB>   # → complète en "deploy" si c'est la seule sous-commande qui commence ainsi
```

Click peut générer un script de complétion (Bash, Zsh, Fish) à partir de la structure du CLI lui-même — sous-commandes et noms d'options proposés automatiquement, sans liste à maintenir séparément.

> [!warning] La complétion doit être régénérée si le CLI change
> Le script de complétion généré est une capture figée de la structure du CLI au moment de la génération — ajouter une sous-commande ou une option sans régénérer et re-sourcer le script laisse la complétion incomplète, silencieusement.

## Prérequis & suite

- [[click — Index des fiches]] ← retour à l'index du module
- [[click 04 — Context, état partagé & callbacks]] ← fiche précédente du module
- [[fire 05 — Fire flags, mode interactif & completion]] ← lien : équivalent Fire pour le mode interactif et la complétion
- [[Python — Home]] ← retour module Python

Sources : [Click, construire des interfaces en ligne de commande — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/click/)
