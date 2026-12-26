#python #bases #context-managers #with

## Le problème que `with` résout

Un nettoyage de ressource (fermer un fichier, libérer un verrou, fermer une connexion) doit s'exécuter même si une exception survient entre l'ouverture et la fermeture — exactement le rôle de `finally` (voir [[Bases Python 07 — Gestion d'erreurs]]) :

```python
f = open("data.txt")
try:
    contenu = f.read()
finally:
    f.close()   # exécuté même si read() lève
```

`with` encapsule ce couple ouverture/nettoyage garanti dans une syntaxe dédiée, pour tout objet qui implémente le bon protocole :

```python
with open("data.txt") as f:
    contenu = f.read()
# f.close() appelé automatiquement à la sortie du bloc, même en cas d'exception
```

## Le protocole `__enter__` / `__exit__`

`with` n'est pas magique : il appelle deux méthodes que n'importe quelle classe peut définir.

```python
class GestionnaireFichier:
    def __init__(self, nom, mode="r"):
        self.nom = nom
        self.mode = mode

    def __enter__(self):
        self.fichier = open(self.nom, self.mode)
        return self.fichier          # valeur liée au `as`

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.fichier.close()
        return False                 # False = ne pas supprimer une exception éventuelle

with GestionnaireFichier("data.txt") as f:
    contenu = f.read()
```

- `__enter__()` s'exécute à l'entrée du bloc ; sa valeur de retour est celle liée par `as`.
- `__exit__(exc_type, exc_val, exc_tb)` s'exécute à la sortie du bloc, **toujours** — que le bloc se termine normalement ou par une exception. Si aucune exception n'a eu lieu, les trois arguments valent `None`.

> [!warning] Ce que retourne `__exit__` décide du sort de l'exception
> Si `__exit__` retourne une valeur vraie (`True`), l'exception qui a traversé le bloc `with` est **supprimée** — elle ne se propage pas plus loin, comme si de rien n'était. Retourner `False` ou `None` (le défaut si on ne met pas de `return`) la laisse se propager normalement. Supprimer une exception sans le vouloir explicitement est une source de bugs silencieux — ne retourner une valeur vraie que lorsque c'est délibérément l'objectif du context manager.

## `contextlib.contextmanager` — la version fonction/générateur

Écrire une classe entière pour un context manager simple est souvent plus verbeux que nécessaire. Le décorateur `@contextmanager` (voir aussi [[Déco 10 — Décorateurs de la librairie standard]]) transforme une fonction génératrice en context manager :

```python
from contextlib import contextmanager

@contextmanager
def connexion_db(url):
    conn = ouvrir_connexion(url)
    try:
        yield conn            # tout avant yield = __enter__, la valeur cédée = celle du `as`
    finally:
        conn.close()          # tout après yield (dans le finally) = __exit__

with connexion_db("postgres://...") as conn:
    conn.execute("SELECT 1")
```

Le `yield` marque la frontière : le code avant `yield` s'exécute comme `__enter__`, l'objet cédé devient la valeur de `as`, et le code après `yield` (protégé par `try`/`finally`) s'exécute comme `__exit__` — y compris si le corps du `with` lève une exception, puisqu'elle remonte au point du `yield`.

> [!tip] Classe ou générateur : quand choisir quoi
> Un générateur `@contextmanager` convient pour un cas simple, à usage unique, sans état complexe à exposer. Une classe convient dès que le context manager a besoin de méthodes supplémentaires, d'un état réutilisable entre plusieurs usages, ou d'une logique de suppression d'exception plus fine que le `try`/`finally` implicite d'un générateur.

## Plusieurs context managers dans un seul `with`

```python
with open("entree.txt") as src, open("sortie.txt", "w") as dst:
    dst.write(src.read())
```

Équivalent à des `with` imbriqués — les gestionnaires sont ouverts de gauche à droite, et fermés dans l'ordre inverse (le dernier ouvert est le premier fermé), même en cas d'exception.

## `ExitStack` — un nombre de context managers connu seulement à l'exécution

```python
from contextlib import ExitStack

noms_fichiers = ["a.txt", "b.txt", "c.txt"]   # nombre inconnu à l'écriture du code

with ExitStack() as pile:
    fichiers = [pile.enter_context(open(nom)) for nom in noms_fichiers]
    # tous fermés automatiquement à la sortie du bloc, dans l'ordre inverse d'ouverture
```

`ExitStack` résout un cas que la syntaxe `with a, b, c:` ne peut pas exprimer : une liste de context managers dont la taille n'est connue qu'au moment de l'exécution (une boucle, un nombre variable de ressources).

## `contextlib.suppress` — ignorer une exception précise

```python
from contextlib import suppress

with suppress(FileNotFoundError):
    os.remove("fichier_peut_etre_absent.txt")
# aucune exception propagée si le fichier n'existe pas
```

Équivalent concis à un `try`/`except FileNotFoundError: pass` — voir [[Bases Python 07 — Gestion d'erreurs]] pour le rappel de ce pattern dans le contexte plus large de la gestion d'erreurs.

## Prérequis & suite

- [[Bases Python — Index des fiches]] ← retour à l'index du module
- [[Bases Python 07 — Gestion d'erreurs]] ← prérequis : `try`/`finally` et `contextlib.suppress`
- [[OOP Python 04 — Méthodes spéciales (dunder)]] ← lien : `__enter__`/`__exit__` dans le contexte plus large des méthodes spéciales
- [[Déco 10 — Décorateurs de la librairie standard]] ← lien : `@contextmanager` aux côtés des autres décorateurs de la librairie standard

Sources : [Les gestionnaires de contexte en Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/context-managers/)
