#dev #regex #quantificateurs #backreferences

## Quantificateurs gourmands et paresseux

Par défaut, `*`, `+`, `?` et `{n,m}` sont **gourmands** : ils prennent le plus de caractères possible, puis reculent seulement si la suite du motif échoue. Ajouter `?` après un quantificateur le rend **paresseux** : il prend le moins de caractères possible.

```
texte  : <b>gras</b> et <b>encore</b>

<.+>   → <b>gras</b> et <b>encore</b>     (gourmand : du premier < au dernier >)
<.+?>  → <b>   puis   </b>   puis ...       (paresseux : s'arrête au premier >)
```

| Gourmand | Paresseux | Effet du paresseux |
|---|---|---|
| `*` | `*?` | Zéro ou plus, le moins possible |
| `+` | `+?` | Un ou plus, le moins possible |
| `?` | `??` | Zéro ou un, zéro de préférence |
| `{n,m}` | `{n,m}?` | Entre n et m, n de préférence |

> [!tip] Une classe négative est souvent plus claire qu'un paresseux
> `<[^>]+>` (« un `<`, puis tout sauf `>`, puis `>` ») exprime directement l'intention et ne dépend pas du recul du moteur. C'est souvent plus lisible et plus rapide que `<.+?>`.

> [!warning] `grep -E` et `sed -E` ne connaissent pas les paresseux
> Les quantificateurs paresseux viennent de Perl/PCRE. En ERE POSIX ([[Regex 02 — grep, sed et awk en Bash]]), `.*?` n'a pas ce sens : utiliser une classe négative, ou `grep -P` (syntaxe PCRE, disponible avec GNU grep).

## Ancres et frontières de mot

Les ancres ne correspondent à aucun caractère : elles testent une **position**.

| Ancre | Position |
|---|---|
| `^` | Début de la chaîne (ou de chaque ligne en mode multiligne) |
| `$` | Fin de la chaîne (ou de chaque ligne en mode multiligne) |
| `\b` | Frontière de mot : entre un caractère `\w` et un caractère non-`\w` (ou le bord) |
| `\B` | Toute position qui n'est pas une frontière de mot |

```
motif : \bchat\b
"le chat dort"     → correspond
"un chaton"        → ne correspond pas (chat est suivi de "o", une lettre)
"achat"            → ne correspond pas (précédé de "a")
```

`\b` évite de trouver un mot à l'intérieur d'un autre, le cas classique où une recherche de `chat` renvoie aussi `chaton` et `achat`.

## Références arrière

Un groupe capturant ([[Regex 01 — Syntaxe et métacaractères]]) peut être réutilisé plus loin dans le même motif avec `\1`, `\2`... : la référence correspond au **même texte** que celui capturé par le groupe, pas au même motif.

```
motif : \b(\w+)\s+\1\b
"c'est est une erreur"   → correspond à "est est" (mot répété)
```

```bash
# Dans sed, les références servent surtout dans le remplacement
sed -E 's/([0-9]{2})\/([0-9]{2})\/([0-9]{4})/\3-\2-\1/' dates.txt
# 25/12/2026 → 2026-12-25
```

> [!example] Repérer des balises ouvrantes et fermantes assorties
> `<(\w+)>.*?</\1>` correspond à `<b>texte</b>` mais pas à `<b>texte</i>` : `\1` exige que la balise fermante reprenne exactement le nom capturé à l'ouverture.

## Prérequis & suite

- [[Regex — Index des fiches]] ← retour à l'index du module
- [[Regex 03 — Le module re en Python]] ← fiche précédente du module
- [[Regex 01 — Syntaxe et métacaractères]] ← prérequis : quantificateurs et groupes capturants
- [[Regex 05 — Python avancé (groupes nommés, finditer, verbose)]] ← suite : ces notions appliquées avec le module `re`
