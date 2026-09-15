#python #typing #typeddict #namedtuple #dataclass

## TypedDict — dict avec types de clés fixes


```python
from typing import TypedDict

class UserDict(TypedDict):
    name:  str
    age:   int
    email: str

user: UserDict = {"name": "Alice", "age": 30, "email": "alice@x.com"}
user["name"]   # ✅ mypy sait que c'est un str
user["phone"]  # ❌ mypy : TypedDict has no key "phone"

# Clés optionnelles
from typing import NotRequired   # Python 3.11+

class Config(TypedDict):
    host:  str
    port:  int
    debug: NotRequired[bool]   # clé optionnelle

cfg: Config = {"host": "localhost", "port": 5432}   # ✅ debug absent
```

## TypedDict — syntaxe alternative (pour clés invalides en Python)


```python
# Si la clé n'est pas un identifiant Python valide
WeirdDict = TypedDict("WeirdDict", {"content-type": str, "x-auth": str})
```

## TypedDict vs dict simple

||`dict[str, Any]`|`TypedDict`|
|---|---|---|
|Clés vérifiées|❌|✅|
|Types des valeurs|❌|✅|
|Clés obligatoires|❌|✅|
|Héritage|❌|✅|
|Runtime overhead|aucun|aucun|

## NamedTuple — tuple avec champs nommés et typés


```python
from typing import NamedTuple

class Point(NamedTuple):
    x: float
    y: float
    label: str = ""   # valeur par défaut

p = Point(1.0, 2.0)
print(p.x)      # 1.0
print(p[0])     # 1.0 — accès par index toujours possible
p.x = 3.0       # ❌ NamedTuple est immuable

# Déstructuration
x, y, label = p
```

## collections.namedtuple — la fabrique classique, sans types

Avant `typing.NamedTuple`, la bibliothèque standard propose déjà `collections.namedtuple` : une fonction qui fabrique une classe de tuple nommé à la volée, sans annotations de type.

```python
from collections import namedtuple

Point = namedtuple("Point", ["x", "y"])
p = Point(10, 20)
p.x       # 10 — accès par nom
p[0]      # 10 — accès par index toujours possible aussi
```

> [!tip] `typing.NamedTuple` est construit sur le même socle
> Les deux formes produisent des objets compatibles, avec les mêmes méthodes `_asdict()`, `_replace()`, `_fields` et `_make()` — la classe typée n'ajoute que les annotations et la vérification par un type checker. Préférer `typing.NamedTuple` pour du code neuf (types visibles, valeurs par défaut lisibles) ; `collections.namedtuple` reste utile pour générer une structure à la volée sans se soucier du typage.

### Les méthodes `_asdict()` et `_replace()`

```python
p._asdict()          # {'x': 10, 'y': 20} — conversion en dict, pratique pour sérialiser en JSON
p._replace(x=99)     # Point(x=99, y=20) — nouvelle instance, l'original p n'est pas modifié
p._fields             # ('x', 'y') — noms des champs
Point._make([1, 2])   # Point(x=1, y=2) — construit depuis un itérable
```

> [!info] `_replace()` ne modifie rien en place
> Comme tout namedtuple est immuable, `_replace()` construit et renvoie une **nouvelle** instance avec le ou les champs indiqués remplacés — l'objet d'origine reste intact, exactement comme `str.replace()` sur une chaîne.

## NamedTuple vs dataclass vs TypedDict

||`NamedTuple`|`dataclass`|`TypedDict`|
|---|---|---|---|
|Immuable|✅ (par défaut)|❌ (sauf frozen)|❌|
|Accès par index|✅|❌|❌|
|C'est un dict|❌|❌|✅|
|Héritage|limité|✅|✅|
|Méthodes custom|✅|✅|❌|

> [!tip] Quand utiliser quoi ? `TypedDict` → data brute JSON/API, compatible avec les dicts existants `NamedTuple` → données légères immuables, remplacement de tuple `dataclass` → objets avec comportement et mutabilité
