#math #equations-polynomiales #discriminant

## Équation du second degré

Une équation réduite de degré 2 s'écrit sous la forme canonique :

```
a·X² + b·X + c = 0      (a ≠ 0)
```

Résoudre revient à trouver les valeurs de `X` qui l'annulent — géométriquement, les points où la parabole `y = a·X² + b·X + c` croise l'axe des abscisses.

## Le discriminant

Le **discriminant** `Δ` (delta) condense tout ce qu'il faut savoir sur le nombre et la nature des solutions, avant même de les calculer :

```
Δ = b² − 4ac
```

| Signe de Δ | Nombre de racines réelles | Formule |
|---|---|---|
| Δ > 0 | 2 racines réelles distinctes | `X = (−b ± √Δ) / 2a` |
| Δ = 0 | 1 racine réelle (double) | `X = −b / 2a` |
| Δ < 0 | 0 racine réelle — 2 racines complexes conjuguées | `X = (−b ± i√(−Δ)) / 2a` |

> [!tip] Δ = 0 n'est pas "pas de solution"
> C'est une racine **double** : la parabole touche l'axe des abscisses en un seul point tangent, elle ne le traverse pas. Il existe bien une solution, comptée deux fois.

## Racines complexes (Δ < 0)

Quand `Δ < 0`, il n'existe aucun réel dont le carré vaut `Δ`. On introduit `i`, tel que `i² = −1`, pour écrire une racine carrée de ce nombre négatif :

```
√Δ = √(−1 · |Δ|) = i·√|Δ|
```

Les deux solutions sont alors complexes conjuguées (même partie réelle, parties imaginaires opposées) :

```
X = −b/2a ± i·√|Δ|/2a
```

> [!warning] Ne pas confondre "pas de racine réelle" et "pas de racine"
> Une équation à `Δ < 0` a toujours deux solutions — simplement, elles ne sont pas des nombres réels. Un programme qui s'arrête à "pas de solution" dès que `Δ < 0` est incomplet : il ignore le plan complexe.

## Vérifier une racine

Une racine trouvée doit annuler l'équation de départ une fois substituée — c'est la seule vérification fiable, indépendante de la formule utilisée pour l'obtenir :

```
a·X² + b·X + c = 0 ?
```

> [!tip] Erreur de calcul la plus fréquente
> Oublier le `4ac` ou se tromper de signe dans `b² − 4ac` — toujours recalculer `Δ` séparément avant de l'injecter dans la formule des racines, plutôt que de tout faire en une seule ligne.

## Prérequis & suite

- [[Équations polynomiales — Index des fiches]] ← retour à l'index du module
- [[Équations polynomiales 01 — Forme réduite & degré d'une équation polynomiale]] ← prérequis (forme réduite, détermination du degré)
- [[Math — Home]] ← retour à l'accueil du domaine
- [[Manques]] → équations de degré ≥ 3 (résolution par factorisation), nombres complexes (arithmétique générale) — non couverts
