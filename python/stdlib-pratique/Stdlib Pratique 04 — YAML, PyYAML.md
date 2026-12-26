#python #stdlib-pratique #yaml #serialisation

## YAML n'est pas dans la bibliothèque standard

Contrairement à `json`, YAML n'a pas de module intégré à Python — la bibliothèque de référence est **PyYAML**, un paquet tiers à installer :

```bash
pip install pyyaml
```

```python
import yaml
```

YAML (déjà croisé côté `devops/` comme *format* de fichiers de configuration — Docker Compose, CI/CD) se distingue de JSON par une syntaxe plus lisible pour un humain : indentation au lieu d'accolades, pas de guillemets obligatoires sur les chaînes simples, commentaires possibles avec `#`.

## `safe_load` — toujours, sauf raison explicite du contraire

```python
config = yaml.safe_load("""
nom: Alice
age: 30
roles:
  - admin
  - user
""")
# {"nom": "Alice", "age": 30, "roles": ["admin", "user"]}
```

```python
with open("config.yaml", encoding="utf-8") as f:
    config = yaml.safe_load(f)
```

> [!warning] `yaml.load()` sans `Loader` explicite peut exécuter du code arbitraire
> PyYAML sait, par construction, reconstruire des objets Python arbitraires depuis des tags spéciaux (`!!python/object:...`) — un fichier YAML malveillant chargé avec `yaml.load(texte)` (sans préciser de loader restreint) peut déclencher l'exécution de code au moment du chargement, pas seulement produire des données inattendues. `yaml.safe_load` restreint le chargement aux types natifs (dict, list, str, int, float, bool, None) et ne doit jamais être remplacé par `yaml.load` sans un `Loader=yaml.SafeLoader` explicite, sur un fichier dont le contenu n'est pas totalement maîtrisé.

## Écrire du YAML — `yaml.dump`

```python
donnees = {"nom": "Alice", "roles": ["admin", "user"]}
print(yaml.dump(donnees, default_flow_style=False, allow_unicode=True))
# nom: Alice
# roles:
# - admin
# - user
```

`default_flow_style=False` force le style "bloc" (une entrée par ligne) plutôt que le style "flux" compact ressemblant à du JSON (`{nom: Alice, roles: [admin, user]}`) — le style bloc est celui attendu dans la quasi-totalité des fichiers de configuration lus par des humains.

## Une correspondance de types proche de JSON, avec des pièges propres

| YAML | Python (via `safe_load`) |
|---|---|
| `cle: valeur` | `dict` |
| `- a`<br>`- b` | `list` |
| `"texte"` ou `texte` (sans guillemets) | `str` |
| `42`, `3.14` | `int`, `float` |
| `true`/`false`, mais aussi `yes`/`no`, `on`/`off` | `bool` |
| `null`, `~`, ou rien après `:` | `None` |

> [!warning] Le "problème de la Norvège" — `no` interprété comme un booléen
> ```yaml
> pays: no   # ❌ interprété comme pays: False, pas la chaîne "no" (code pays de la Norvège)
> ```
> YAML 1.1 (la version implémentée par défaut par PyYAML) reconnaît `yes`/`no`/`on`/`off`/`y`/`n` comme des booléens, en plus de `true`/`false` — une valeur censée être du texte doit être explicitement entre guillemets (`pays: "no"`) pour éviter cette conversion surprise.

## Chaînes multi-lignes

```yaml
description: |
  Première ligne.
  Deuxième ligne, saut de ligne conservé.

description_repliee: >
  Première ligne.
  Deuxième ligne, fusionnée avec la précédente.
```

`|` conserve les sauts de ligne tels quels ; `>` les remplace par des espaces (texte "replié" sur une seule ligne logique) — utile pour un paragraphe de description écrit sur plusieurs lignes dans le fichier sans vouloir ces sauts dans la valeur finale.

## Prérequis & suite

- [[Stdlib Pratique — Index des fiches]] ← retour à l'index du module
- [[Stdlib Pratique 03 — JSON, sérialisation & désérialisation]] ← fiche précédente du module : le format natif de la bibliothèque standard, plus strict mais sans dépendance externe ni piège de typage implicite
- [[Stdlib Pratique 05 — Logging, niveaux, handlers & getLogger]] ← suite

Sources : [Manipuler du YAML en Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/yaml/)
