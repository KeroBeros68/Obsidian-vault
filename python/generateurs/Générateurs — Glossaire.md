#python #generateurs #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **amorçage** | Premier appel `next(gen)` ou `gen.send(None)` qui avance jusqu'au premier `yield`. Obligatoire avant `send(valeur)`. |
| **`close()`** | Lève `GeneratorExit` au `yield` courant. Permet au générateur de se nettoyer via `finally`. |
| **évaluation paresseuse** | Les valeurs sont calculées à la demande, pas toutes d'un coup. Économise la mémoire. |
| **expression génératrice** | `(expr for x in it)` — syntaxe compacte créant un générateur sans `def`. |
| **fonction génératrice** | Fonction contenant `yield`. Retourne un objet générateur à l'appel. |
| **générateur** | Itérateur créé par une fonction génératrice ou une expression génératrice. Usage unique. |
| **`GeneratorExit`** | Exception spéciale levée par `close()`. Ne doit pas être ignorée. |
| **`iter(obj)`** | Appelle `obj.__iter__()`. Retourne l'itérateur associé. |
| **itérable** | Objet implémentant `__iter__()`. Peut produire un itérateur. Ex : `list`, `str`, `dict`, `range`. |
| **itérateur** | Objet implémentant `__iter__()` et `__next__()`. Produit les valeurs une à une. Épuisable. |
| **itérateur infini** | Générateur sans `StopIteration`. À utiliser avec `islice` ou `takewhile` pour limiter. |
| **`itertools`** | Module standard fournissant des générateurs efficaces : `chain`, `islice`, `product`, `groupby`... |
| **`next(it)`** | Appelle `it.__next__()`. Retourne la valeur suivante ou lève `StopIteration`. |
| **`next(it, défaut)`** | Retourne `défaut` au lieu de lever `StopIteration`. |
| **pipeline** | Chaîne de générateurs où chaque étape consomme la précédente paresseusement. |
| **protocole itérateur** | Contrat Python : `__iter__` retourne `self`, `__next__` retourne la valeur suivante ou lève `StopIteration`. |
| **`send(val)`** | Injecte `val` dans le générateur suspendu au `yield`. `yield` s'évalue alors à `val`. |
| **`StopIteration`** | Exception levée par `__next__` quand il n'y a plus de valeurs. Signal de fin d'itération pour `for`. |
| **`throw(exc)`** | Lève `exc` à l'endroit où le générateur est suspendu. |
| **`yield`** | Suspend l'exécution de la fonction, retourne une valeur à l'appelant, reprend au prochain `next()`. |
| **`yield from`** | Délègue l'itération à un sous-itérable. Propage `send()`, `throw()`, et la valeur de `return`. |
