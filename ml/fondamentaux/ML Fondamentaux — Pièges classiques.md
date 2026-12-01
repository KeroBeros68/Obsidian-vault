#ml #fondamentaux #pièges #erreurs #debugging

## 🪤 Piège 1 — Confondre IA, ML et Deep Learning

```
"Faire de l'IA" ≠ "faire du deep learning" ≠ "faire du ML"
```

Le deep learning est un sous-ensemble du ML, qui est lui-même une technique au sein de l'IA (bien plus large) — voir [[ML Fondamentaux 02 — Data Science, ML, IA & Deep Learning]].

---

## 🪤 Piège 2 — Supposer qu'il faut du deep learning par défaut

Sur des données tabulaires (lignes/colonnes — le cas le plus courant en contexte métier/infra), le ML classique atteint généralement une performance suffisante, pour un coût d'entraînement et un besoin d'explicabilité bien moindres. Le deep learning se justifie surtout sur de l'image, du son, ou du texte brut — voir [[ML Fondamentaux 02 — Data Science, ML, IA & Deep Learning]].

---

## 🪤 Piège 3 — Sous-estimer l'étape de préparation des données

Dans le cycle CRISP-DM, la préparation des données (nettoyage, correction, transformation) est généralement l'étape la **plus chronophage** du projet — pas l'entraînement du modèle lui-même. Planifier un projet ML en supposant l'inverse mène à des délais systématiquement dépassés — voir [[ML Fondamentaux 02 — Data Science, ML, IA & Deep Learning]].

---

## 🪤 Piège 4 — Évaluer un modèle sur les données qui ont servi à l'entraîner

```
Entraîner sur X → Évaluer sur CE MÊME X  → ❌ mesure la mémorisation, pas la généralisation
Entraîner sur X → Évaluer sur un X_test jamais vu → ✅ mesure la performance réelle
```

Un modèle peut obtenir un score excellent sur les données qu'il a déjà vues sans jamais bien prédire sur du neuf — voir [[ML Fondamentaux 01 — Qu'est-ce que le Machine Learning]] (étape "évaluer" du cycle) et [[Pandas 10 — Préparation ML]] pour l'implémentation (`train_test_split`).

---

## 🪤 Piège 5 — Croire que le non supervisé est "plus simple" parce qu'il n'y a pas d'étiquettes

Pas d'étiquette ne veut pas dire pas de difficulté : sans vérité de référence, évaluer si un clustering est "bon" est structurellement plus difficile qu'évaluer une prédiction supervisée, qui se compare directement à la bonne réponse connue — voir [[ML Fondamentaux 03 — Types d'apprentissage]].

---

## 🪤 Piège 6 — Partir sur l'apprentissage par renforcement pour un premier projet

L'apprentissage par renforcement est gourmand en calcul et en mise en place, rarement adapté comme point d'entrée. Le supervisé reste le choix recommandé pour démarrer — concret, bien outillé (`scikit-learn`), et largement documenté — voir [[ML Fondamentaux 03 — Types d'apprentissage]].

---

## 🪤 Piège 7 — Réduire la data science au machine learning

La data science est une démarche complète (question métier → collecte → préparation → modélisation → décision), dans laquelle le ML n'est qu'un outil parmi les statistiques classiques et la visualisation. Un projet qui échoue à cause de données insuffisantes ou mal comprises n'est pas réglé en changeant d'algorithme — voir [[ML Fondamentaux 02 — Data Science, ML, IA & Deep Learning]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| IA/ML/DL traités comme synonymes | Garder la hiérarchie IA ⊃ ML ⊃ DL en tête |
| Deep learning par défaut | ML classique d'abord sur données tabulaires |
| Préparation des données sous-estimée | La planifier comme l'étape la plus longue du projet |
| Évaluation sur les données d'entraînement | Toujours évaluer sur des données mises à l'écart (test) |
| Non supervisé supposé "plus simple" | Son évaluation est en réalité plus difficile, pas d'étiquette de référence |
| Renforcement choisi pour débuter | Commencer par le supervisé |
| Data science réduite au ML | Considérer tout le cycle, pas seulement l'algorithme |
