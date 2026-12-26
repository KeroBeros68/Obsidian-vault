#python #stdlib-pratique #json #serialisation

## Chaîne vs fichier : deux paires de fonctions

```python
import json

# str <-> objets Python
texte = json.dumps({"nom": "Alice", "age": 30})   # objet → str JSON
donnees = json.loads(texte)                        # str JSON → objet

# fichier <-> objets Python
with open("data.json", "w", encoding="utf-8") as f:
    json.dump({"nom": "Alice"}, f)                  # objet → écrit directement dans le fichier

with open("data.json", encoding="utf-8") as f:
    donnees = json.load(f)                          # lit directement depuis le fichier
```

`dumps`/`loads` (avec un "s", comme *string*) travaillent sur une chaîne déjà en mémoire ; `dump`/`load` travaillent directement sur un objet fichier déjà ouvert — pas besoin de lire le fichier en texte puis appeler `loads` séparément.

## Correspondance des types

| Python | JSON |
|---|---|
| `dict` | objet `{}` |
| `list`, `tuple` | tableau `[]` |
| `str` | chaîne |
| `int`, `float` | nombre |
| `True` / `False` | `true` / `false` |
| `None` | `null` |

> [!warning] Un tuple devient un tableau JSON, et le redevient en liste, jamais en tuple
> ```python
> json.loads(json.dumps((1, 2, 3)))   # [1, 2, 3] — une liste, pas un tuple
> ```
> JSON n'a pas de type "tuple" — l'information "c'était un tuple" est perdue à la sérialisation, de façon irréversible.

## Lisibilité : `indent` et `sort_keys`

```python
json.dumps({"b": 2, "a": 1}, indent=2, sort_keys=True)
# {
#   "a": 1,
#   "b": 2
# }
```

Sans `indent`, `dumps` produit une seule ligne compacte — pratique pour la transmission, illisible pour une inspection humaine ou un diff git sur un fichier de config.

## `ensure_ascii` — accents et caractères non-ASCII

```python
json.dumps({"ville": "Lyon, Côte-d'Or"})                      # "Lyon, C\u00f4te-d'Or" — échappé par défaut
json.dumps({"ville": "Lyon, Côte-d'Or"}, ensure_ascii=False)   # "Lyon, Côte-d'Or" — lisible tel quel
```

Le comportement par défaut échappe tout caractère non-ASCII en séquence `\uXXXX` — valide JSON, mais illisible à l'œil. `ensure_ascii=False` garde les caractères tels quels, à condition que la lecture en aval gère correctement l'UTF-8.

## Ce que JSON ne sait pas sérialiser nativement

```python
import datetime
json.dumps({"date": datetime.date.today()})   # ❌ TypeError: Object of type date is not JSON serializable
```

`json` ne sait convertir que les types du tableau ci-dessus — un objet quelconque (date, objet métier personnalisé, `set`) nécessite une conversion explicite.

```python
def convertir(obj):
    if isinstance(obj, datetime.date):
        return obj.isoformat()
    raise TypeError(f"Type non sérialisable : {type(obj)}")

json.dumps({"date": datetime.date.today()}, default=convertir)   # ✅ "2026-12-26"
```

`default` n'est appelé que pour les objets que `json` ne sait pas encoder nativement — il reçoit l'objet problématique et doit retourner une valeur sérialisable (ou lever `TypeError` si le type n'est vraiment pas pris en charge).

## Reconstruire un objet précis au décodage — `object_hook`

```python
def vers_point(d):
    if "x" in d and "y" in d:
        return (d["x"], d["y"])   # reconstruit un tuple plutôt qu'un simple dict
    return d

json.loads('{"x": 1, "y": 2}', object_hook=vers_point)   # (1, 2)
```

`object_hook` s'exécute sur chaque objet JSON décodé, du plus imbriqué vers l'extérieur — un point de passage pour reconstruire des types plus riches qu'un simple `dict` imbriqué, au prix d'écrire la logique de reconnaissance soi-même.

## Gérer un JSON invalide

```python
try:
    donnees = json.loads(texte_douteux)
except json.JSONDecodeError as e:
    print(f"JSON invalide à la position {e.pos} : {e.msg}")
```

`JSONDecodeError` hérite de `ValueError` — un `except ValueError` la capture aussi, mais capturer le type précis donne accès à `e.pos` (position du caractère fautif) et `e.lineno`/`e.colno`, utiles pour localiser l'erreur dans un fichier source.

## Prérequis & suite

- [[Stdlib Pratique — Index des fiches]] ← retour à l'index du module
- [[Stdlib Pratique 02 — Pathlib, chemins orientés objet]] ← fiche précédente du module
- [[Stdlib Pratique 04 — YAML, PyYAML]] ← suite : un format de sérialisation alternatif, plus lisible pour des fichiers de configuration mais sans équivalent natif en Python

Sources : [Manipuler du JSON en Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/json/)
