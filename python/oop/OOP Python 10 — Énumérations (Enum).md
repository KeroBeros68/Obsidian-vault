#python #oop #enum #avancé

## Une énumération : un ensemble fixe de valeurs nommées

Une énumération remplace des constantes magiques (`"publie"`, `200`, `0644`) dispersées dans le code par un type unique, lisible et vérifiable. Chaque attribut d'une classe héritant de `enum.Enum` devient un **membre** constant, avec un nom (`.name`) et une valeur (`.value`).

```python
from enum import Enum

class Statut(Enum):
    BROUILLON = "brouillon"
    PUBLIE = "publie"
    ARCHIVE = "archive"

print(Statut.PUBLIE)         # Statut.PUBLIE
print(Statut.PUBLIE.name)    # PUBLIE
print(Statut.PUBLIE.value)   # publie
print(repr(Statut.PUBLIE))   # <Statut.PUBLIE: 'publie'>
```

> [!info] Chaque membre est un singleton
> Un membre d'énumération est créé une seule fois, au chargement du module. Deux références au même membre pointent vers le même objet en mémoire — ce qui rend la comparaison rapide et sûre.

## Accéder aux membres et les comparer

Trois façons d'obtenir un membre : par attribut (`Statut.PUBLIE`), par valeur avec un appel (`Statut("publie")`), ou par nom avec des crochets (`Statut["PUBLIE"]`). La forme par valeur sert typiquement à reconstruire un membre depuis une donnée lue en base ou en JSON.

```python
Statut("publie")     # Statut.PUBLIE — recherche par valeur
Statut["PUBLIE"]     # Statut.PUBLIE — recherche par nom
```

> [!tip] `is` plutôt que `==` pour comparer des membres
> Comme chaque membre est un singleton, `is` est la comparaison idiomatique : elle compare des références sans passer par une méthode, donc légèrement plus rapide et sans ambiguïté. Réserver `==` aux cas où l'on compare à une valeur brute (avec `IntEnum` ou `StrEnum`, voir plus bas).
> ```python
> Statut.PUBLIE is Statut.PUBLIE   # True
> ```

## Itérer sur une énumération

```python
for statut in Statut:
    print(statut.name, "->", statut.value)
# BROUILLON -> brouillon
# PUBLIE -> publie
# ARCHIVE -> archive

[s.value for s in Statut]        # ['brouillon', 'publie', 'archive']
list(Statut.__members__)          # ['BROUILLON', 'PUBLIE', 'ARCHIVE']
```

L'itération respecte l'ordre de déclaration — précieux pour remplir un menu déroulant ou générer une documentation.

## Générer les valeurs avec auto()

Quand la valeur exacte n'a pas d'importance et que seul le nom compte, `auto()` attribue une valeur entière croissante à partir de 1.

```python
from enum import Enum, auto

class Priorite(Enum):
    BASSE = auto()
    MOYENNE = auto()
    HAUTE = auto()
# BASSE=1, MOYENNE=2, HAUTE=3
```

> [!warning] `auto()` seulement quand la valeur est un détail d'implémentation
> Si la valeur porte un sens métier (un code HTTP, un libellé stocké en base), l'écrire explicitement — ne pas dépendre de l'ordre des lignes du fichier.

## Garantir l'unicité avec @unique

Par défaut, Python autorise plusieurs noms pour une même valeur : le second devient un alias silencieux du premier — souvent un bug de copier-coller plutôt qu'une intention.

```python
from enum import Enum, unique

@unique
class FeuCasse(Enum):
    ROUGE = 1
    STOP = 1   # même valeur que ROUGE
# ValueError: duplicate values found in <enum 'FeuCasse'>: STOP -> ROUGE
```

> [!info] L'erreur survient à l'import, avant l'exécution du reste du programme
> `@unique` transforme un doublon silencieux en échec immédiat et explicite au chargement du module — la vérification la plus précoce possible.

## IntEnum : des membres qui sont aussi des entiers

```python
from enum import IntEnum

class CodeHTTP(IntEnum):
    OK = 200
    NON_TROUVE = 404
    ERREUR_SERVEUR = 500

CodeHTTP.OK == 200                # True
CodeHTTP.ERREUR_SERVEUR >= 500    # True
sorted([CodeHTTP.ERREUR_SERVEUR, CodeHTTP.OK, CodeHTTP.NON_TROUVE])
# [<CodeHTTP.OK: 200>, <CodeHTTP.NON_TROUVE: 404>, <CodeHTTP.ERREUR_SERVEUR: 500>]
```

Les membres s'additionnent, se comparent et se trient comme des `int` tout en gardant un nom lisible — le bon choix pour des codes HTTP, des codes de sortie, ou tout ce qui doit rester numériquement compatible avec du code existant.

