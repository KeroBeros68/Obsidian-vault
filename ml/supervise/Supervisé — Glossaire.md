#ml #supervise #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **Classification** | Prédire une catégorie (classe) plutôt qu'une valeur continue — à l'opposé de la régression. |
| **Droite des moindres carrés** | Droite minimisant la somme des résidus au carré — critère d'ajustement de la régression linéaire. |
| **Frontière de décision** | Droite (ou hyperplan) séparant les régions de prédiction d'un classificateur — en régression logistique, l'endroit où `sigmoid(z) = 0,5`. |
| **Hyperplan** | Généralisation d'une droite à plusieurs dimensions — la "surface" apprise par une régression multiple ou une frontière de décision. |
| **Log loss (entropie croisée binaire)** | Fonction de coût de la classification binaire — pénalise fortement une prédiction confiante et fausse. Voir [[Supervisé 02 — Régression logistique]]. |
| **One-vs-all (one-vs-rest)** | Stratégie de classification multi-classe : entraîner un classificateur binaire par classe ("cette classe" vs "toutes les autres"), puis garder la probabilité la plus haute. |
| **Ordonnée à l'origine (b)** | Valeur de `y` prédite quand toutes les variables explicatives valent 0. |
| **Pente (a)** | Coefficient mesurant de combien `y` varie quand `x` augmente d'une unité. |
| **R² (coefficient de détermination)** | Part de variance de `y` expliquée par le modèle ; maximum 1, peut être négatif sur le jeu de test. Voir [[Supervisé 01 — Régression linéaire]]. |
| **Régression linéaire multiple** | Régression linéaire avec plusieurs variables explicatives (`y = a1x1 + ... + an xn + b`). |
| **Régression linéaire simple** | Régression linéaire avec une seule variable explicative (`y = a·x + b`). |
| **Régression logistique** | Malgré son nom, un algorithme de classification binaire : prédit une probabilité via la fonction sigmoïde. |
| **Résidu** | Écart entre la valeur réelle et la valeur prédite par le modèle pour un exemple donné. |
| **RMSE (Root Mean Squared Error)** | Racine de l'erreur quadratique moyenne ; s'interprète dans l'unité de la variable prédite. |
| **Sigmoïde** | Fonction `1 / (1 + exp(-z))` transformant un réel quelconque en une valeur entre 0 et 1, interprétable comme une probabilité. |
