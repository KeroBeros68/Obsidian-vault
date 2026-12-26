#python #stdlib-pratique #fichiers #io

## `open()` et le mode d'ouverture

```python
f = open("data.txt", mode="r", encoding="utf-8")
```

Le mode détermine ce que l'opération peut faire, et si le fichier doit déjà exister :

| Mode | Effet |
|---|---|
| `"r"` | Lecture seule — erreur si le fichier n'existe pas (défaut) |
| `"w"` | Écriture — **écrase** le contenu existant, crée le fichier s'il n'existe pas |
| `"a"` | Écriture en ajout — conserve le contenu existant, écrit à la suite |
| `"x"` | Création exclusive — erreur si le fichier existe déjà |
| `"r+"` | Lecture et écriture, sans tronquer |
| `"b"` (suffixe) | Mode binaire — `"rb"`, `"wb"` : manipule des `bytes`, pas des `str` |

> [!warning] `"w"` tronque immédiatement, avant même d'écrire quoi que ce soit
> Ouvrir en `"w"` vide le fichier existant dès l'ouverture — pas seulement au moment d'un `write()`. Une erreur arrivant juste après l'ouverture (avant tout `write`) laisse déjà le fichier vide. Pour ajouter sans perdre le contenu existant, `"a"` est le mode correct, pas `"w"` suivi d'une relecture.

## Toujours via `with` — voir [[Bases Python 11 — Gestionnaires de contexte (context managers)]]

```python
with open("data.txt", encoding="utf-8") as f:
    contenu = f.read()
# f.close() garanti, même si une exception survient pendant la lecture
```

Un fichier ouvert sans `with` doit être fermé manuellement (`f.close()`) — oublié en cas d'exception, le fichier reste ouvert jusqu'à la fin du programme (ou du ramasse-miettes), ce qui peut bloquer d'autres processus ou perdre des données en écriture non vidée du buffer.

## Lire : `read()`, `readline()`, `readlines()`, itération directe

```python
with open("data.txt", encoding="utf-8") as f:
    f.read()        # tout le fichier en une seule str — charge tout en mémoire
    f.readline()     # une seule ligne, avec le \n final
    f.readlines()    # liste de toutes les lignes — charge tout en mémoire aussi

with open("data.txt", encoding="utf-8") as f:
    for ligne in f:              # ✅ une ligne à la fois, sans tout charger
        traiter(ligne.rstrip("\n"))
```

> [!tip] Itérer directement sur le fichier plutôt que `readlines()`
> `for ligne in f:` lit une ligne à la fois (comme un générateur, voir [[Générateurs 01 — Itérables & protocole itérateur]]) — la mémoire utilisée reste constante quelle que soit la taille du fichier. `readlines()` charge tout le fichier en mémoire sous forme de liste avant de rendre la main, ce qui pose problème sur un fichier volumineux.

## Écrire : `write()` et `writelines()`

```python
with open("sortie.txt", mode="w", encoding="utf-8") as f:
    f.write("première ligne\n")      # write() n'ajoute jamais de \n automatiquement
    f.writelines(["deuxième\n", "troisième\n"])   # écrit chaque élément, sans ajouter de séparateur
```

`writelines` ne concatène pas avec un séparateur entre les éléments — chaque chaîne de la liste doit déjà contenir son propre `\n` si une ligne par élément est voulue.

## `encoding` — explicite plutôt qu'implicite

```python
# ❌ dépend de l'encodage par défaut de la plateforme (pas toujours UTF-8, notamment sur Windows)
with open("data.txt") as f:
    contenu = f.read()

# ✅ comportement identique sur toute plateforme
with open("data.txt", encoding="utf-8") as f:
    contenu = f.read()
```

> [!warning] Un fichier texte sans `encoding` explicite est un bug portable qui ne se voit qu'ailleurs
> Omettre `encoding` fait utiliser l'encodage par défaut du système d'exploitation — généralement UTF-8 sur Linux/macOS, pas toujours sur Windows. Du code testé et fonctionnel sur une machine peut lever `UnicodeDecodeError` sur une autre, pour un fichier strictement identique. Toujours préciser `encoding="utf-8"` (ou l'encodage réellement attendu) sur un fichier texte.

## Mode binaire — quand `str` ne convient pas

```python
with open("image.png", mode="rb") as f:
    donnees = f.read()   # bytes, pas str — aucun encoding à préciser
```

Le mode binaire (`"rb"`/`"wb"`) ne passe jamais par un décodage de texte — nécessaire pour tout fichier qui n'est pas du texte (images, archives, exécutables) ou quand les octets exacts doivent être préservés sans interprétation.

## Prérequis & suite

- [[Stdlib Pratique — Index des fiches]] ← retour à l'index du module
- [[Bases Python 11 — Gestionnaires de contexte (context managers)]] ← prérequis : le protocole `with` sous-jacent
- [[Stdlib Pratique 02 — Pathlib, chemins orientés objet]] ← suite : manipuler les chemins avant d'ouvrir un fichier

Sources : [Manipuler des fichiers en Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/fichiers/)
