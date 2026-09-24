#python #bases #chaînes #strings

## Les chaînes sont immuables : chaque méthode renvoie une nouvelle chaîne

```python
mot = "python"
majuscule = mot.upper()

print(mot)        # 'python' — inchangée
print(majuscule)  # 'PYTHON' — nouvelle chaîne
```

Aucune méthode de chaîne ne modifie l'originale — il faut réassigner (`mot = mot.upper()`) ou stocker le résultat. Une méthode appelée sans récupérer son retour ne fait rien d'utile. Voir [[Bases Python 01 — Variables & types primitifs]] pour l'indexation et le slicing de base sur les chaînes.

## Changer la casse

```python
"python".upper()          # 'PYTHON'
"PYTHON".lower()          # 'python'
"bonjour".capitalize()    # 'Bonjour' — première lettre du texte
"jean dupont".title()     # 'Jean Dupont' — première lettre de chaque mot
```

> [!tip] Comparaison insensible à la casse
> ```python
> reponse = "OUI"
> if reponse.lower() == "oui":
>     print("Confirmé")
> ```

## Nettoyer avec strip, lstrip, rstrip

```python
" Bonjour le Monde ".strip()   # 'Bonjour le Monde' — espaces des deux côtés
" texte".lstrip()               # 'texte' — gauche seulement
"texte ".rstrip()               # 'texte' — droite seulement
```

Indispensable pour nettoyer une saisie utilisateur ou une ligne lue dans un fichier.

## Rechercher et tester

```python
"Py" in "Python"              # True — simple présence
"rapport.pdf".endswith(".pdf")  # True — parfait pour filtrer des extensions
"http://x".startswith("http")   # True
"abcabc".find("c")              # 2 — position, ou -1 si absent
"abcabc".count("a")             # 2 — nombre d'occurrences
```

> [!info] `find` vs `index`
> Les deux cherchent une position, mais `find` renvoie `-1` si le motif est absent, tandis que `index` lève `ValueError`. Utiliser `find` quand l'absence est un cas normal à gérer, `index` quand l'absence est une erreur de programmation.

## Remplacer avec replace

```python
"chat chat".replace("chat", "chien")   # 'chien chien' — toutes les occurrences
"a a a".replace("a", "b", 2)           # 'b b a' — limité aux 2 premières
```

> [!info] Remplacer par motif plutôt que par texte exact
> `replace()` ne connaît que le texte exact. Pour remplacer selon un motif (une famille de textes plutôt qu'une chaîne précise), passer aux expressions régulières avec `re.sub` — voir [[Regex 03 — Le module re en Python]].

## Découper et assembler : split et join

```python
"2026-07-02".split("-")           # ['2026', '07', '02']
"Python est génial".split()       # ['Python', 'est', 'génial'] — sur les espaces, multiples ignorés
"ligne1\nligne2\nligne3".splitlines()  # ['ligne1', 'ligne2', 'ligne3'] — tous types de retours à la ligne

"-".join(["2026", "07", "02"])    # '2026-07-02' — join s'appelle sur le séparateur
```

> [!warning] `join` n'assemble que des chaînes
> `", ".join([1, 2, 3])` lève `TypeError` — convertir d'abord chaque élément :
> ```python
> ", ".join(str(n) for n in [1, 2, 3])   # '1, 2, 3'
> ```

## Tester le contenu d'une chaîne

```python
"42".isdigit()      # True — que des chiffres
"abc".isalpha()     # True — que des lettres
"abc123".isalnum()  # True — lettres ou chiffres
" ".isspace()       # True — que des espaces
```

Utile pour valider une saisie avant de la convertir (`"42".isdigit()` avant `int("42")`, par exemple).

## Retirer un préfixe ou un suffixe : le piège de strip()

```python
"template.py".strip("template")   # '.py' → surprise !
```

> [!warning] `strip(x)` retire des **caractères**, pas une sous-chaîne
> On croit souvent que `strip("motif")` retire le mot `"motif"`. En réalité, `strip` retire chaque caractère de l'ensemble fourni, un par un, depuis les deux bords — ici `t`, `e`, `m`, `p`, `l`, `a` disparaissent tant qu'ils apparaissent en bordure, ce qui ronge bien plus que prévu. `strip` ne sait pas ce qu'est un "mot" : il ne voit qu'un ensemble de caractères à éliminer.

Pour retirer un préfixe ou un suffixe **exact**, Python 3.9 a introduit `removeprefix`/`removesuffix`, qui traitent la chaîne entière plutôt que caractère par caractère :

```python
"img_photo.png".removeprefix("img_")   # 'photo.png'
"rapport.pdf".removesuffix(".pdf")     # 'rapport'
```

> [!tip] `strip` pour les espaces, `removeprefix`/`removesuffix` pour un mot
> Retenir la distinction évite le piège : `strip` sert à nettoyer des espaces ou un jeu de caractères aux bords ; `removeprefix`/`removesuffix` retirent un texte exact au début ou à la fin. Confondre les deux produit un résultat qui a l'air correct au premier coup d'œil, mais qui est faux.

## Aligner et remplir

```python
"42".zfill(5)        # '00042' — zéros à gauche
"gauche".ljust(10)   # 'gauche    ' — complété à droite
"droite".rjust(10)   # '    droite' — complété à gauche
```

Utile pour produire des sorties alignées (tableaux, identifiants) sans passer par le formatage f-string.

## Pour aller plus loin

Le slicing des chaînes (`s[1:4]`, `s[::-1]`) est couvert dans [[Bases Python 02 — Listes & tuples]], qui présente la même mécanique pour toutes les séquences Python. Pour le formatage (f-strings), voir [[Bases Python 01 — Variables & types primitifs]]. Pour rechercher/remplacer selon un motif plutôt qu'un texte exact, voir [[Regex — Index des fiches]].

Sources : [Manipuler les chaînes de caractères — Stéphane Robert](https://blog.stephane-robert.info/docs/developper/programmation/python/chaines/)
