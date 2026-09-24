#algo #bruit-procedural #perlin #génération-procédurale

## Le problème : du hasard qui reste cohérent

Un nombre aléatoire classique (`random.random()`) ne dit rien sur son voisin — deux appels successifs peuvent donner n'importe quoi, sans aucun rapport entre eux (« bruit blanc »). Pour générer un terrain, un nuage ou une texture qui a l'air naturel, il faut l'inverse : une valeur qui varie **doucement** d'un point à l'autre, tout en restant imprévisible à grande échelle — c'est le **bruit cohérent** (*coherent noise*).

```
Bruit blanc (aléatoire pur)      Bruit de Perlin (cohérent)
█░█░░█░█████░░█░██░░█░█          ▁▂▃▅▆▇█▇▆▅▃▂▁▁▂▃▄▅▆▇█▇▆
(valeurs sans rapport            (valeurs voisines proches,
 entre voisins)                   transition lisse)
```

Le **bruit de Perlin**, inventé par Ken Perlin en 1983 (pour les effets visuels du film *Tron*), est l'algorithme de référence pour produire ce type de bruit — à la base de la génération procédurale de terrains, textures (marbre, bois, nuages), et de mouvements naturels en animation.

## Le principe — une grille de gradients

Contrairement à une interpolation naïve entre des **valeurs** aléatoires à chaque nœud d'une grille (ce qui produirait des motifs trop réguliers), Perlin place un **vecteur gradient** aléatoire à chaque nœud, et calcule l'influence de chaque nœud sur un point interne via un produit scalaire.

```
     G00 ●───────────● G10
         │           │
         │     P     │      P = point à évaluer
         │           │      Gxx = vecteur gradient au coin (x,y)
     G01 ●───────────● G11
```

## Les quatre étapes de l'algorithme (2D)

### 1. Assigner un gradient pseudo-aléatoire à chaque coin de la grille

```python
import math

GRADIENTS = [(1, 1), (-1, 1), (1, -1), (-1, -1)]   # quatre directions possibles, simplifié

def gradient_pour(ix, iy, table_permutation):
    index = table_permutation[(ix + table_permutation[iy % 256]) % 256]
    return GRADIENTS[index % len(GRADIENTS)]
```

> [!info] Une table de permutation plutôt qu'un vrai tirage aléatoire
> Le gradient d'un coin doit être **déterministe** (le même appel à `(ix, iy)` doit toujours renvoyer le même vecteur) sans avoir à stocker une grille infinie en mémoire — une table de permutation fixe (256 valeurs mélangées une fois pour toutes, dans l'implémentation originale de Perlin) sert de fonction de hachage grossière pour transformer des coordonnées entières en indice pseudo-aléatoire stable. Le principe rejoint celui de [[STL Conteneurs 08 — Combiner des hachages (hash_combine)]] : produire une valeur bien répartie et reproductible à partir d'une entrée structurée.

### 2. Calculer le produit scalaire à chaque coin

```python
def produit_scalaire(ix, iy, x, y, table_permutation):
    gx, gy = gradient_pour(ix, iy, table_permutation)
    dx, dy = x - ix, y - iy          # vecteur du coin vers le point P
    return dx * gx + dy * gy          # produit scalaire — voir Math, algèbre linéaire
```

Le produit scalaire mesure à quel point le point `P` est « aligné » avec le gradient du coin — c'est ce qui donne au bruit sa texture organique plutôt qu'un simple dégradé.

### 3. Lisser la transition — la fonction de fade

```python
def fade(t):
    return 6 * t**5 - 15 * t**4 + 10 * t**3   # dérivée nulle en 0 et en 1
```

