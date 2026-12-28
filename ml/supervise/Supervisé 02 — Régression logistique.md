#ml #supervise #classification

## De la régression à la classification

La régression linéaire ([[Supervisé 01 — Régression linéaire]]) prédit une valeur continue. La **classification** prédit une catégorie — par exemple, à quelle maison de Poudlard appartient un étudiant à partir de ses notes. La régression logistique est le point d'entrée le plus simple vers cette famille de problèmes : malgré son nom, c'est un algorithme de **classification**, pas de régression.

## La fonction sigmoïde

Une régression linéaire classique (`z = a·x + b`) produit n'importe quel réel. Pour en faire une probabilité (une valeur entre 0 et 1), on la fait passer par la fonction **sigmoïde** :

```python
sigmoid(z) = 1 / (1 + exp(-z))
```

| `z` | `sigmoid(z)` |
|---|---|
| très négatif | → 0 |
| 0 | 0,5 |
| très positif | → 1 |

Le modèle devient : `P(y=1 | x) = sigmoid(a·x + b)`. On interprète la sortie comme la probabilité que l'exemple appartienne à la classe positive.

## Frontière de décision

Pour obtenir une classe (pas une probabilité), on applique un seuil — généralement 0,5 :

```python
classe_prédite = 1 if sigmoid(a*x + b) >= 0.5 else 0
```

`sigmoid(z) = 0.5` exactement quand `z = 0` : la **frontière de décision** est donc l'endroit où `a·x + b = 0` — une droite (ou un hyperplan en dimension supérieure), exactement comme en régression linéaire, mais utilisée ici pour séparer deux régions plutôt que pour prédire une valeur.

> [!tip] Le seuil n'est pas obligatoirement 0,5
> Sur un jeu de données déséquilibré (99 % de classe 0), baisser le seuil augmente le rappel sur la classe minoritaire au prix de plus de faux positifs — le seuil est un paramètre métier, pas une constante du modèle.

## Entraînement par gradient descent

Comme pour la régression linéaire, les paramètres `a` et `b` sont appris en minimisant une fonction de coût par descente de gradient — mais pas la même fonction : l'erreur quadratique moyenne n'est pas adaptée ici (elle produirait une surface d'optimisation non convexe avec la sigmoïde). On utilise la **log loss** (ou entropie croisée binaire) :

```python
log_loss = -(1/n) * Σ [ y·log(ŷ) + (1-y)·log(1-ŷ) ]
```

Elle pénalise fortement une prédiction confiante et fausse (`ŷ` proche de 0 quand `y=1`), et faiblement une prédiction hésitante.

> [!warning] Ne pas réutiliser le RMSE de la régression linéaire
> Le RMSE suppose des erreurs continues ; appliqué à une sortie entre 0 et 1 interprétée comme probabilité, il donne un gradient mal formé qui converge mal ou pas du tout. La log loss est la fonction de coût standard de la classification binaire, pas un détail d'implémentation interchangeable.

## One-vs-all : au-delà de deux classes

La régression logistique classe nativement entre **deux** classes. Pour `k` classes (ex. les 4 maisons de Poudlard), la stratégie **one-vs-all** (ou *one-vs-rest*) entraîne `k` classificateurs binaires indépendants — chacun apprenant à distinguer "cette classe" de "toutes les autres" :

```python
modèle_gryffindor  = logistique(classe == "Gryffindor"   vs reste)
modèle_hufflepuff  = logistique(classe == "Hufflepuff"   vs reste)
modèle_serdaigle   = logistique(classe == "Serdaigle"    vs reste)
modèle_serpentard  = logistique(classe == "Serpentard"   vs reste)
```

À la prédiction, on fait passer l'exemple dans les `k` modèles et on garde la classe dont le modèle renvoie la probabilité la plus haute.

> [!tip] Pourquoi pas un seul modèle à 4 sorties
> One-vs-all est volontairement simple : `k` modèles binaires indépendants, entraînables et débogables séparément. Un modèle multi-classe natif (softmax) existe et converge souvent mieux, mais appartient déjà au registre des réseaux de neurones ([[Manques]] → deep learning).

## Évaluer un classificateur

Contrairement à la régression, le R² n'a pas de sens ici. Les métriques de base sont le **taux de bonne classification** (accuracy) et, plus fines, la précision et le rappel par classe — indispensables dès que les classes sont déséquilibrées. Voir [[Supervisé 03 — Évaluer un modèle (métriques & validation)]].

## Prérequis & suite

- [[Supervisé — Index des fiches]] ← retour à l'index du module
- [[Supervisé 01 — Régression linéaire]] ← prérequis (gradient descent, hyperplan, frontière linéaire)
- [[ML Fondamentaux 03 — Types d'apprentissage]] ← prérequis (apprentissage supervisé, régression vs classification)
- [[Probabilites 10 — Mise à l'échelle (min-max & standardisation)]] ← prérequis (preprocessing avant entraînement)
- [[Supervisé 03 — Évaluer un modèle (métriques & validation)]] ← suite : précision, rappel, F1 et validation croisée en détail
