#ml #supervise #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **Accuracy** | Part des prédictions correctes sur le total ; trompeuse dès que les classes sont déséquilibrées. Voir [[Supervisé 03 — Évaluer un modèle (métriques & validation)]]. |
| **Arbre de décision** | Modèle qui prédit par une suite de questions sur les variables, chaque feuille donnant une prédiction. Voir [[Supervisé 05 — Arbres de décision & forêts aléatoires]]. |
| **Classification** | Prédire une catégorie (classe) plutôt qu'une valeur continue — à l'opposé de la régression. |
| **Droite des moindres carrés** | Droite minimisant la somme des résidus au carré — critère d'ajustement de la régression linéaire. |
| **F1** | Moyenne harmonique de la précision et du rappel : `2·P·R / (P + R)`. |
| **Forêt aléatoire** | Ensemble de nombreux arbres entraînés sur des échantillons et des variables tirés au hasard, dont on agrège les votes. |
| **Frontière de décision** | Droite (ou hyperplan) séparant les régions de prédiction d'un classificateur — en régression logistique, l'endroit où `sigmoid(z) = 0,5`. |
| **Hyperplan** | Généralisation d'une droite à plusieurs dimensions — la "surface" apprise par une régression multiple ou une frontière de décision. |
| **Indice de Gini** | Mesure d'impureté d'un nœud d'arbre : 0 si toutes les observations sont de la même classe. |
| **k-NN (k plus proches voisins)** | Modèle qui prédit la classe majoritaire (ou la moyenne) des `k` exemples d'entraînement les plus proches. Voir [[Supervisé 04 — k plus proches voisins (k-NN)]]. |
| **Log loss (entropie croisée binaire)** | Fonction de coût de la classification binaire — pénalise fortement une prédiction confiante et fausse. Voir [[Supervisé 02 — Régression logistique]]. |
| **Matrice de confusion** | Tableau croisant classes réelles et classes prédites (VP, VN, FP, FN), base de toutes les métriques de classification. |
| **One-vs-all (one-vs-rest)** | Stratégie de classification multi-classe : entraîner un classificateur binaire par classe ("cette classe" vs "toutes les autres"), puis garder la probabilité la plus haute. |
| **Ordonnée à l'origine (b)** | Valeur de `y` prédite quand toutes les variables explicatives valent 0. |
| **Pente (a)** | Coefficient mesurant de combien `y` varie quand `x` augmente d'une unité. |
| **Précision** | `VP / (VP + FP)` — quand le modèle prédit « positif », proportion de fois où il a raison. |
| **R² (coefficient de détermination)** | Part de variance de `y` expliquée par le modèle ; maximum 1, peut être négatif sur le jeu de test. Voir [[Supervisé 01 — Régression linéaire]]. |
| **Rappel** | `VP / (VP + FN)` — proportion des cas réellement positifs que le modèle détecte. |
| **Régression linéaire multiple** | Régression linéaire avec plusieurs variables explicatives (`y = a1x1 + ... + an xn + b`). |
| **Régression linéaire simple** | Régression linéaire avec une seule variable explicative (`y = a·x + b`). |
| **Régression logistique** | Malgré son nom, un algorithme de classification binaire : prédit une probabilité via la fonction sigmoïde. |
| **Résidu** | Écart entre la valeur réelle et la valeur prédite par le modèle pour un exemple donné. |
| **RMSE (Root Mean Squared Error)** | Racine de l'erreur quadratique moyenne ; s'interprète dans l'unité de la variable prédite. |
| **Sigmoïde** | Fonction `1 / (1 + exp(-z))` transformant un réel quelconque en une valeur entre 0 et 1, interprétable comme une probabilité. |
| **Sous-apprentissage** | Modèle trop simple : mauvais score à la fois sur l'entraînement et sur le test. |
| **Surapprentissage** | Modèle qui mémorise le bruit des données d'entraînement : excellent score d'entraînement, score de test nettement plus faible. |
| **Validation croisée** | Découpage du jeu d'entraînement en `k` blocs, chacun servant tour à tour à l'évaluation ; on moyenne les `k` scores. |
