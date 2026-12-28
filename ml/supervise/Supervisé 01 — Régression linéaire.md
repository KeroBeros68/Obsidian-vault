#ml #supervise #regression #scikit-learn

## Le principe — trouver la droite qui résume la relation

```
y = a·x + b
```

- `a` : la pente — de combien `y` varie quand `x` augmente d'une unité
- `b` : l'ordonnée à l'origine — la valeur de `y` quand `x = 0`

**Entraîner** une régression linéaire, c'est apprendre les valeurs de `a` et `b` qui minimisent l'erreur sur des données déjà connues. C'est de l'apprentissage **supervisé** (voir [[ML Fondamentaux 03 — Types d'apprentissage]]), avec une sortie **continue** plutôt qu'une catégorie — ce qui la distingue d'une classification.

**Exemple** : prédire la latence d'un service (`y`) à partir de sa charge (`x`), en s'appuyant sur des mesures passées.

## La droite des moindres carrés

```
résidu = valeur réelle − valeur prédite par la droite

La droite choisie est celle qui MINIMISE la somme des résidus AU CARRÉ.
```

> [!info] Pourquoi au carré
> Élever chaque résidu au carré empêche les erreurs positives et négatives de s'annuler entre elles dans la somme, et pénalise proportionnellement plus les grosses erreurs qu'une simple valeur absolue.

> [!warning] Corrélation n'est pas causalité
> La droite mesure une **association** statistique entre `x` et `y` — elle ne prouve en rien que `x` *cause* `y`. L'interprétation causale reste entièrement à la charge de qui lit le résultat, jamais garantie par le calcul lui-même.

## Entraîner avec scikit-learn

```python
from sklearn.datasets import make_regression
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score, mean_squared_error
import numpy as np

X, y = make_regression(n_samples=100, n_features=1, noise=15, random_state=2026)

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=2026)
# voir Pandas 10 — Préparation ML pour le détail de train_test_split

modele = LinearRegression()
modele.fit(X_train, y_train)

print("pente (a) :", modele.coef_[0])
print("ordonnée (b) :", modele.intercept_)

y_pred = modele.predict(X_test)
print("R² :", r2_score(y_test, y_pred))
print("RMSE :", np.sqrt(mean_squared_error(y_test, y_pred)))
```

> [!tip] `random_state` fixe le hasard — comme une graine de génération aléatoire
> `random_state=2026` garantit que `make_regression` et `train_test_split` produisent exactement les mêmes données à chaque exécution — même principe que la graine vue en [[Environnements 03 — Premier notebook Jupyter]] pour un graphique reproductible. Sans cette fixation, deux exécutions donneraient des coefficients légèrement différents, rendant impossible toute comparaison fiable.

> [!warning] Toujours évaluer sur `X_test`, jamais sur `X_train`
> Rappel de [[ML Fondamentaux — Pièges classiques]] : évaluer un modèle sur les données qui ont servi à l'entraîner mesure sa capacité à mémoriser, pas à généraliser. `y_pred` ci-dessus est calculé sur `X_test`, des données que le modèle n'a jamais vues pendant `fit()`.

## Évaluer un modèle de régression — R² et RMSE

> [!info] R² — part de variance expliquée
> `R²` vaut au maximum `1` (prédiction parfaite), `0` pour un modèle qui prédirait toujours la moyenne, et peut devenir **négatif** sur le jeu de test si le modèle fait pire que cette moyenne constante.

> [!info] RMSE — l'erreur typique, dans l'unité de la cible
> `RMSE` (racine de l'erreur quadratique moyenne) s'interprète directement dans l'unité de `y` — une RMSE de 15 sur une latence en millisecondes signifie une erreur typique d'environ 15 ms.

`R²` dit **combien** le modèle explique ; `RMSE` dit **de combien** il se trompe en moyenne — les deux se lisent ensemble, toujours sur le jeu de test.

> [!warning] Un R² élevé peut masquer une relation en réalité courbe
> La régression linéaire ne cherche qu'une droite — si la vraie relation entre `x` et `y` est courbe, `R²` peut rester trompeusement élevé tout en cachant un écart systématique. Le signal à vérifier : inspecter les résidus à la recherche d'une structure (une courbe, pas un nuage de points sans motif). Deux remèdes : transformer les variables (`x²`, `log(x)`) en gardant `LinearRegression`, ou basculer vers un modèle à arbres/forêts, moins contraint à une forme linéaire.

## Régression simple vs multiple

```python
# Simple — une seule variable explicative, une droite
y = a * x + b

# Multiple — plusieurs variables explicatives, un hyperplan
y = a1*x1 + a2*x2 + ... + an*xn + b
```

Le code `scikit-learn` est **identique** entre les deux cas — seul `X` change de forme (plusieurs colonnes au lieu d'une). La régression multiple est la forme la plus courante en pratique : une seule variable explicative suffit rarement à expliquer un phénomène réel.

## Cas d'usage

| Cas | Exemple |
|---|---|
| Prévision | Latence ou capacité à partir de la charge |
| Estimation de prix | Immobilier, véhicules d'occasion |
| Prévision commerciale | Ventes à partir du budget marketing, de la saison |
| Analyse d'impact | Effet mesuré d'un changement sur une métrique |
| Modèle de référence (baseline) | Point de comparaison avant d'essayer un modèle plus complexe |

## Prérequis & suite

- [[Supervisé — Index des fiches]] ← retour à l'index du module
- [[ML Fondamentaux 03 — Types d'apprentissage]] ← prérequis (apprentissage supervisé, régression vs classification)
- [[Pandas 10 — Préparation ML]] ← prérequis (`train_test_split`, normalisation)
- [[Probabilites 10 — Mise à l'échelle (min-max & standardisation)]] ← complément (preprocessing avant entraînement)
- [[Environnements 03 — Premier notebook Jupyter]] ← prérequis (graine aléatoire, reproductibilité)
- [[Supervisé 02 — Régression logistique]] ← suite : passer de la régression à la classification
