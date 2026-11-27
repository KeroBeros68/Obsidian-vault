#math #probabilites #mise-a-l-echelle #preprocessing #ml

## Pourquoi remettre les variables à l'échelle

Beaucoup d'algorithmes comparent des variables entre elles sans savoir qu'elles n'ont pas la même unité ni la même amplitude : une distance euclidienne (k-means, KNN) entre un "âge" (0-100) et un "salaire" (0-100 000) sera dominée presque entièrement par le salaire, qui écrase l'âge dans le calcul simplement parce que ses valeurs sont plus grandes — pas parce qu'il est plus important.

```
sans mise à l'échelle :  distance(âge, salaire) ≈ domine par salaire (grandes valeurs)
avec mise à l'échelle :   distance(âge, salaire) ≈ les deux variables pèsent comparablement
```

> [!info] Concerné : distance, gradient, régularisation
> Algorithmes basés sur une distance (k-means, KNN, SVM), sur une descente de gradient (régression, réseaux de neurones — convergence plus rapide et plus stable à échelle comparable), ou sur une pénalité de régularisation (Ridge, Lasso — qui pénalise les coefficients sans distinction d'échelle). Les arbres de décision et forêts aléatoires, à l'inverse, sont insensibles à l'échelle — ils comparent une variable à elle-même via des seuils, jamais deux variables entre elles directement.

## Min-max : ramener dans un intervalle fixe

```
x' = (x − min) / (max − min)
```

```
x = min  →  x' = 0
x = max  →  x' = 1
```

Une transformation linéaire : chaque valeur garde exactement sa position relative, l'intervalle entier est juste rétréci et décalé pour tenir dans `[0, 1]`.

> [!warning] Très sensible aux outliers
> `min` et `max` sont par construction les deux valeurs les plus extrêmes du jeu de données. Un seul outlier (une erreur de saisie à 1 000 000 au lieu de 100) déplace `max`, et toutes les "vraies" valeurs se retrouvent compressées dans un tout petit coin de l'intervalle `[0, 1]` — voir [[Probabilites 01 — Statistiques descriptives]] pour la même fragilité déjà observée sur la moyenne.

## Standardisation (z-score) : recentrer sur une moyenne de 0

```
x' = (x − μ) / σ
```

Même formule que la standardisation d'une variable normale en `N(0, 1)` vue en [[Probabilites 04 — Distributions continues]] — ici appliquée à n'importe quelle variable, normale ou non, pour la seule mise à l'échelle (sans supposer une forme de distribution particulière).

```
x = μ      →  x' = 0
x = μ + σ  →  x' = 1
```

Pas de borne fixe : le résultat peut dépasser ±3 selon la distribution, mais reste rarement très éloigné de 0 pour des données raisonnablement regroupées.

> [!info] Moins fragile face aux outliers, pas insensible
> La moyenne et l'écart-type sont eux aussi affectés par un outlier (voir [[Probabilites 01 — Statistiques descriptives]]), mais plus modérément que `min`/`max`, qui SONT littéralement les valeurs extrêmes. Un outlier décale un peu la moyenne et gonfle un peu l'écart-type — il n'écrase pas le reste des données dans un coin de l'intervalle.

## Comparatif

| | Min-max | Standardisation |
|---|---|---|
| Formule | `(x − min) / (max − min)` | `(x − μ) / σ` |
| Résultat | Toujours dans `[0, 1]` | Centré sur 0, non borné |
| Sensibilité aux outliers | Forte | Modérée |
| Choix par défaut en ML classique | Non | Oui, en général (SVM, régression, PCA) |
| Cas où préférer l'autre | Réseaux de neurones, KNN, pixels d'image | — |

## Le piège du data leakage

```python
# ❌ calculer min/max (ou μ/σ) sur TOUT le jeu de données avant de séparer train/test
scaler.fit(X)
X_train, X_test = train_test_split(X, ...)

# ✅ calculer UNIQUEMENT sur l'entraînement, appliquer ensuite au test
X_train, X_test = train_test_split(X, ...)
scaler.fit(X_train)            # min/max ou μ/σ appris seulement sur train
X_train_scaled = scaler.transform(X_train)
X_test_scaled  = scaler.transform(X_test)   # mêmes paramètres appliqués, jamais recalculés
```

> [!warning] Les statistiques du test ne doivent jamais influencer l'entraînement
> Calculer `min`/`max` ou `μ`/`σ` sur l'ensemble complet (train + test) laisse filtrer de l'information sur le test dans les données d'entraînement — le modèle est alors évalué dans des conditions plus favorables qu'en production, où les données futures sont par définition inconnues au moment de l'entraînement. Toujours apprendre les paramètres de mise à l'échelle sur le train seul, puis les réappliquer tels quels au test. Voir [[Pandas 10 — Préparation ML]] pour l'implémentation `scikit-learn` (`StandardScaler`, `MinMaxScaler`).

## Cas particuliers

> [!tip] Une alternative robuste existe : le scaling par médiane/IQR
> Pour des données avec beaucoup d'outliers qu'on ne veut ni supprimer ni laisser dominer, une mise à l'échelle basée sur la médiane et l'IQR (voir [[Probabilites 01 — Statistiques descriptives]]) plutôt que la moyenne/écart-type reste robuste par construction — correspond à `RobustScaler` dans `scikit-learn`, non détaillé ici.

## Prérequis & suite

- [[Probabilites — Index des fiches]] ← retour à l'index du module
- [[Probabilites 01 — Statistiques descriptives]] ← prérequis (moyenne, écart-type, sensibilité aux outliers)
- [[Probabilites 04 — Distributions continues]] ← prérequis (standardisation `N(0,1)`, cas particulier de cette fiche)
- [[Pandas 10 — Préparation ML]] ← application pratique (`StandardScaler`, `MinMaxScaler`)
