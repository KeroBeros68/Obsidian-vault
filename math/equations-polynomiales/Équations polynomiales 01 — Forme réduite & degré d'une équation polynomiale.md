#math #equations-polynomiales #fondamentaux

## Équation polynomiale

Une équation polynomiale en une inconnue `X` est une égalité entre deux sommes de termes de la forme `a · X^i` (coefficient `a`, puissance entière `i ≥ 0`), par exemple :

```
5·X⁰ + 4·X¹ − 9,3·X² = 1·X⁰
```

Résoudre l'équation, c'est trouver les valeurs de `X` qui rendent l'égalité vraie.

## Forme réduite

Avant toute résolution, l'équation doit être **réduite** : tous les termes passent d'un côté (l'autre devient `0`), puis on regroupe les termes de même puissance.

```
5·X⁰ + 4·X¹ − 9,3·X² = 1·X⁰
→ (5 − 1)·X⁰ + 4·X¹ − 9,3·X² = 0
→ 4·X⁰ + 4·X¹ − 9,3·X² = 0
```

La forme réduite est unique (à l'ordre des termes près) : c'est elle qui sert de référence pour tout le reste — degré, discriminant, racines.

> [!tip] Toujours réduire avant de lire quoi que ce soit
> Le degré, le nombre de solutions attendues, la forme du discriminant... tout se lit sur la forme réduite, jamais sur l'équation telle qu'elle a été écrite au départ.

## Degré de l'équation

Le **degré** est la plus grande puissance `i` dont le coefficient est **non nul** dans la forme réduite.

| Forme réduite | Degré |
|---|---|
| `4·X⁰ + 4·X¹ − 9,3·X² = 0` | 2 |
| `3·X¹ + 2·X⁰ = 0` | 1 |
| `5·X⁰ = 0` | 0 |

> [!warning] Le degré peut chuter après réduction
> `3·X² + 2·X − 3·X² + 5 = 0` *a l'air* d'être degré 2 avant réduction. Une fois réduite (`2·X + 5 = 0`), elle est degré 1 : le terme en `X²` s'est annulé. Ne jamais annoncer un degré avant d'avoir réduit.

## Cas particuliers : degré 0 et 1

**Degré 0** — l'équation réduite est `a = 0` avec `a` une constante :
- si `a = 0` (l'équation réduite est `0 = 0`) : **tout réel** est solution,
- si `a ≠ 0` (ex. `5 = 0`) : **aucune solution**, l'équation est une contradiction.

**Degré 1 (équation affine)** — la forme réduite est `a·X + b = 0` avec `a ≠ 0` :

```
X = −b / a
```

Une unique solution. Si `a = 0`, l'équation n'est en réalité plus de degré 1 — elle retombe dans le cas du degré 0 ci-dessus.

> [!tip] Le degré 1 n'a jamais plusieurs solutions
> Une droite (`y = a·X + b`) ne croise l'axe des abscisses qu'une fois quand `a ≠ 0` — géométriquement, il ne peut pas y avoir deux solutions.

## Prérequis & suite

- [[Équations polynomiales — Index des fiches]] ← retour à l'index du module
- [[Équations polynomiales 02 — Équation du second degré, discriminant & racines]] ← suite logique (degré 2)
- [[Math — Home]] ← retour à l'accueil du domaine
