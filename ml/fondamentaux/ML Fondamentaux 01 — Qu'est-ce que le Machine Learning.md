#ml #fondamentaux #definition

## Apprendre des règles plutôt que les écrire

```
Approche classique :  if "loterie" in email: spam = True       ← règle écrite à la main
Machine learning   :  montrer 10 000 emails déjà classés spam/non-spam
                       → le modèle INFÈRE les règles lui-même
                       → applique ces règles à un email jamais vu
```

Le **machine learning** est une branche de l'intelligence artificielle où un ordinateur apprend à partir de données plutôt que d'être programmé explicitement pour chaque cas. Le résultat de cet apprentissage s'appelle un **modèle** : il produit des **prédictions** sur des données nouvelles, à partir de ce qu'il a observé pendant l'entraînement.

## Ce que le ML n'est PAS

> [!warning] Pas de magie, pas de conscience
> Un modèle calcule des prédictions (souvent des probabilités) à partir de régularités statistiques présentes dans ses données d'entraînement — rien de plus. Il **hérite** aussi des biais de ces données : un modèle entraîné sur des décisions historiques biaisées reproduira ce biais, sans jugement ni intention propre.

## Le cycle en 4 étapes

```
┌─────────────────────┐
│ Collecter & préparer │  ← souvent l'étape la plus longue,
│      les données      │     celle qui déterminera la qualité finale
└──────────┬───────────┘
           ▼
┌─────────────────────┐
│      Entraîner         │  ← l'algorithme ajuste ses paramètres
│                         │     pour minimiser l'erreur sur des exemples connus
└──────────┬───────────┘
           ▼
┌─────────────────────┐
│      Évaluer            │  ← sur des données mises à l'écart de l'entraînement,
│                         │     pour mesurer une performance RÉELLE
└──────────┬───────────┘
           ▼
┌─────────────────────┐
│  Prédire & déployer    │  ← puis le cycle reprend : ré-entraîner
│                         │     quand de nouvelles données arrivent
└──────────┬───────────┘
           │
           └──── (si l'évaluation est insuffisante) ──→ retour à la collecte
```

Ce cycle est identique quel que soit l'algorithme utilisé derrière — seule l'étape "entraîner" change de nature selon la méthode.

> [!info] MLOps — une discipline séparée
> Déployer un modèle en production et le surveiller dans le temps (dérive des données, réentraînement automatisé, monitoring) relève d'une discipline à part, le MLOps — non couverte dans ce domaine `ml/` (centré sur la modélisation elle-même). Voir [[Manques]].

## À quoi ça sert

| Famille d'usage | Exemples |
|---|---|
| Recommandation | Streaming, e-commerce |
| Détection d'anomalies | Spam, fraude bancaire en temps réel |
| Vision par ordinateur | Reconnaissance d'objets, aide au diagnostic médical |
| Traitement du langage (NLP) | Traduction, assistants, analyse de sentiment — base des LLM |
| Prévision | Demande, prix, maintenance prédictive |

> [!tip] Le même principe s'applique aux métriques d'infrastructure
> Prédire la latence future d'un service à partir de sa charge, ou repérer qu'une métrique sort de sa plage habituelle, suit exactement le même schéma qu'une recommandation ou une détection de fraude : des exemples passés, un modèle qui en tire des régularités, une prédiction sur des données nouvelles.

## Prérequis & suite

- [[ML Fondamentaux — Index des fiches]] ← retour à l'index du module
- [[Jupyter — Index des fiches]] ← prérequis (poste de travail : notebooks, environnement conda)
- [[ML Fondamentaux 02 — Data Science, ML, IA & Deep Learning]] ← suite logique
