#ml #supervise #arbres-de-decision #random-forest #scikit-learn

## Un arbre de décision — une suite de questions

```
                 revenu > 3 000 ?
                /                \
              non                 oui
              /                     \
     ancienneté > 2 ans ?       crédit accordé
        /           \
      non           oui
      /               \
  crédit refusé    crédit accordé
```

Chaque nœud pose une question sur une variable, chaque branche correspond à une réponse, chaque feuille donne une prédiction : une classe en classification, une valeur moyenne en régression. Le modèle se lit directement, ce qui en fait l'un des rares modèles dont on peut expliquer chaque décision à un non-spécialiste.

## Comment l'arbre choisit ses questions

À chaque nœud, l'algorithme teste toutes les variables et tous les seuils possibles, et retient la question qui sépare le mieux les classes, c'est-à-dire celle qui produit les sous-groupes les plus **purs**. La pureté se mesure par l'indice de **Gini** (par défaut dans scikit-learn) ou par l'**entropie**.

| Groupe | Gini |
|---|---|
| 100 % d'une seule classe | 0 (pur) |
| 50 % / 50 % entre deux classes | 0,5 (mélange maximal) |

Le processus recommence récursivement sur chaque sous-groupe (voir [[Arbres 01 — Parcours d'arbres]] pour la structure de données sous-jacente).

## Avec scikit-learn

```python
from sklearn.tree import DecisionTreeClassifier, export_text

arbre = DecisionTreeClassifier(max_depth=3, random_state=42)
arbre.fit(X_train, y_train)

print(arbre.score(X_test, y_test))
print(export_text(arbre, feature_names=list(X_train.columns)))   # règles lisibles
```

> [!tip] Pas besoin de mise à l'échelle
> Un arbre compare une variable à un seuil (`revenu > 3 000`) : l'unité de la variable n'a aucune influence sur le résultat, contrairement à k-NN ([[Supervisé 04 — k plus proches voisins (k-NN)]]) ou aux modèles entraînés par descente de gradient.

## Le défaut principal — le surapprentissage

Sans limite, un arbre continue de se diviser jusqu'à ce que chaque feuille ne contienne qu'un seul exemple : 100 % de réussite sur l'entraînement, résultats médiocres sur le test.

| Hyperparamètre | Effet |
|---|---|
| `max_depth` | Limite le nombre de questions successives |
| `min_samples_leaf` | Impose un nombre minimal d'exemples par feuille |
| `min_samples_split` | Interdit de diviser un nœud trop petit |

Ces réglages se choisissent par validation croisée ([[Supervisé 03 — Évaluer un modèle (métriques & validation)]]).

## Forêts aléatoires — beaucoup d'arbres imparfaits

Une forêt aléatoire entraîne des centaines d'arbres, chacun sur un échantillon tiré au hasard des données (avec remise) et en ne considérant qu'un sous-ensemble aléatoire des variables à chaque nœud. La prédiction finale est le vote majoritaire des arbres (ou la moyenne en régression).

```python
from sklearn.ensemble import RandomForestClassifier

foret = RandomForestClassifier(n_estimators=300, random_state=42, n_jobs=-1)
foret.fit(X_train, y_train)
print(foret.score(X_test, y_test))

importances = sorted(zip(foret.feature_importances_, X_train.columns), reverse=True)
```

Chaque arbre surapprend à sa manière, mais leurs erreurs sont différentes et se compensent dans le vote : la forêt généralise bien mieux qu'un arbre unique, souvent sans réglage poussé.

> [!warning] On gagne en performance, on perd en lisibilité
> Un arbre unique s'explique règle par règle ; une forêt de 300 arbres ne s'explique plus directement. `feature_importances_` indique quelles variables pèsent globalement, mais pas pourquoi une prédiction précise a été faite.

## Prérequis & suite

- [[Supervisé — Index des fiches]] ← retour à l'index du module
- [[Supervisé 04 — k plus proches voisins (k-NN)]] ← fiche précédente du module
- [[Arbres 01 — Parcours d'arbres]] ← prérequis : la structure d'arbre et sa récursivité
- [[Supervisé 03 — Évaluer un modèle (métriques & validation)]] ← prérequis (validation croisée pour régler la profondeur)
- [[Manques]] → gradient boosting (XGBoost, LightGBM), apprentissage non supervisé — suites non couvertes
