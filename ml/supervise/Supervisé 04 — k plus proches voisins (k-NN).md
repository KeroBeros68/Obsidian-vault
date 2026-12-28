#ml #supervise #knn #classification #scikit-learn

## Le principe — voter avec ses voisins

Pour classer un nouvel exemple, k-NN cherche les `k` exemples d'entraînement les plus proches de lui, puis attribue la classe majoritaire parmi ces voisins. En régression, il renvoie la moyenne de leurs valeurs.

```
nouveau point ●   →  ses 5 plus proches voisins : ▲ ▲ ▲ ■ ■
                     →  classe prédite : ▲ (3 votes contre 2)
```

Il n'y a pas de phase d'apprentissage au sens des régressions ([[Supervisé 01 — Régression linéaire]]) : aucun paramètre n'est ajusté. Le modèle conserve simplement tout le jeu d'entraînement et fait le travail au moment de la prédiction. On parle d'apprentissage **paresseux** (*lazy learning*).

## Mesurer la proximité

| Distance | Formule (2 dimensions) | Usage |
|---|---|---|
| Euclidienne | `√((x1−x2)² + (y1−y2)²)` | Par défaut, distance « à vol d'oiseau » |
| Manhattan | `|x1−x2| + |y1−y2|` | Moins sensible à une seule variable très écartée |

> [!warning] Sans mise à l'échelle, une seule variable décide de tout
> Avec un salaire en euros (0 à 100 000) et un âge en années (0 à 100), la distance euclidienne est dominée par le salaire : l'âge ne pèse presque rien. k-NN exige de normaliser les variables au préalable (voir [[Probabilites 10 — Mise à l'échelle (min-max & standardisation)]]).

## Avec scikit-learn

```python
from sklearn.neighbors import KNeighborsClassifier
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

modele = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=5))
modele.fit(X_train, y_train)
print(modele.score(X_test, y_test))
```

Le `Pipeline` applique la standardisation apprise sur `X_train` aux données de test, sans recalculer moyenne et écart-type sur elles : c'est ce qui évite une fuite d'information du jeu de test vers l'entraînement.

## Choisir `k`

| `k` | Comportement |
|---|---|
| Petit (1, 3) | Frontière très irrégulière, sensible au bruit : surapprentissage |
| Grand (50+) | Frontière lissée à l'excès, ignore les structures locales : sous-apprentissage |

```python
from sklearn.model_selection import cross_val_score

for k in [1, 3, 5, 11, 21]:
    modele = make_pipeline(StandardScaler(), KNeighborsClassifier(n_neighbors=k))
    print(k, cross_val_score(modele, X_train, y_train, cv=5).mean())
```

On choisit `k` par validation croisée (voir [[Supervisé 03 — Évaluer un modèle (métriques & validation)]]), jamais en regardant le score sur le jeu de test. Un `k` impair évite les égalités de vote en classification binaire.

> [!tip] Un bon modèle de référence non linéaire
> k-NN capte des frontières de décision courbes sans aucune hypothèse sur la forme des données, là où la régression logistique ne trace qu'une droite. Simple à comprendre et à régler, il sert souvent de point de comparaison avant un modèle plus lourd.

## Limites

- **Prédiction lente sur de gros jeux** : chaque prédiction compare le point à tous les exemples stockés.
- **Malédiction de la dimension** : avec beaucoup de variables, toutes les distances finissent par se ressembler, et la notion de « voisin proche » perd son sens.
- **Mémoire** : tout le jeu d'entraînement reste stocké dans le modèle.

## Prérequis & suite

- [[Supervisé — Index des fiches]] ← retour à l'index du module
- [[Supervisé 03 — Évaluer un modèle (métriques & validation)]] ← fiche précédente du module (validation croisée pour choisir `k`)
- [[Probabilites 10 — Mise à l'échelle (min-max & standardisation)]] ← prérequis (normalisation indispensable)
- [[Supervisé 05 — Arbres de décision & forêts aléatoires]] ← suite : un modèle non linéaire qui n'a pas besoin de mise à l'échelle
