#ml #supervise #evaluation #metriques #scikit-learn

## Pourquoi un jeu de test séparé

Un modèle évalué sur les données qui ont servi à l'entraîner paraît toujours bon : il les a déjà vues. La seule mesure honnête est sa performance sur des données **jamais vues pendant l'entraînement**.

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
```

`stratify=y` conserve la proportion de chaque classe dans les deux jeux, ce qui compte dès que les classes sont déséquilibrées (voir [[Pandas 10 — Préparation ML]] pour la préparation en amont).

> [!warning] Le jeu de test ne sert qu'une fois
> Ajuster les hyperparamètres en regardant le score sur le jeu de test revient à l'utiliser pour l'entraînement : le score final devient optimiste. Les réglages se font sur un jeu de **validation** (ou par validation croisée), et le jeu de test reste intact jusqu'à l'évaluation finale.

## Surapprentissage et sous-apprentissage

| Situation | Score entraînement | Score test | Diagnostic |
|---|---|---|---|
| Sous-apprentissage | faible | faible | Modèle trop simple : il ne capte pas la relation |
| Bon ajustement | bon | proche du score d'entraînement | Le modèle généralise |
| Surapprentissage | très bon | nettement plus faible | Le modèle a mémorisé le bruit des données d'entraînement |

L'écart entre score d'entraînement et score de test est le signal principal : un grand écart indique un modèle trop complexe pour la quantité de données disponible.

## Classification : la matrice de confusion

```
                    prédit négatif   prédit positif
réel négatif            VN               FP
réel positif            FN               VP
```

- **VP / VN** : vrais positifs / vrais négatifs — bonnes prédictions
- **FP** : faux positif — alarme à tort
- **FN** : faux négatif — cas positif manqué

Toutes les métriques de classification se calculent à partir de ces quatre cases.

## Accuracy, précision, rappel, F1

| Métrique | Formule | Répond à |
|---|---|---|
| Accuracy | `(VP + VN) / total` | Quelle part des prédictions est correcte ? |
| Précision | `VP / (VP + FP)` | Quand le modèle dit « positif », a-t-il raison ? |
| Rappel | `VP / (VP + FN)` | Parmi les vrais positifs, combien sont détectés ? |
| F1 | `2 · P · R / (P + R)` | Compromis entre précision et rappel |

```python
from sklearn.metrics import classification_report, confusion_matrix

y_pred = modele.predict(X_test)
print(confusion_matrix(y_test, y_pred))
print(classification_report(y_test, y_pred))   # précision, rappel, F1 par classe
```

> [!warning] L'accuracy ment sur des classes déséquilibrées
> Sur un jeu à 99 % de transactions légitimes, un modèle qui répond toujours « légitime » obtient 99 % d'accuracy sans détecter une seule fraude. Précision et rappel sur la classe minoritaire révèlent ce que l'accuracy cache.

> [!tip] Choisir entre précision et rappel selon le coût de l'erreur
> Dépistage médical : un cas manqué (FN) coûte plus cher qu'une fausse alerte, donc on privilégie le rappel. Filtre anti-spam : un vrai mail envoyé en spam (FP) est plus gênant, donc on privilégie la précision. Le seuil de décision ([[Supervisé 02 — Régression logistique]]) permet de déplacer ce compromis.

## Régression : MAE, RMSE, R²

| Métrique | Lecture |
|---|---|
| MAE | Erreur absolue moyenne, dans l'unité de `y` ; peu sensible aux valeurs extrêmes |
| RMSE | Pénalise davantage les grosses erreurs ; même unité que `y` |
| R² | Part de la variance expliquée ; voir [[Supervisé 01 — Régression linéaire]] |

## Validation croisée

```python
from sklearn.model_selection import cross_val_score

scores = cross_val_score(modele, X_train, y_train, cv=5, scoring="f1")
print(scores.mean(), scores.std())
```

La **validation croisée en k blocs** découpe le jeu d'entraînement en `k` parts, entraîne `k` fois en gardant chaque fois une part différente pour l'évaluation, puis moyenne les scores. Le résultat est moins dépendant d'un découpage chanceux qu'un unique `train_test_split`, et l'écart-type indique la stabilité du modèle.

## Prérequis & suite

- [[Supervisé — Index des fiches]] ← retour à l'index du module
- [[Supervisé 02 — Régression logistique]] ← fiche précédente du module (seuil de décision)
- [[Pandas 10 — Préparation ML]] ← prérequis (`train_test_split`, préparation des données)
- [[Supervisé 04 — k plus proches voisins (k-NN)]] ← suite : un premier modèle non linéaire à évaluer avec ces outils