> [!warning] Une interpolation linéaire produit des artefacts visibles
> Sans cette courbe de lissage, interpoler linéairement entre les coins ferait apparaître les limites de la grille sous forme de lignes ou de plis visibles dans le résultat final. La fonction *fade* (quintique, raffinée par Perlin lui-même en 2002 par rapport à sa version cubique d'origine) a une dérivée nulle à ses deux extrémités — les transitions d'une cellule de grille à l'autre deviennent parfaitement lisses, sans rupture de pente perceptible.

### 4. Interpoler les quatre coins

```python
def lerp(a, b, t):
    return a + t * (b - a)

def bruit_perlin_2d(x, y, table_permutation):
    ix, iy = int(x), int(y)
    fx, fy = x - ix, y - iy             # position fractionnaire dans la cellule

    n00 = produit_scalaire(ix,     iy,     x, y, table_permutation)
    n10 = produit_scalaire(ix + 1, iy,     x, y, table_permutation)
    n01 = produit_scalaire(ix,     iy + 1, x, y, table_permutation)
    n11 = produit_scalaire(ix + 1, iy + 1, x, y, table_permutation)

    u, v = fade(fx), fade(fy)

    haut = lerp(n00, n10, u)
    bas  = lerp(n01, n11, u)
    return lerp(haut, bas, v)            # valeur finale, typiquement dans [-1, 1]
```

## Une propriété à connaître : zéro aux coordonnées entières

```python
bruit_perlin_2d(3.0, 5.0, table)   # toujours 0.0
```

> [!info] Le vecteur distance est nul pile sur un nœud de la grille
> À une coordonnée entière exacte, le point `P` coïncide avec un nœud de la grille — le vecteur distance `(dx, dy)` de ce nœud vers `P` est `(0, 0)`, donc son produit scalaire avec n'importe quel gradient vaut 0. Ce n'est pas un bug : c'est une conséquence directe de la formule, qui explique pourquoi le bruit de Perlin brut « pulse » légèrement à intervalles réguliers si on l'échantillonne exactement sur la grille.

## Empiler des octaves — le bruit fractal (fBm)

```python
def bruit_fractal(x, y, table, octaves=4, persistance=0.5):
    total, amplitude, frequence, max_valeur = 0, 1, 1, 0
    for _ in range(octaves):
        total += bruit_perlin_2d(x * frequence, y * frequence, table) * amplitude
        max_valeur += amplitude
        amplitude *= persistance    # chaque octave pèse moins que la précédente
        frequence *= 2               # chaque octave capture un détail plus fin
    return total / max_valeur         # normalisé dans [-1, 1]
```

> [!tip] Additionner plusieurs échelles pour plus de réalisme
> Une seule couche de bruit de Perlin donne des collines lisses et uniformes — peu convaincant pour un terrain naturel. Superposer plusieurs **octaves** (chacune à fréquence doublée et amplitude réduite via la `persistance`) ajoute des détails de plus en plus fins par-dessus la forme générale, produisant l'aspect accidenté typique des terrains procéduraux de jeux vidéo — c'est la technique du *fractal Brownian motion* (fBm).

## Alternatives et évolutions

| Technique | Différence avec Perlin |
|---|---|
| **Simplex noise** | Créé par Perlin lui-même (2001) pour corriger les artefacts directionnels de la grille carrée et mieux passer à l'échelle en haute dimension ; longtemps sous brevet, aujourd'hui dans le domaine public |
| **Value noise** | Interpole directement des valeurs aléatoires aux nœuds (pas des gradients) — plus simple à implémenter, mais visuellement plus « bloc » |
| **Worley noise (cellulaire)** | Calcule la distance au point aléatoire le plus proche plutôt qu'un gradient — produit des motifs organiques (cellules, pierre, peau) très différents de Perlin |

## Prérequis & suite

- [[Bruit Procédural — Index des fiches]] ← retour à l'index du module
- [[Math — Home]] ← prérequis : produit scalaire, vecteurs (algèbre linéaire)
- [[SD 08 — Table de hachage (Hash Map)]] ← prérequis conceptuel : la table de permutation joue un rôle de fonction de hachage
- [[Algo — Home]] ← retour module Algo
