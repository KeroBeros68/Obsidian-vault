#python #bases #pièges #erreurs #debugging

## 🪤 Piège 1 — Valeur par défaut mutable

```python
def ajouter(val, liste=[]):   # ❌ la liste est créée une fois pour toutes
    liste.append(val)
    return liste

ajouter(1)   # [1]
ajouter(2)   # [1, 2]  ← pas [2] !

def ajouter(val, liste=None):  # ✅
    if liste is None:
        liste = []
    liste.append(val)
    return liste
```

---

## 🪤 Piège 2 — Copie superficielle vs profonde

```python
original = [[1, 2], [3, 4]]
copie = original[:]       # ❌ copie superficielle — les sous-listes sont partagées
copie[0].append(99)
print(original)            # [[1, 2, 99], [3, 4]] — original modifié !

import copy
copie = copy.deepcopy(original)  # ✅
```

---

## 🪤 Piège 3 — `is` au lieu de `==`

```python
a = 1000
b = 1000
a is b    # False (deux objets distincts)
a == b    # True  ✅

# Fonctionne par coïncidence pour les petits entiers (-5 à 256) mis en cache
x = 5
y = 5
x is y    # True — mais c'est un détail d'implémentation, ne pas s'y fier
```

---

## 🪤 Piège 4 — Modifier une liste en l'itérant

```python
lst = [1, 2, 3, 4, 5]
for x in lst:
    if x % 2 == 0:
        lst.remove(x)    # ❌ saute des éléments

lst = [x for x in lst if x % 2 != 0]  # ✅ nouvelle liste
# ou
for x in lst[:]:   # ✅ itérer sur une copie
    if x % 2 == 0:
        lst.remove(x)
```

---

## 🪤 Piège 5 — `{}` crée un dict, pas un set

```python
vide = {}         # dict ❌ si on voulait un set
vide = set()      # ✅

singleton = {1}   # set — mais {1: ...} serait un dict
```

---

## 🪤 Piège 6 — Portée de variable dans une boucle

```python
fonctions = [lambda: i for i in range(3)]
fonctions[0]()   # 2 — pas 0 !
# Toutes les lambdas capturent la même variable i (valeur finale = 2)

fonctions = [lambda i=i: i for i in range(3)]  # ✅ capturer la valeur
fonctions[0]()   # 0 ✅
```

---

## 🪤 Piège 7 — Comparer des flottants avec `==`

```python
0.1 + 0.2 == 0.3   # False

import math
math.isclose(0.1 + 0.2, 0.3)   # True ✅
```

---

## 🪤 Piège 8 — `except Exception` trop large

```python
try:
    traitement()
except Exception:
    pass   # ❌ masque KeyboardInterrupt, memory errors... et tous les bugs

except Exception as e:
    logger.error(e)   # ✅ au moins logger l'erreur

except ValueError:    # ✅ capturer le type précis
    ...
```

---

## 🪤 Piège 9 — String immuable — concaténation en boucle

```python
resultat = ""
for mot in mots:
    resultat += mot   # ❌ crée une nouvelle chaîne à chaque itération — O(n²)

resultat = "".join(mots)   # ✅ O(n)
```

---

## 🪤 Piège 10 — `range` excluant la borne supérieure

```python
for i in range(5):
    print(i)    # 0 1 2 3 4 — pas 5 !

list(range(1, 6))   # [1, 2, 3, 4, 5]
```

---

## 🪤 Piège 11 — `strip(x)` retire des caractères, pas une sous-chaîne

```python
# ❌ On croit retirer le mot "template"
"template.py".strip("template")   # '.py' → surprise !
# strip a enlevé t, e, m, p, l, a un par un depuis les bords, pas le mot entier

# ✅ Pour un préfixe/suffixe exact, removeprefix/removesuffix (Python 3.9+)
"template.py".removeprefix("template")   # '.py'  — même résultat ici, mais pour la bonne raison
"img_photo.png".removeprefix("img_")     # 'photo.png'
"rapport.pdf".removesuffix(".pdf")       # 'rapport'
```

> [!warning] `strip` ne connaît que des caractères, jamais un mot entier
> `strip("motif")` retire chaque caractère de l'ensemble `{m, o, t, i, f}` tant qu'il apparaît en bordure de la chaîne — pas la sous-chaîne `"motif"` elle-même. Le résultat semble parfois correct par coïncidence, ce qui rend le piège plus sournois. Voir [[Bases Python 09 — Méthodes de chaînes]].

---

## 🪤 Piège 12 — Oublier que `__exit__` décide de propager ou non l'exception

```python
class Connexion:
    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.fermer()
        return True   # ❌ supprime SILENCIEUSEMENT toute exception, voulu ou non

with Connexion() as c:
    1 / 0   # ZeroDivisionError levée... puis avalée sans message par __exit__
```

> [!warning] `return True` dans `__exit__` n'est pas un simple nettoyage
> Contrairement à `finally`, qui laisse toujours l'exception se propager après le nettoyage, `__exit__` peut explicitement l'arrêter en retournant une valeur vraie. Ne retourner `True` que lorsque supprimer l'exception est le comportement réellement voulu (par exemple dans un context manager dédié à ignorer certaines erreurs, comme `contextlib.suppress`) — sinon, retourner `False` ou ne rien retourner. Voir [[Bases Python 11 — Gestionnaires de contexte (context managers)]].

---

## 🪤 Piège 13 — `case` général placé avant un `case` plus précis

```python
match valeur:
    case int():          # ❌ capture TOUS les int, y compris 0
        return "entier"
    case 0:              # inatteignable — jamais testé
        return "zéro"
```

Le premier `case` qui matche l'emporte, exactement comme un `elif` — un motif large placé trop tôt rend silencieusement inatteignable tout motif plus précis placé après lui, sans erreur ni avertissement à l'exécution. Voir [[Bases Python 12 — Pattern matching (match-case)]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Valeur par défaut mutable | Utiliser `None` et initialiser dans le corps |
| Copie superficielle | `copy.deepcopy()` pour les imbriqués |
| `is` vs `==` | `is` uniquement pour `None` et singletons |
| Modifier en itérant | Itérer sur une copie ou utiliser une compréhension |
| `{}` vide | `set()` pour un ensemble vide |
| Lambda en boucle | Capturer la valeur avec `lambda i=i: i` |
| Égalité flottante | `math.isclose()` |
| `except` trop large | Capturer le type précis |
| Concaténation de chaînes | `"".join(liste)` |
| `range` exclusif | `range(1, n+1)` pour inclure `n` |
| `strip("mot")` sur une sous-chaîne | `removeprefix`/`removesuffix` pour un texte exact |
| `__exit__` qui retourne `True` sans le vouloir | Ne retourner une valeur vraie que pour supprimer délibérément une exception |
| `case` général placé avant un `case` précis | Ordonner du plus spécifique au plus général, comme pour `if`/`elif` |
