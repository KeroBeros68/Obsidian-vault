#math #probabilites #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **Correction de Bessel (n−1)** | Division par `n−1` plutôt que `n` pour obtenir un estimateur non biaisé de la variance d'un échantillon. |
| **Corrélation (Pearson)** | Covariance normalisée, comprise entre -1 et 1, indépendante des unités. |
| **Covariance** | Mesure de la variation conjointe de deux variables, dépendante de leurs unités. |
| **Data leakage (fuite de données)** | Information du jeu de test qui s'infiltre dans l'entraînement — ici, calculer min/max ou μ/σ sur l'ensemble complet avant de séparer train/test. |
| **Écart-type** | Racine carrée de la variance, exprimée dans l'unité d'origine. |
| **Erreur de type I** | Rejeter H₀ alors qu'elle est vraie (faux positif). |
| **Erreur de type II** | Ne pas rejeter H₀ alors qu'elle est fausse (faux négatif). |
| **Espérance E[X]** | Moyenne théorique d'une variable aléatoire, pondérée par les probabilités de chaque issue. |
| **Hypothèse nulle (H₀)** | Position par défaut testée dans un test d'hypothèse, généralement "aucun effet/différence". |
| **Intervalle de confiance** | Fourchette de valeurs plausibles pour un paramètre inconnu, associée à un niveau de confiance donné. |
| **IQR (Inter-Quartile Range)** | `Q3 − Q1`, mesure de dispersion peu sensible aux outliers. |
| **Loi binomiale** | Distribution du nombre de succès sur `n` répétitions indépendantes d'une expérience de Bernoulli. |
| **Loi de Bernoulli** | Distribution à deux issues (succès/échec) avec probabilité de succès `p`. |
| **Loi de Poisson** | Distribution du nombre d'événements rares sur un intervalle donné, paramétrée par `λ` (taux moyen). |
| **Loi des grands nombres** | Convergence de la moyenne empirique vers l'espérance théorique quand le nombre d'observations augmente. |
| **Loi normale (gaussienne)** | Distribution continue en cloche, caractérisée par sa moyenne `μ` et son écart-type `σ`. |
| **Médiane** | Valeur centrale d'un échantillon trié ; robuste aux valeurs extrêmes. |
| **Min-max (normalisation)** | Mise à l'échelle `(x − min) / (max − min)`, ramenant toute valeur dans `[0, 1]` ; très sensible aux outliers. |
| **Mise à l'échelle (scaling)** | Transformation d'une variable pour la rendre comparable à d'autres (min-max ou standardisation). Voir [[Probabilites 10 — Mise à l'échelle (min-max & standardisation)]]. |
| **Moyenne** | Somme des valeurs divisée par leur nombre ; sensible aux valeurs extrêmes. |
| **p-value** | Probabilité d'observer un résultat au moins aussi extrême que celui obtenu, en supposant H₀ vraie. |
| **Perplexité** | Métrique d'évaluation des modèles de langage, exponentielle de l'entropie croisée moyenne. |
| **Prior / Posterior** | Probabilité estimée avant (prior) et après (posterior) prise en compte de nouvelles données, dans le cadre bayésien. |
| **Probabilité conditionnelle** | Probabilité d'un événement sachant qu'un autre événement s'est déjà produit, notée `P(A\|B)`. |
| **Quartile (Q1, Q3)** | Valeurs séparant respectivement les 25% et 75% inférieurs d'un échantillon trié. |
| **RobustScaler** | Mise à l'échelle basée sur la médiane et l'IQR plutôt que moyenne/écart-type, robuste aux outliers. |
| **Similarité cosinus** | Mesure de proximité entre deux vecteurs basée sur l'angle qui les sépare, indépendante de leur magnitude. |
| **Softmax** | Fonction transformant un vecteur de scores bruts en une distribution de probabilité valide. |
| **Standardisation (z-score)** | Mise à l'échelle `(x − μ) / σ`, centrant une variable sur une moyenne de 0 et un écart-type de 1 ; moins sensible aux outliers que le min-max. |
| **t-test** | Test statistique comparant une ou deux moyennes, adapté aux petits échantillons. |
| **Température (softmax)** | Paramètre ajustant la "netteté" d'une distribution softmax. |
| **Test du chi² (khi-deux)** | Test comparant des fréquences observées à des fréquences attendues, souvent pour tester l'indépendance entre variables catégorielles. |
| **Théorème central limite (TCL)** | Convergence de la moyenne d'un grand nombre de variables i.i.d. vers une loi normale, quelle que soit leur distribution d'origine. |
| **Théorème de Bayes** | Formule permettant d'inverser le sens d'une probabilité conditionnelle. |
| **Variable aléatoire** | Fonction associant une valeur numérique à chaque issue possible d'une expérience aléatoire. |
| **Variance** | Mesure de dispersion autour de la moyenne, exprimée au carré de l'unité d'origine. |
