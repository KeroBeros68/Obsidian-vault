#python #bases #dictionnaires #ensembles

## Dictionnaires

```python
d = {"nom": "Alice", "age": 30}
d = {}                          # dict vide
d = dict(nom="Alice", age=30)   # syntaxe alternative
```

Les clés doivent être **hashables** (str, int, tuple, ...). Les valeurs peuvent être de n'importe quel type.

```python
d = dict([("nom", "Alice"), ("age", 30)])      # depuis une liste de tuples
d = dict(zip(["nom", "age"], ["Alice", 30]))   # depuis deux listes combinées

grille = {(0, 0): "X", (1, 1): "O"}   # un tuple (hashable) comme clé — utile pour des coordonnées
```

> [!warning] `True`, `1` et `1.0` sont la même clé
> Python considère ces trois valeurs comme égales (`True == 1 == 1.0`) et donc comme la **même clé** de dictionnaire :
> ```python
> d = {True: "A", 1: "B", 1.0: "C"}
> print(d)   # {True: 'C'} — une seule clé, la dernière valeur écrite gagne
> ```

## Accès & modification

```python
d["nom"]            # "Alice" — KeyError si clé absente
d.get("age")        # 30
d.get("ville", "?") # "?" si clé absente (valeur par défaut) ✅

d["ville"] = "Paris"  # ajout ou modification
del d["age"]          # suppression — KeyError si absente
d.pop("nom")          # supprime et retourne la valeur
d.pop("x", None)      # sans KeyError si absente ✅
d.popitem()           # retire et retourne la dernière paire insérée, en tuple (clé, valeur)

"nom" in d          # True — test d'appartenance
len(d)              # nombre de paires
```

## Itération

```python
for cle in d:              # itère sur les clés
for cle in d.keys():       # idem, explicite
for val in d.values():     # itère sur les valeurs
for cle, val in d.items(): # itère sur les paires ✅ (le plus courant)
    print(f"{cle} → {val}")
```

## Méthodes utiles

```python
d.update({"x": 1, "y": 2})    # fusionne (modifie d en place)
d | {"x": 1}                   # fusion — nouvelle dict (Python 3.9+)
d |= {"x": 1}                  # fusion en place (Python 3.9+)
{**d, **{"x": 1}}               # fusion — nouvelle dict, compatible toutes versions Python 3

d.setdefault("score", 0)       # ajoute "score":0 seulement si absent
d.copy()                       # copie superficielle
```