> [!warning] La contrepartie : une frontière de type plus floue
> Un `IntEnum` se compare sans broncher à n'importe quel entier. Sur une `Enum` classique, `Statut.PUBLIE == 1` renvoie `False` sans erreur — ce qui protège mieux contre les confusions. Réserver `IntEnum` aux cas où la compatibilité numérique est réellement utile, pas par habitude.

## StrEnum (Python 3.11+) : des membres qui sont aussi des chaînes

```python
from enum import StrEnum

class Environnement(StrEnum):
    DEV = "developpement"
    STAGING = "staging"
    PROD = "production"

print(Environnement.PROD)              # production — pas "Environnement.PROD" !
Environnement.PROD == "production"     # True
"prefixe-" + Environnement.DEV         # 'prefixe-developpement'
Environnement.PROD.upper()             # 'PRODUCTION'
```

Pratique pour des noms d'environnement, des clés de configuration ou des libellés sérialisés en JSON — l'insertion dans une chaîne ou une réponse HTTP est transparente.

> [!info] Avant Python 3.11
> `StrEnum` n'existait pas ; on obtenait le même effet par héritage multiple : `class Environnement(str, Enum)`. Depuis 3.11, préférer `StrEnum` — plus explicite, mieux pris en charge par les type hints (voir [[Typing — Annotations de type — Index des fiches]]).

## Flag et IntFlag : combiner des options par bits

`Flag` (et sa variante `IntFlag`) modélise des membres que l'on **combine**, à la manière des permissions d'un fichier Linux — chaque membre reçoit une puissance de deux via `auto()`.

```python
from enum import Flag, auto

class Permission(Flag):
    LECTURE = auto()
    ECRITURE = auto()
    EXECUTION = auto()

acces = Permission.LECTURE | Permission.ECRITURE
print(acces)                              # Permission.LECTURE|ECRITURE
Permission.ECRITURE in acces              # True
Permission.EXECUTION in acces             # False
bool(acces & Permission.LECTURE)          # True

for perm in acces:        # une combinaison reste itérable
    print("actif:", perm.name)   # actif: LECTURE / actif: ECRITURE
```

`IntFlag` ajoute la compatibilité entière — la combinaison se convertit en `int`, utile quand un masque de bits doit voyager vers une API ou un système externe :

```python
from enum import IntFlag

class Options(IntFlag):
    NONE = 0
    VERBEUX = 1
    COULEUR = 2
    FORCE = 4

combo = Options.VERBEUX | Options.FORCE
int(combo)   # 5
```

> [!warning] Ne pas prendre IntFlag par défaut
> `IntFlag` affaiblit le typage exactement comme `IntEnum` (comparaison directe aux entiers). Ne le choisir que si un masque de bits entier doit franchir une frontière (base de données, protocole réseau, appel système). Pour un usage interne, `Flag` reste plus sûr et plus lisible.

## Une énumération reste une classe : méthodes, propriétés, __init__

```python
from enum import Enum

class Planete(Enum):
    MERCURE = (3.303e23, 2.4397e6)
    TERRE = (5.976e24, 6.37814e6)

    def __init__(self, masse, rayon):
        self.masse = masse
        self.rayon = rayon

    @property
    def gravite(self):
        G = 6.67300e-11
        return G * self.masse / (self.rayon * self.rayon)

    def poids(self, masse_kg):
        return masse_kg * self.gravite

round(Planete.TERRE.gravite, 2)      # 9.8
round(Planete.TERRE.poids(80), 1)    # 784.2
```

Une méthode plus simple encapsule directement une règle métier sur l'énumération, ce qui évite de dupliquer des conditions ailleurs dans le code :

```python
class Jour(Enum):
    LUNDI = 1
    SAMEDI = 6
    DIMANCHE = 7

    def est_weekend(self):
        return self in (Jour.SAMEDI, Jour.DIMANCHE)

Jour.DIMANCHE.est_weekend()   # True
```

## Quand préférer une énumération à de simples constantes

| Sans énumération | Avec énumération |
|---|---|
| Faute de frappe (`"publei"`) silencieuse | `Statut["PUBLIE"]` lève `KeyError` |
| Aucune liste des valeurs possibles | Itération native sur les membres |
| Pas de type dédié pour les annotations | `def publier() -> Statut` typable |
| Regroupement implicite, fragile | Un seul point de vérité, une classe |

> [!tip] Le critère de décision
> Choisir une énumération dès qu'un ensemble de valeurs est **fermé et connu à l'avance** : statuts, rôles, niveaux, codes, options. Garder de simples constantes pour une valeur isolée sans famille (une limite de taille, une URL de base) — l'envelopper dans une énumération d'un seul membre n'apporterait rien.

## Pour aller plus loin

Voir [[OOP Python 01 — Classes & instances]] pour le socle des classes sur lequel reposent les énumérations, et [[OOP Python 09 — Dataclasses en détail]] pour l'autre grand outil de modélisation de données sans logique complexe.

Sources : [Les énumérations en Python — Stéphane Robert](https://blog.stephane-robert.info/docs/developper/programmation/python/enums/)
