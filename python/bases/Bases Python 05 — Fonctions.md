#python #bases #fonctions

## Définition et appel

```python
def saluer(nom):
    return f"Bonjour {nom}"

resultat = saluer("Alice")   # "Bonjour Alice"
```

## Valeurs par défaut

```python
def puissance(base, exposant=2):
    return base ** exposant

puissance(3)     # 9  — exposant=2 par défaut
puissance(3, 3)  # 27
```

> [!warning] Valeur par défaut mutable
> ```python
> def ajouter(val, liste=[]):   # ❌ la liste est partagée entre les appels
>     liste.append(val)
>     return liste
>
> def ajouter(val, liste=None): # ✅
>     if liste is None:
>         liste = []
>     liste.append(val)
>     return liste
> ```

## Arguments nommés (keyword arguments)

```python
def creer(nom, age, ville="Paris"):
    ...

creer("Alice", 30)                  # positionnel
creer(nom="Alice", age=30)          # nommé
creer("Alice", ville="Lyon", age=30)  # mixte — nommés dans n'importe quel ordre
```

## `*args` et `**kwargs`

```python
def somme(*args):          # args est un tuple
    return sum(args)

somme(1, 2, 3, 4)          # 10

def afficher(**kwargs):    # kwargs est un dict
    for k, v in kwargs.items():
        print(f"{k} = {v}")

afficher(nom="Alice", age=30)
```

```python
def f(a, b, *, force=False):   # * force les suivants à être nommés
    ...

f(1, 2, force=True)   # ✅
f(1, 2, True)         # ❌ TypeError
```

## Déballage à l'appel

```python
args = [1, 2, 3]
somme(*args)           # équivalent à somme(1, 2, 3)

params = {"nom": "Alice", "age": 30}
creer(**params)        # équivalent à creer(nom="Alice", age=30)
```

## Retour multiple

```python
def minmax(lst):
    return min(lst), max(lst)   # retourne un tuple

petit, grand = minmax([3, 1, 4, 1, 5])  # déballage ✅
```

## Portée — LEGB

Python cherche une variable dans l'ordre : **L**ocal → **E**nclosing → **G**lobal → **B**uilt-in.

```python
x = "global"

def f():
    x = "local"     # nouvelle variable locale — ne modifie pas le global
    print(x)        # "local"

def g():
    global x        # déclare qu'on veut le x global
    x = "modifié"

def externe():
    y = "enclosing"
    def interne():
        nonlocal y  # accède au y de externe
        y = "modifié"
    interne()
    print(y)        # "modifié"
```

## Docstrings — documenter une fonction

```python
def additionner(a, b):
    """Additionne deux nombres et renvoie le résultat.

    :param a: Le premier nombre à additionner.
    :param b: Le second nombre à additionner.
    :return: La somme de a et b.
    """
    return a + b

additionner.__doc__   # accessible par attribut
help(additionner)     # ou via help(), qui affiche la docstring formatée
```

Une docstring est une chaîne littérale placée immédiatement après la ligne `def` — pas un commentaire `#`. Elle documente le rôle de la fonction pour quiconque la lit ou l'appelle (autocomplétion de l'éditeur, `help()`, génération de documentation automatique).

> [!tip] Une bonne docstring
> Commence par une phrase courte résumant le rôle de la fonction, décrit les paramètres et la valeur de retour, et reste à jour si la fonction change — une docstring obsolète trompe plus qu'elle n'aide.

## Récursion — une fonction qui s'appelle elle-même

```python
def factorielle(n):
    if n == 0:          # cas de base : arrête la récursion
        return 1
    return n * factorielle(n - 1)   # cas récursif : appelle une version plus petite du problème

factorielle(5)   # 120
```

Toute fonction récursive a besoin des deux : un **cas de base** qui arrête la récursion sans nouvel appel, et un **cas récursif** qui rapproche chaque appel du cas de base. Sans cas de base atteignable, la fonction s'appelle indéfiniment.

```python
def sans_fin(n):
    return sans_fin(n - 1)   # ❌ jamais de cas de base — RecursionError

sans_fin(5)
# RecursionError: maximum recursion depth exceeded
```

> [!warning] Chaque appel récursif consomme de la pile d'appels
> Python interrompt la récursion au-delà d'une profondeur par défaut (autour de 1000 appels imbriqués) avec `RecursionError` — contrairement à une boucle `while`/`for`, qui n'a pas cette limite. La récursion convient bien aux structures naturellement arborescentes (fichiers et sous-dossiers, JSON imbriqué, arbres — voir [[Tri — Index des fiches]] pour tri fusion et tri rapide) ; pour une itération simple sur une séquence plate, une boucle reste plus sûre et souvent plus lisible.

## Fonctions de première classe

```python
def appliquer(fn, valeur):
    return fn(valeur)

appliquer(str.upper, "hello")   # "HELLO"
appliquer(len, [1, 2, 3])       # 3

fonctions = [abs, str, bool]
fonctions[0](-5)   # 5
```

## Lambda

```python
carre = lambda x: x ** 2
carre(4)   # 16

# Utile comme argument de tri ou de transformation
noms = ["Charlie", "Alice", "Bob"]
sorted(noms, key=lambda n: len(n))   # ["Bob", "Alice", "Charlie"]
```

> [!tip] `lambda` pour les cas simples uniquement
> Si la logique dépasse une expression, définir une vraie fonction avec `def` — c'est plus lisible et débogable.

## Pour aller plus loin

Définir une fonction à l'intérieur d'une autre (fonction imbriquée, closure qui capture une variable de son environnement, `nonlocal`) est couvert en détail dans [[Déco 01 — Fonctions comme objets & closures]] — le socle sur lequel reposent les décorateurs.
