#python #bases #chaînes #fstrings #formatage

## f-strings : variables, expressions, appels de fonction

Voir [[Bases Python 01 — Variables & types primitifs]] pour la syntaxe de base (`f"..."`). Une f-string accepte n'importe quelle expression Python entre accolades, pas seulement une variable :

```python
largeur, hauteur = 5, 10
f"L'aire est {largeur * hauteur}"   # "L'aire est 50" — expression évaluée directement

nom = "Alice"
f"Bonjour {nom.upper()}"            # "Bonjour ALICE" — appel de méthode dans les accolades
```

## Déboguer avec `{variable=}`

Depuis Python 3.8, ajouter `=` après une expression affiche à la fois son nom et sa valeur — un raccourci de débogage qui évite un `print` manuel répétant le nom de la variable.

```python
prix = 123.456
print(f"{prix=}")       # prix=123.456
print(f"{prix=:.2f}")   # prix=123.46 — le format demandé s'applique après le "="
```

Deux conversions complètent l'affichage : `!r` applique `repr()` (utile pour voir les guillemets d'une chaîne), `!s` force `str()`.

```python
nom = "Alice"
f"{nom!r}"   # "'Alice'" — avec les guillemets, contrairement à f"{nom}"
```

## Format specs numériques

```python
pi = 3.14159
f"{pi:.2f}"              # "3.14" — 2 décimales

nombre = 1234567890
f"{nombre:,}"            # "1,234,567,890" — séparateur de milliers

numero = 42
f"{numero:04}"           # "0042" — zéros de remplissage sur 4 chiffres

proportion = 0.756
f"{proportion:.1%}"      # "75.6%" — multiplie par 100 et ajoute %
```

### Alignement et largeur minimale

```python
for i in range(1, 4):
    f"{i:>10}"    # aligné à droite dans un espace de 10 caractères
    f"{i:<10}"    # aligné à gauche
    f"{i:^10}"    # centré
```

Utile pour générer des tableaux ou rapports en texte brut où les colonnes doivent s'aligner.

> [!info] Formater une date directement dans une f-string
> Un objet `datetime` accepte un spécificateur `strftime` après les deux-points : `f"{maintenant:%d/%m/%Y %H:%M:%S}"`. Le module `datetime` lui-même (création, arithmétique, fuseaux horaires) n'est pas encore couvert dans ce vault, voir [[Manques]].

## Piège : une f-string est évaluée immédiatement, jamais différée

```python
nom = "Alice"
gabarit = f"Bonjour {nom}"
nom = "Bob"
print(gabarit)   # "Bonjour Alice" — toujours l'ancienne valeur !
```

> [!warning] Contrairement à `.format()` ou `%`, une f-string ne se réévalue jamais
> La valeur est insérée au moment de la création de la chaîne, pas au moment de son utilisation. Si le texte doit être réutilisé avec des valeurs différentes (un gabarit de message, une traduction), une f-string ne convient pas : il faut soit une fonction qui reconstruit la chaîne, soit `.format()` sur un gabarit stocké, soit une t-string (voir plus bas) pour Python 3.14+.

## Échapper des accolades littérales

```python
f"Voici une accolade {{}}"   # "Voici une accolade {}" — accolades doublées pour les afficher
```

Sans le doublement, Python tente d'évaluer le contenu entre accolades comme une expression — utile à garder en tête en générant du JSON ou un fichier de configuration à accolades depuis une f-string.

## PEP 701 (Python 3.12) : des f-strings plus souples

Jusqu'à Python 3.11, il était impossible de réutiliser à l'intérieur d'une f-string le même type de guillemets que ceux qui la délimitent. Depuis Python 3.12 :

```python
data = {"ville": "Lyon"}
f"Ville : {data["ville"]}"   # valide depuis 3.12 — même guillemets doubles imbriqués
```

> [!warning] Sur du code visant des versions antérieures à 3.12
> Garder l'ancienne prudence : alterner guillemets simples et doubles (`f"Ville : {data['ville']}"`) pour rester compatible.

## t-strings (Python 3.14) : formatage différé et sûr

La limite structurelle des f-strings est qu'elles produisent immédiatement une `str` — impossible de traiter les valeurs avant qu'elles ne soient fusionnées dans le texte. Les **t-strings** (template strings, PEP 750) répondent à ce besoin : préfixées par `t`, elles produisent non pas une chaîne, mais un objet `Template` dont on peut inspecter séparément les parties statiques et les interpolations.

```python
from string.templatelib import Interpolation

nom = "Alice"
gabarit = t"Bonjour {nom}"
type(gabarit)   # <class 'string.templatelib.Template'> — pas str !
```

Cette séparation permet un traitement — par exemple un échappement contextuel — avant le rendu final :

```python
from html import escape
from string.templatelib import Interpolation

def rendre_html(gabarit):
    """Rend un Template en échappant chaque valeur interpolée, jamais le texte statique."""
    parties = []
    for element in gabarit:
        if isinstance(element, Interpolation):
            parties.append(escape(str(element.value)))   # valeur → échappée
        else:
            parties.append(element)                        # texte statique → tel quel
    return "".join(parties)

saisie = '<script>alert("xss")</script>'
print(rendre_html(t"<p>{saisie}</p>"))
# <p>&lt;script&gt;alert(&quot;xss&quot;)&lt;/script&gt;</p>
```

> [!tip] f-string ou t-string ?
> Pour afficher une valeur, la f-string reste le bon choix — simple et directe. La t-string vise les cas où les valeurs doivent être traitées avant le rendu : anti-injection (HTML, SQL), internationalisation, gabarits réutilisables. Elle demande Python 3.14+ et une fonction de rendu écrite à la main — ne pas l'utiliser là où une f-string suffit.

## Avant les f-strings : `.format()` et `%`

Du code plus ancien (ou visant Python < 3.6) utilise encore ces deux formes — les reconnaître suffit, pas besoin de les préférer pour du code neuf.

```python
"Je m'appelle {} et j'ai {} ans".format(nom, age)   # .format() — Python 2.7+
"Je m'appelle %s et j'ai %d ans" % (nom, age)        # opérateur % — historique, style C
```

| | `%` | `.format()` | f-string |
|---|---|---|---|
| Depuis | historique | Python 2.7 | Python 3.6 |
| Évaluation | à l'appel | à l'appel | immédiate, à la création |
| Lisibilité | faible sur les cas complexes | correcte | la meilleure — variable visible dans le texte |
| Réutilisable comme gabarit | ✅ | ✅ | ❌ (voir le piège plus haut) |

## Pour aller plus loin

Voir [[Bases Python 09 — Méthodes de chaînes]] pour les méthodes de manipulation de texte (`split`, `strip`, `replace`...), complémentaires du formatage.

Sources : [Formater des chaînes de caractères — Stéphane Robert](https://blog.stephane-robert.info/docs/developper/programmation/python/formatage-chaine/)
