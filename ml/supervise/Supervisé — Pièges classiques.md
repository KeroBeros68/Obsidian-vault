#ml #supervise #pièges #erreurs #debugging

## 🪤 Piège 1 — Évaluer sur les données d'entraînement

```python
modele.fit(X, y)
modele.score(X, y)          # ❌ score optimiste : le modèle a déjà vu ces données
modele.score(X_test, y_test)  # ✅ après un train_test_split
```

> [!warning] Un score parfait est souvent un signal d'alerte
> Un arbre de décision sans limite de profondeur atteint 100 % sur ses propres données d'entraînement. Seul le score sur des données jamais vues mesure la capacité à généraliser.

---

## 🪤 Piège 2 — Régler les hyperparamètres sur le jeu de test

Choisir `k` ou `max_depth` en comparant les scores sur `X_test` transforme le jeu de test en jeu d'entraînement déguisé : le score final annoncé est trop optimiste.

> [!tip] Validation croisée sur l'entraînement, test une seule fois
> Les réglages se font par `cross_val_score` (ou `GridSearchCV`) sur `X_train`. Le jeu de test ne sert qu'à l'évaluation finale du modèle retenu.

---

## 🪤 Piège 3 — Fuite de données lors de la normalisation

```python
scaler.fit(X)                              # ❌ moyenne et écart-type calculés avec le test
X_train, X_test = train_test_split(scaler.transform(X))

modele = make_pipeline(StandardScaler(), KNeighborsClassifier())   # ✅
modele.fit(X_train, y_train)
```

Normaliser avant le découpage fait entrer des informations du jeu de test dans l'entraînement. Un `Pipeline` garantit que le prétraitement n'apprend que sur `X_train`.

---

## 🪤 Piège 4 — Se fier à l'accuracy sur des classes déséquilibrées

Avec 99 % de classe négative, répondre toujours « négatif » donne 99 % d'accuracy et un rappel nul sur la classe qui compte. Voir [[Supervisé 03 — Évaluer un modèle (métriques & validation)]].

> [!tip] Regarder la matrice de confusion et le rappel par classe
> `classification_report` affiche précision, rappel et F1 pour chaque classe : c'est là que se voit un modèle qui ignore la classe minoritaire.

---

## 🪤 Piège 5 — k-NN sans mise à l'échelle

Une variable à grande amplitude (un salaire) écrase toutes les autres dans le calcul de distance. k-NN doit toujours être précédé d'une normalisation, contrairement aux arbres de décision qui n'en ont pas besoin.

---

## 🪤 Piège 6 — Oublier `stratify` lors du découpage

Sur une classe rare, un `train_test_split` aléatoire peut laisser presque aucun exemple positif dans le jeu de test, rendant l'évaluation instable. `stratify=y` conserve les proportions de classes dans les deux jeux.

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Évaluer sur l'entraînement | Toujours un jeu de test séparé |
| Régler sur le jeu de test | Validation croisée sur `X_train`, test une seule fois |
| Normaliser avant le découpage | `Pipeline` avec le scaler en première étape |
| Accuracy sur classes déséquilibrées | Matrice de confusion, précision, rappel, F1 |
| k-NN sans mise à l'échelle | `StandardScaler` avant `KNeighborsClassifier` |
| Découpage non stratifié | `train_test_split(..., stratify=y)` |
