#ml #fondamentaux #supervise #non-supervise #renforcement

## La question qui décide de tout

> Ai-je déjà des exemples **avec la bonne réponse** pour ce que je veux prédire ?

Cette seule question sépare les deux grandes familles du ML — tout le reste (semi-supervisé, renforcement) s'organise autour d'elle.

## Apprentissage supervisé

Les données d'entraînement viennent **avec la bonne réponse** pour chaque exemple.

> [!info] L'analogie de l'enseignant
> Un enseignant corrige des exercices jusqu'à ce que l'élève réussisse aussi des exercices jamais vus — c'est la **généralisation**. L'algorithme supervisé fonctionne pareil : il apprend sur des exemples déjà « corrigés », puis doit prédire correctement sur du neuf.

**Exemple** : prédire le prix d'une maison à partir de sa surface, son nombre de pièces, son quartier — en s'appuyant sur des prix réels déjà observés historiquement.

| Sous-type | Prédit | Algorithmes | Cas d'usage |
|---|---|---|---|
| **Régression** | Une valeur continue | Régression linéaire, arbres de régression | Prévision de ventes, estimation de prix |
| **Classification** | Une catégorie | Régression logistique, k plus proches voisins, forêts aléatoires | Détection de spam, diagnostic médical assisté, scoring de crédit |

## Apprentissage non supervisé

Pas d'étiquette — l'algorithme trouve lui-même une structure cachée dans les données.

**Exemple** : segmenter des clients par similarité de comportement, sans savoir à l'avance combien de groupes existent ni ce qui les caractérise.

| Sous-type | Objectif | Algorithmes | Cas d'usage |
|---|---|---|---|
| **Clustering** | Regrouper par similarité | k-means, DBSCAN | Segmentation marketing, détection d'anomalies bancaires |
| **Réduction de dimension** | Simplifier en gardant l'essentiel | PCA | Visualisation, accélération d'un traitement ultérieur |

## Supervisé ou non supervisé — la distinction la plus importante

| | Supervisé | Non supervisé |
|---|---|---|
| Données | Étiquetées (réponse connue) | Non étiquetées |
| Objectif | Prédire une réponse connue d'avance | Découvrir une structure inconnue |
| Évaluation | Simple — comparaison à la vérité | Difficile — pas de vérité de référence |

> [!tip] La question résumée
> Le supervisé répond à « quelle est la bonne réponse ? ». Le non supervisé répond à « quelles structures existent dans ces données ? ».

## Apprentissage semi-supervisé

> [!info] Pas une troisième famille, un cas intermédiaire
> Quelques exemples étiquetés, beaucoup de données brutes non étiquetées. Utile quand étiqueter coûte cher — par exemple faire annoter des images médicales par des spécialistes. Les quelques étiquettes disponibles servent d'ancrage pour explorer le reste des données.

## Apprentissage par renforcement

> [!info] L'analogie du dressage
> Un agent reçoit une récompense pour une bonne action, une pénalité pour une erreur, et améliore sa stratégie par essais-erreurs successifs — comme dresser un chien. Exemple : un robot qui apprend à marcher, tombe, se relève, et affine progressivement sa séquence de mouvements.

**Cas d'usage** : robots autonomes, jeux (AlphaGo), véhicules autonomes, optimisation de systèmes complexes.

> [!warning] Gourmand en calcul, rarement un point de départ pour débuter
> Contrairement au supervisé, qui peut s'entraîner en quelques lignes avec `scikit-learn`, l'apprentissage par renforcement demande généralement une puissance de calcul importante et une mise en place plus lourde — pas le choix recommandé pour un premier projet.

## Comment choisir

| Situation | Type recommandé |
|---|---|
| Exemples étiquetés, prédire une valeur ou une classe | Supervisé |
| Données non étiquetées, chercher des groupes/anomalies | Non supervisé |
| Peu d'étiquettes, beaucoup de données brutes | Semi-supervisé |
| Un agent doit apprendre à décider dans un environnement | Par renforcement |

> [!tip] Exemples côté ops
> Prédire la latence d'un service à partir de sa charge → régression (supervisé). Prédire si un incident survient dans l'heure → classification (supervisé). Repérer des machines au comportement inhabituel sans historique d'incidents étiquetés → non supervisé.

> [!tip] Pour un premier projet : commencer par le supervisé
> C'est le type le plus concret, le mieux outillé (`scikit-learn` entraîne un modèle en quelques lignes), et le plus documenté — voir [[Supervisé — Index des fiches]].

## Prérequis & suite

- [[ML Fondamentaux — Index des fiches]] ← retour à l'index du module
- [[ML Fondamentaux 02 — Data Science, ML, IA & Deep Learning]] ← précédent
- [[Supervisé — Index des fiches]] ← suite logique du domaine ML
