#python #bases #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **`__name__`** | `"__main__"` si le fichier est exécuté directement, sinon le nom du module. |
| **`*args`** | Paramètre recevant les arguments positionnels supplémentaires sous forme de tuple. |
| **compréhension de liste** | `[expr for x in iterable if cond]` — syntaxe concise pour construire une liste. |
| **déballage (unpacking)** | Assignation simultanée depuis un itérable : `a, b = (1, 2)`. |
| **docstring** | Chaîne littérale placée juste après un `def` (ou une classe), accessible via `__doc__` ou `help()` — documente le rôle, les paramètres et le retour. |
| **exception** | Objet signalant une erreur à l'exécution. Se propage jusqu'au premier `except` compatible. |
| **expression génératrice** | `(x for x in ...)` — compréhension paresseuse, retourne un générateur. |
| **f-string** | Chaîne préfixée `f"..."` permettant d'insérer des expressions Python via `{...}` (Python 3.6+). Évaluée immédiatement à la création, jamais réévaluée. |
| **falsy** | Valeur évaluée à `False` dans un contexte booléen : `0`, `""`, `[]`, `{}`, `None`, `False`. |
| **frozenset** | Version immuable et hashable d'un set — utilisable comme clé de dictionnaire ou élément d'un autre set, contrairement à un `set` normal. |
| **générateur** | Fonction avec `yield` — produit les valeurs à la demande. Économise la mémoire. |
| **gestionnaire de contexte** | Objet utilisé avec `with` — garantit l'exécution de code de nettoyage (`__enter__`/`__exit__`). |
| **`global`** | Déclare dans une fonction qu'on veut accéder à la variable globale et la modifier. |
| **hashable** | Objet pouvant servir de clé de dict ou d'élément de set. Doit être immuable et implémenter `__hash__`. |
| **immuable** | Objet dont la valeur ne peut pas changer après création : `int`, `float`, `str`, `tuple`, `frozenset`. |
| **itérable** | Objet qu'on peut parcourir avec `for` : listes, tuples, chaînes, dict, generators... |
| **itérateur** | Objet avec `__next__()` retournant le prochain élément. Épuisable. |
| **`**kwargs`** | Paramètre recevant les arguments nommés supplémentaires sous forme de dict. |
| **LEGB** | Ordre de résolution des noms : Local → Enclosing → Global → Built-in. |
| **module** | Fichier `.py` importable. |
| **mutable** | Objet modifiable en place : `list`, `dict`, `set`. |
| **`nonlocal`** | Déclare qu'on veut accéder à la variable de la fonction englobante. |
| **package** | Dossier contenant un `__init__.py` — regroupe des modules. |
| **portée (scope)** | Zone du code où un nom est visible. Python suit la règle LEGB. |
| **`raise`** | Lève une exception manuellement. |
| **récursion** | Une fonction qui s'appelle elle-même, avec un cas de base (arrête la récursion) et un cas récursif (rapproche du cas de base). Limitée par la profondeur de pile (`RecursionError`). |
| **slicing** | Extraction d'une sous-séquence : `s[start:stop:step]`. Retourne une copie. |
| **t-string** | Chaîne préfixée `t"..."` (Python 3.14+, PEP 750) produisant un objet `Template` plutôt qu'une `str` — permet de traiter les valeurs interpolées (échappement, traduction) avant le rendu final. |
| **truthy** | Toute valeur non falsy. |
| **typage dynamique** | Le type d'une variable est déterminé à l'exécution, pas à la déclaration. |
| **typage fort** | Python refuse les opérations entre types incompatibles : `"3" + 3` → `TypeError`. |
