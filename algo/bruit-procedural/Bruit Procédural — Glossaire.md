#algo #bruit-procedural #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **bruit blanc** | Séquence de valeurs aléatoires sans corrélation entre voisins — deux points proches peuvent avoir des valeurs totalement différentes. |
| **bruit cohérent (coherent noise)** | Bruit dont les valeurs varient de façon continue et lisse d'un point à l'autre, tout en restant imprévisible à grande échelle. Le bruit de Perlin en est l'exemple de référence. |
| **bruit de gradient (gradient noise)** | Famille de bruits cohérents construits à partir de vecteurs gradients placés sur une grille, plutôt que de simples valeurs — catégorie à laquelle appartient le bruit de Perlin. |
| **bruit fractal / fBm (fractal Brownian motion)** | Somme pondérée de plusieurs octaves de bruit de Perlin, produisant un résultat naturellement accidenté (terrains, textures organiques). |
| **fonction de fade** | Courbe de lissage (quintique : `6t⁵ - 15t⁴ + 10t³`) appliquée avant l'interpolation, à dérivée nulle aux extrémités — élimine les artefacts visibles aux limites de la grille. |
| **fréquence** | Échelle spatiale du motif d'une octave — généralement doublée à chaque octave successive pour capturer un détail plus fin. |
| **interpolation linéaire (lerp)** | Calcul d'une valeur intermédiaire entre deux points connus, proportionnellement à une position `t` entre 0 et 1. |
| **octave** | Une couche de bruit à une fréquence et une amplitude données, empilée avec d'autres pour ajouter du détail. Voir [[Bruit Procédural 01 — Perlin Noise]]. |
| **persistance** | Facteur (souvent 0,5) par lequel l'amplitude de chaque octave successive est réduite. |
| **produit scalaire (dot product)** | Opération entre deux vecteurs mesurant leur alignement ; utilisée pour évaluer l'influence d'un gradient sur un point. Voir [[Math — Home]]. |
| **Simplex noise** | Variante du bruit de gradient créée par Perlin lui-même (2001), basée sur une grille simplexe plutôt que carrée — corrige les artefacts directionnels et passe mieux à l'échelle en haute dimension. |
| **table de permutation** | Table fixe (256 valeurs mélangées une fois) servant de fonction de hachage grossière pour transformer des coordonnées entières en indice pseudo-aléatoire stable et reproductible. Voir [[STL Conteneurs 08 — Combiner des hachages (hash_combine)]] pour le même principe appliqué au hachage de structures. |
| **Value noise** | Bruit de gradient simplifié qui interpole directement des valeurs aléatoires aux nœuds, sans vecteur gradient — plus simple, visuellement plus « bloc ». |
| **vecteur gradient** | Vecteur pseudo-aléatoire assigné à chaque nœud de la grille, utilisé pour calculer l'influence de ce nœud sur un point interne via un produit scalaire. |
| **Worley noise (bruit cellulaire)** | Bruit basé sur la distance au point aléatoire le plus proche plutôt que sur un gradient — produit des motifs organiques (cellules, pierre, peau). |
