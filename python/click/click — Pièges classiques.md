#python #click #pièges #erreurs #debugging

## 🪤 Piège 1 — `--no-verbose` au lieu de `--noverbose`

```python
@click.option("--verbose/--no-verbose", default=False)   # forme à deux noms explicite
```

> [!warning] Click n'invente pas automatiquement la forme négative
> Contrairement à [[fire — Pièges classiques|Fire]] qui génère `--noflag` automatiquement pour tout booléen, Click n'a pas d'opposé implicite pour `is_flag=True` — sans déclarer explicitement la paire `--verbose/--no-verbose`, seule la forme positive existe.

---

## 🪤 Piège 2 — Oublier `ctx.ensure_object(dict)`

```python
@click.group()
@click.pass_context
def cli(ctx):
    ctx.obj["config"] = {}   # ❌ TypeError : ctx.obj est None par défaut
```

> [!tip] `ensure_object` avant toute écriture
> `ctx.obj` vaut `None` tant qu'aucun appel à `ctx.ensure_object(type)` ne l'a initialisé — l'appeler en tout début de la fonction du groupe racine, avant toute tentative d'y écrire une clé.

---

## 🪤 Piège 3 — Option du groupe placée après la sous-commande

```bash
python script.py build --verbose   # ❌ si --verbose est déclaré sur le groupe, pas sur build
python script.py --verbose build   # ✅ option de groupe avant la sous-commande
```

> [!warning] Chaque option se lit à son niveau dans la ligne de commande
> Une option déclarée sur `@click.group()` n'est reconnue que si elle précède le nom de la sous-commande ; une option déclarée sur `@cli.command()` ne l'est que si elle suit ce nom.

---

## 🪤 Piège 4 — Lever une exception Python générique plutôt que `click.BadParameter`

```python
def valider(ctx, param, value):
    if value < 0:
        raise ValueError("négatif")   # ❌ trace Python complète, peu lisible pour l'utilisateur
        raise click.BadParameter("doit être positif")  # ✅ message CLI propre
```

> [!tip] `click.BadParameter` dans un callback
> Produit un message formaté avec le nom de l'option concernée et un code de sortie non nul cohérent — une exception générique produit une trace Python brute, inadaptée à l'utilisateur final d'un CLI.

---

## 🪤 Piège 5 — Confondre `@click.argument` et `@click.option` par habitude

Un `argument` positionnel sans valeur par défaut devient obligatoire silencieusement ; déclarer en `argument` une donnée qui devrait être optionnelle (un filtre, un mode) force l'utilisateur à toujours la fournir dans un ordre précis, alors qu'une `option` nommée resterait optionnelle et lisible dans n'importe quel ordre.

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `--no-verbose` attendu automatiquement | Déclarer `--verbose/--no-verbose` explicitement |
| `ctx.obj` est `None` | `ctx.ensure_object(dict)` avant toute écriture |
| Option de groupe après la sous-commande | La placer avant le nom de la sous-commande |
| Exception générique dans un callback | `raise click.BadParameter(...)` |
| Argument positionnel pour une donnée optionnelle | Préférer `@click.option` dès que l'ordre ou l'omission doit rester libre |
