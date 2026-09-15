#python #oop #dataclasses #avancé

## Ce que @dataclass génère

Voir [[OOP Python 08 — ABC & interfaces]] pour l'introduction (`__init__`, `__repr__`, `__eq__` générés à partir des attributs typés). Le gain se voit surtout par contraste avec une classe écrite à la main :

```python
class ArticleClassique:
    def __init__(self, reference, prix, quantite=0):
        self.reference = reference
        self.prix = prix
        self.quantite = quantite

print(ArticleClassique("STY-01", 1.5, 100))
# <__main__.ArticleClassique object at 0x786bc7f372f0> — illisible

print(ArticleClassique("STY-01", 1.5, 100) == ArticleClassique("STY-01", 1.5, 100))
# False — comparaison par identité, pas par valeur
```

> [!info] Deux dataclasses aux mêmes valeurs sont égales, deux objets classiques ne le sont pas
> `@dataclass` génère un `__eq__` qui compare les attributs un par un. Une classe écrite à la main sans `__eq__` explicite hérite de la comparaison par identité (`is`) — deux instances distinctes ne sont jamais égales même avec un contenu identique.

## Le piège des valeurs par défaut mutables

Une valeur par défaut immuable (nombre, chaîne, booléen, `None`) s'écrit directement après le type. Mais Python **refuse** un défaut mutable direct — le même piège que pour les arguments de fonction (voir [[Bases Python — Pièges classiques]], Piège 1), sauf qu'ici Python le détecte et lève une erreur explicite plutôt que de le laisser passer silencieusement :

```python
from dataclasses import dataclass

@dataclass
class Mauvais:
    articles: list = []
```
```
ValueError: mutable default <class 'list'> for field articles is not allowed: use default_factory
```

`field(default_factory=...)` est la solution : on passe un appelable (`list`, `dict`, ou une lambda) que Python invoque pour créer une nouvelle valeur **à chaque instance**.

```python
from dataclasses import dataclass, field

@dataclass
class Panier:
    client: str
    articles: list[str] = field(default_factory=list)

p1 = Panier(client="Alice")
p2 = Panier(client="Bob")
p1.articles.append("STY-01")
print(p1)   # Panier(client='Alice', articles=['STY-01'])
print(p2)   # Panier(client='Bob', articles=[]) — bien indépendant
```

> [!tip] `default_factory` accepte n'importe quel appelable
> `field(default_factory=lambda: {"actif": True})` pour un dictionnaire pré-rempli, ou toute fonction sans argument qui construit la valeur par défaut.

## __post_init__ : calculer ou valider après construction

Un attribut parfois n'est pas fourni à la construction, mais dérivé des autres. `field(init=False)` retire le champ des paramètres du constructeur généré, et `__post_init__` — appelé automatiquement juste après — lui donne sa valeur :

```python
from dataclasses import dataclass, field

@dataclass
class Commande:
    prix_unitaire: float
    quantite: int
    total: float = field(init=False)

    def __post_init__(self):
        self.total = self.prix_unitaire * self.quantite

c = Commande(prix_unitaire=2.5, quantite=4)
print(c)   # Commande(prix_unitaire=2.5, quantite=4, total=10.0)
```

> [!tip] `__post_init__` est aussi le bon endroit pour valider
> Lever une exception ici (une quantité négative, un format invalide) bloque la construction d'un objet incohérent — mais une dataclass reste un contrat de structure, pas de validation de type à l'exécution (voir plus bas). Sur une dataclass `frozen`, `__post_init__` ne peut pas affecter un attribut par simple assignation ; ce cas est traité dans [[OOP Python 07 — Héritage multiple & MRO]].

## frozen=True : immuable, donc hachable

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Point:
    x: float
    y: float

origine = Point(0.0, 0.0)
origine.x = 10.0   # FrozenInstanceError: cannot assign to field 'x'
```

> [!info] L'immuabilité rend l'objet hachable
> Une dataclass `frozen=True` peut servir de clé de dictionnaire ou entrer dans un `set` — impossible avec une dataclass mutable, qui n'implémente pas `__hash__` par défaut :
> ```python
> print({Point(1.0, 2.0), Point(1.0, 2.0)})   # {Point(x=1.0, y=2.0)} — dédupliqués
> ```

## order=True : trier comme un tuple de champs

`@dataclass` génère `__eq__` par défaut, mais pas les opérateurs d'ordre. `order=True` les ajoute, en comparant les attributs **dans leur ordre de déclaration** — exactement comme Python comparerait un tuple `(champ1, champ2, ...)`.

```python
from dataclasses import dataclass