> [!warning] En cas de clé en double, le dernier dictionnaire gagne
> Que ce soit avec `update()`, `|`/`|=` ou `{**a, **b}`, une clé présente dans les deux dictionnaires est écrasée par la valeur du second (`b`, ou l'argument de `update()`) — jamais fusionnée ni cumulée.

> [!info] `.keys()`, `.values()`, `.items()` renvoient des vues dynamiques, pas des listes
> Ces vues restent connectées au dictionnaire : si celui-ci change après coup, la vue déjà obtenue reflète la modification.
> ```python
> cles = d.keys()
> d["nouvelle"] = 1
> list(cles)   # inclut "nouvelle" — la vue s'est mise à jour
> ```
> Pour figer une copie au moment de l'appel, convertir explicitement : `list(d.keys())`.

## Dictionnaires imbriqués

Un dictionnaire peut contenir d'autres dictionnaires — la structure typique d'une réponse d'API ou d'un fichier JSON.

```python
employes = {
    "E001": {"nom": "Alice", "salaire": 45000},
    "E002": {"nom": "Bob", "salaire": 40000},
}

employes["E001"]["nom"]        # "Alice" — on chaîne les crochets
employes["E001"]["salaire"] = 48000   # modifie une valeur imbriquée
employes["E001"]["departement"] = "IT"  # ajoute une clé au niveau imbriqué
```

> [!warning] Accès sécurisé à un niveau imbriqué absent
> `employes["E003"]["adresse"]["ville"]` lève `KeyError` dès que **n'importe quel** niveau intermédiaire est absent. Chaîner des `get()` avec `{}` comme valeur de repli à chaque étape évite l'erreur :
> ```python
> ville = employes.get("E003", {}).get("adresse", {}).get("ville", "Non renseignée")
> ```
> Au-delà de deux ou trois niveaux d'imbrication, une structure devient difficile à lire — envisager une `dataclass` ou aplatir les données plutôt que d'empiler les niveaux.

## Dict par compréhension

```python
carrés = {n: n**2 for n in range(5)}
# {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}

inversé = {v: k for k, v in d.items()}
```

## Ensembles (set)

```python
s = {1, 2, 3}
s = set()           # ensemble vide — {} crée un dict !
s = set([1,1,2,3])  # {1, 2, 3} — doublons supprimés
```

Les éléments doivent être **hashables**. Un ensemble est **non ordonné** (pas d'indexation).

## Opérations ensemblistes

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

a | b    # union          {1, 2, 3, 4, 5, 6}
a & b    # intersection   {3, 4}
a - b    # différence     {1, 2}
a ^ b    # différence sym {1, 2, 5, 6}

a.issubset(b)    # a ⊆ b ?
a.issuperset(b)  # a ⊇ b ?
a.isdisjoint(b)  # aucun élément commun ?

a <= b    # équivalent à issubset(b)
a >= b    # équivalent à issuperset(b)
```

> [!tip] Comparer deux collections sans boucle
> La différence entre deux sets répond directement à « qu'est-ce qui a changé ? » :
> ```python
> avant = {"web-1", "web-2", "db-1"}
> apres = {"web-1", "web-3", "db-1", "db-2"}
>
> ajoutes  = apres - avant   # {'web-3', 'db-2'}
> retires  = avant - apres   # {'web-2'}
> communs  = avant & apres   # {'web-1', 'db-1'}
> ```

## Méthodes set

```python
s.add(4)          # ajoute un élément
s.remove(4)       # supprime — KeyError si absent
s.discard(4)      # supprime sans erreur si absent ✅
s.pop()           # retire un élément arbitraire
s.clear()         # vide l'ensemble
4 in s            # test d'appartenance — O(1)
```

## frozenset — la version immuable

```python
fs = frozenset([1, 2, 3])
# fs.add(4)   # ❌ AttributeError — un frozenset est figé après création

# Un set normal n'est pas hashable, donc pas utilisable comme clé de dict ou élément de set
cache = {frozenset(["a", "b"]): "resultat"}   # ✅ possible seulement avec frozenset
print(cache[frozenset(["b", "a"])])            # 'resultat' — l'ordre des éléments ne compte pas
```

> [!info] Immuable → hashable
> Un `set` classique est mutable, donc non hashable : il ne peut ni servir de clé de dictionnaire, ni être un élément d'un autre set. Le `frozenset` fige le contenu, ce qui le rend hashable — utile pour représenter une combinaison figée (un jeu de permissions, une paire de tags) qu'on veut indexer.

## Cas d'usage

| Structure | Quand l'utiliser |
|-----------|----------------|
| `dict` | Associer des clés à des valeurs, lookup par clé |
| `set` | Dédoublonner, tester l'appartenance rapidement, opérations ensemblistes |

```python
# Dédoublonner une liste (ordre non conservé)
unique = list(set([3, 1, 2, 1, 3]))

# Dédoublonner en conservant l'ordre d'apparition
unique_ordonne = list(dict.fromkeys([3, 1, 2, 1, 3]))   # [3, 1, 2]

# Lookup rapide
valides = {"admin", "moderateur", "editeur"}
if role in valides:   # O(1) vs O(n) pour une liste ✅
    ...
```

> [!tip] `set()` dédoublonne vite mais perd l'ordre
> `list(set(...))` est la méthode la plus rapide pour dédoublonner, mais l'ordre d'origine n'est pas garanti. Pour le conserver, `list(dict.fromkeys(...))` déduplique tout aussi bien tout en préservant la séquence — les dictionnaires gardent l'ordre d'insertion depuis Python 3.7.

> [!warning] `{}` crée un dict, pas un set
> ```python
> vide_dict = {}        # dict ❌ si on voulait un set
> vide_set  = set()     # ✅
> ```
