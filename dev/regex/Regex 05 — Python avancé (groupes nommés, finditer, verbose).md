#dev #regex #python

## Chaînes brutes — toujours `r"..."`

```python
re.search("\bchat\b", texte)    # ❌ "\b" est le caractère retour arrière (backspace) pour Python
re.search(r"\bchat\b", texte)   # ✅ la regex reçoit bien \b (frontière de mot)
```

Python interprète les séquences d'échappement d'une chaîne normale avant que le module `re` ne la voie. Le préfixe `r` désactive cette interprétation : la regex reçoit les antislashs tels qu'écrits.

## Groupes nommés

```python
import re

motif = re.compile(r"(?P<jour>\d{2})/(?P<mois>\d{2})/(?P<annee>\d{4})")
m = motif.search("Livraison prévue le 25/12/2026.")

m.group("annee")     # '2026'
m.groupdict()        # {'jour': '25', 'mois': '12', 'annee': '2026'}
```

`(?P<nom>...)` donne un nom à un groupe ([[Regex 03 — Le module re en Python]] ne montrait que les numéros). Le code qui lit le résultat ne dépend plus de la position du groupe : ajouter un groupe en tête du motif ne décale plus tous les `group(1)`, `group(2)`.

## `finditer`, `fullmatch`, `split`

| Fonction | Retourne | Usage |
|---|---|---|
| `re.finditer(p, t)` | Un itérateur d'objets `Match` | Parcourir toutes les correspondances avec leurs groupes et positions |
| `re.fullmatch(p, t)` | `Match` ou `None` | Valider que **toute** la chaîne correspond, sans écrire `^...$` |
| `re.split(p, t)` | Une liste | Découper sur un séparateur variable |

```python
for m in re.finditer(r"(?P<cle>\w+)=(?P<val>\w+)", "a=1 b=2 c=3"):
    print(m.group("cle"), m.group("val"), m.span())

re.fullmatch(r"\d{5}", "75001")     # ✅ Match
re.fullmatch(r"\d{5}", "75001-A")   # ❌ None

re.split(r"[,;\s]+", "a, b;c  d")   # ['a', 'b', 'c', 'd']
```

> [!tip] `finditer` plutôt que `findall` dès qu'il y a des groupes
> Avec plusieurs groupes, `findall` renvoie des tuples sans nom ni position. `finditer` renvoie des objets `Match` complets, et produit les résultats un par un (voir [[Générateurs 01 — Itérables & protocole itérateur]]), sans construire toute la liste en mémoire.

## `re.sub` avec une fonction

```python
def en_majuscules(m):
    return m.group(0).upper()

re.sub(r"\b[a-z]{2,3}\b", en_majuscules, "le chat et le chien")
# 'LE chat ET LE chien'

re.sub(r"(?P<j>\d{2})/(?P<m>\d{2})/(?P<a>\d{4})", r"\g<a>-\g<m>-\g<j>", "25/12/2026")
# '2026-12-25'
```

Le remplacement peut être une fonction qui reçoit chaque `Match` et renvoie le texte de substitution : utile quand le remplacement dépend de la valeur trouvée (conversion, calcul, table de correspondance). `\g<nom>` fait référence à un groupe nommé dans une chaîne de remplacement.

## `re.VERBOSE` — rendre une regex lisible

```python
IP = re.compile(r"""
    ^
    (?P<a>\d{1,3}) \.     # premier octet
    (?P<b>\d{1,3}) \.     # deuxième octet
    (?P<c>\d{1,3}) \.     # troisième octet
    (?P<d>\d{1,3})        # quatrième octet
    $
""", re.VERBOSE)
```

Avec `re.VERBOSE` (ou `re.X`), les espaces et les retours à la ligne du motif sont ignorés et `#` introduit un commentaire. Une regex longue peut ainsi être découpée et commentée ligne par ligne plutôt que tenir sur une seule ligne illisible.

> [!warning] Un espace littéral doit être échappé en mode verbose
> Puisque les espaces sont ignorés, un espace qui doit réellement correspondre s'écrit `\ ` ou `[ ]`, ou plus simplement `\s`.

## Prérequis & suite

- [[Regex — Index des fiches]] ← retour à l'index du module
- [[Regex 04 — Gourmand vs paresseux, frontières & références arrière]] ← fiche précédente du module
- [[Regex 03 — Le module re en Python]] ← prérequis : fonctions de base du module `re`
- [[Python — Home]] ← domaine Python plus large
