#python #bases #match-case #pattern-matching

## Au-delà d'une chaîne de `if`/`elif`

Depuis Python 3.10, `match`/`case` offre une alternative à une longue chaîne `if`/`elif` quand la décision porte sur la **forme** d'une valeur (son type, sa structure, son contenu), pas seulement sur une égalité simple :

```python
def decrire(valeur):
    match valeur:
        case 0:
            return "zéro"
        case 1 | 2 | 3:
            return "petit"
        case int():
            return "entier"
        case _:
            return "autre chose"
```

`|` combine plusieurs motifs littéraux dans un seul `case` ; `_` est le motif joker, qui capture tout ce qui n'a matché aucun `case` précédent — l'équivalent d'un `else` final, mais placé à l'intérieur du `match`.

## Filtrer par type : `case Classe()`

```python
def traiter(valeur):
    match valeur:
        case int():
            return f"entier : {valeur}"
        case str():
            return f"chaîne : {valeur}"
        case list():
            return f"liste de {len(valeur)} éléments"
        case _:
            return "type non géré"
```

`case int()` teste `isinstance(valeur, int)` — les parenthèses vides ne construisent rien, elles indiquent un filtre de type.

## Déstructurer directement dans le motif

Là où `if`/`elif` nécessiterait un accès manuel (`valeur[0]`, `valeur["x"]`), `match` peut extraire des éléments directement dans la condition :

```python
def gerer_commande(commande):
    match commande:
        case ("deplacer", x, y):
            return f"déplacement vers ({x}, {y})"
        case ("tourner", angle):
            return f"rotation de {angle}°"
        case ("arreter",):
            return "arrêt"
        case _:
            return "commande inconnue"

gerer_commande(("deplacer", 10, 20))   # "déplacement vers (10, 20)"
```

Le motif `("deplacer", x, y)` ne vérifie pas seulement que c'est un tuple de 3 éléments commençant par `"deplacer"` — il lie directement `x` et `y` aux deuxième et troisième éléments, utilisables dans le corps du `case`.

## Motifs sur des dictionnaires — extraire des clés précises

```python
def gerer_evenement(event):
    match event:
        case {"type": "clic", "x": x, "y": y}:
            return f"clic en ({x}, {y})"
        case {"type": "touche", "code": code}:
            return f"touche {code}"
        case _:
            return "événement inconnu"
```

Un motif `dict` ne vérifie pas que *seules* ces clés existent — des clés supplémentaires non mentionnées dans le motif n'empêchent pas le filtrage de réussir, contrairement à un motif sur un tuple ou une liste qui vérifie la longueur exacte.

## Capturer avec une classe personnalisée

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

def localiser(p):
    match p:
        case Point(x=0, y=0):
            return "origine"
        case Point(x=0, y=y):
            return f"sur l'axe Y à {y}"
        case Point(x=x, y=0):
            return f"sur l'axe X à {x}"
        case Point():
            return "ailleurs"
```

Fonctionne nativement avec une `dataclass` (voir [[OOP Python 09 — Dataclasses en détail]]) grâce à `__match_args__`, généré automatiquement à partir des champs déclarés.

## Garde conditionnelle : `case ... if ...`

```python
def classer(n):
    match n:
        case int() if n < 0:
            return "entier négatif"
        case int() if n == 0:
            return "zéro"
        case int():
            return "entier positif"
```

Le `if` après un motif n'est évalué que si le motif lui-même a déjà matché — une condition supplémentaire, pas une alternative au motif.

> [!warning] L'ordre des `case` compte, comme pour `if`/`elif`
> Le premier `case` qui matche l'emporte — un motif plus général placé avant un motif plus précis rend ce dernier inatteignable, exactement comme un `elif` trop large placé trop tôt.

> [!tip] Quand préférer `match` à `if`/`elif`
> `match` apporte un vrai gain quand la logique porte sur la *structure* d'une valeur (type, forme d'un tuple/dict, champs d'une classe) — pas pour une simple suite de comparaisons d'égalité, où `if`/`elif` ou un dictionnaire de dispatch restent plus directs.

## Prérequis & suite

- [[Bases Python — Index des fiches]] ← retour à l'index du module
- [[Bases Python 11 — Gestionnaires de contexte (context managers)]] ← fiche précédente du module
- [[OOP Python 09 — Dataclasses en détail]] ← lien : `__match_args__` et la capture par classe
- [[Bases Python 03 — Dictionnaires & ensembles]] ← lien : structures de données couramment déstructurées par un motif

Sources : [Le pattern matching avec match-case — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/match-case/)