@dataclass(order=True)
class Version:
    majeure: int
    mineure: int
    patch: int

versions = [Version(1, 2, 0), Version(1, 0, 5), Version(2, 0, 0)]
sorted(versions)
# [Version(1,0,5), Version(1,2,0), Version(2,0,0)] — trié majeure puis mineure puis patch
```

> [!warning] L'ordre de déclaration des champs pilote le tri
> Placer en premier l'attribut le plus significatif pour la comparaison. Si le tri naturel ne doit pas suivre l'ordre de déclaration, exclure un champ avec `field(compare=False)`.

## asdict / astuple : convertir pour sérialiser

```python
from dataclasses import dataclass, field, asdict, astuple

@dataclass
class Serveur:
    hote: str
    port: int

srv = Serveur(hote="db-prod", port=5432)
asdict(srv)    # {'hote': 'db-prod', 'port': 5432}
astuple(srv)   # ('db-prod', 5432)
```

> [!tip] `asdict` est récursif
> Si une dataclass contient d'autres dataclasses, toute l'arborescence est convertie en dictionnaires imbriqués — une structure prête pour `json.dumps` sans conversion manuelle :
> ```python
> @dataclass
> class Cluster:
>     nom: str
>     noeuds: list[Serveur] = field(default_factory=list)
>
> cl = Cluster(nom="prod", noeuds=[Serveur("n1", 5432), Serveur("n2", 5432)])
> asdict(cl)
> # {'nom': 'prod', 'noeuds': [{'hote': 'n1', 'port': 5432}, {'hote': 'n2', 'port': 5432}]}
> ```

## slots=True : moins de mémoire, attributs figés

Par défaut, chaque instance stocke ses attributs dans un `__dict__` interne — souple mais coûteux en mémoire. `slots=True` (Python 3.10+) le remplace par une structure figée : moins de mémoire par instance, accès aux attributs plus rapide.

```python
from dataclasses import dataclass

@dataclass(slots=True)
class PointSlots:
    x: float
    y: float

ps = PointSlots(1.0, 2.0)
print(PointSlots.__slots__)   # ('x', 'y')
ps.z = 3.0   # AttributeError: 'PointSlots' object has no attribute 'z'
```

> [!tip] La rigidité de `slots` attrape les fautes de frappe
> Impossible d'ajouter un attribut hors de ceux déclarés — ce qui semble contraignant devient un filet de sécurité contre une faute de frappe sur un nom d'attribut. Activer `slots=True` par défaut sur les dataclasses créées en grande quantité, sauf besoin réel d'attributs dynamiques.

## Dataclass, dict, NamedTuple ou Pydantic

| Outil | Quand le choisir | Limite principale |
|---|---|---|
| `dict` | Données passagères, clés dynamiques inconnues à l'écriture | Aucune structure garantie, fautes de frappe silencieuses |
| `NamedTuple` | Petit enregistrement immuable et itérable comme un tuple | Pas de logique métier, immuabilité obligatoire — voir [[Typing 08 — TypedDict & NamedTuple]] |
| `@dataclass` | Objet métier structuré, mutable ou non, avec méthodes | Ne valide pas les types à l'exécution |
| Pydantic | Données externes à valider (API, config, formulaire) | Dépendance tierce à installer — voir [[Pydantic — Index des fiches]] |

> [!warning] Une dataclass ne valide rien à l'exécution
> `Article(reference=42, prix="cher")` fonctionne sans broncher : les annotations de type d'une dataclass ne sont, comme pour toute fonction Python, jamais vérifiées à l'exécution (voir [[Typing — Annotations de type — Index des fiches]]). Pour des données externes non fiables — corps de requête API, fichier de configuration, saisie utilisateur — il faut une validation réelle : c'est le rôle de [[Pydantic — Index des fiches]], qui vérifie et convertit les types automatiquement. La dataclass sert aux données que le code produit et maîtrise déjà.

## Pour aller plus loin

Voir [[OOP Python 08 — ABC & interfaces]] pour la place de `@dataclass` face au duck typing et aux `Protocol`, et [[Typing — Annotations de type — Index des fiches]] pour les annotations de type qui en sont le socle.

Sources : [Les dataclasses en Python — Stéphane Robert](https://blog.stephane-robert.info/docs/developper/programmation/python/dataclasses/)
