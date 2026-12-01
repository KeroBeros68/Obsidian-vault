#ml #fondamentaux #data-science #deep-learning

## Quatre notions souvent confondues

```
Intelligence Artificielle (IA)
└── imiter des capacités humaines — le champ le plus large
    │
    └── Machine Learning (ML)
        └── apprendre des règles À PARTIR de données — une technique
            │
            └── Deep Learning (DL)
                └── ML basé sur des réseaux de neurones à plusieurs couches
                    (fort en image/son/texte, mais gourmand en données et calcul)

Data Science (DS)
└── discipline qui extrait de la valeur à partir de données
    └── utilise le ML comme UN outil parmi d'autres
        (statistiques, visualisation, requêtage font partie du même travail)

Big Data
└── contexte technique orthogonal — gérer de très gros volumes de données
    (ne dit rien de la méthode utilisée dessus : ML, statistiques classiques, ou autre)
```

| | Rôle |
|---|---|
| **IA** | Le champ le plus large : imiter des capacités humaines |
| **ML** | Une technique au sein de l'IA : apprendre des règles à partir de données plutôt que les écrire |
| **Deep Learning** | Un sous-ensemble du ML : réseaux de neurones à plusieurs couches — puissant sur image/son/texte, mais exige beaucoup de données et de calcul |
| **Data Science** | Une discipline complète, de la question métier à la décision — utilise le ML, mais aussi statistiques, visualisation, requêtage |
| **Big Data** | Un contexte technique (gros volumes), indépendant de la méthode employée dessus |

> [!info] Le ML est une technique, la data science est une démarche
> La distinction qui compte en pratique : le ML répond à « comment entraîner un modèle qui prédit bien ? » ; la data science répond à « comment transformer une question métier en décision, en utilisant les données disponibles ? » — le ML n'étant qu'une des briques mobilisées pour y arriver, aux côtés des statistiques classiques et de la visualisation.

> [!tip] Pour des données tabulaires, le ML classique suffit généralement
> Sur des données en lignes/colonnes (le cas le plus courant en contexte métier/infra), le ML classique (régression, arbres, forêts) atteint généralement une performance suffisante, pour un coût d'entraînement et un besoin d'explicabilité bien moindres qu'un réseau de neurones. Le deep learning se justifie surtout sur des données non structurées (image, son, texte brut) où les régularités sont trop complexes pour des méthodes classiques.

## Le cycle de vie d'un projet data science (CRISP-DM)

```
1. Comprendre le besoin métier
        │
        ▼
2. Collecter les données ──────┐
        │                        │ (retour si la compréhension du besoin évolue)
        ▼                        │
3. Préparer les données          │  ← étape la plus chronophage en général
   (nettoyer, corriger,          │     (nettoyage, transformation, correction)
    transformer)                 │
        │                        │
        ▼                        │
4. Modéliser (ML ou              │
   méthodes statistiques)        │
        │                        │
        ▼                        │
5. Évaluer (performance          │
   ET pertinence métier) ────────┘ (retour à la préparation si le modèle déçoit)
        │
        ▼
6. Déployer & monitorer (MLOps)
```

> [!info] Un cycle plus large que celui de [[ML Fondamentaux 01 — Qu'est-ce que le Machine Learning]]
> Le cycle en 4 étapes vu précédemment (collecter → entraîner → évaluer → prédire) décrit le travail **de modélisation** lui-même — c'est l'étape 4 du cycle CRISP-DM ici. Ce cycle-ci l'englobe dans une démarche de projet complète, qui commence par une question métier et se termine par un déploiement surveillé.

## Les disciplines de la data science

- **Statistiques & mathématiques** : distributions, tests d'hypothèse, incertitude — voir [[Probabilites — Index des fiches]]
- **Machine learning** : modèles prédictifs
- **Data engineering** : collecte, stockage, pipelines, bases de données, big data
- **Visualisation & communication** : rendre les résultats compréhensibles
- **Expertise du domaine métier** : sans elle, une "régularité statistique" peut n'avoir aucun sens réel

## Les métiers

| Métier | Rôle principal |
|---|---|
| **Data analyst** | Analyser et visualiser pour éclairer une décision |
| **Data scientist** | Construire des modèles prédictifs, analyses avancées |
| **Data engineer** | Pipelines et infrastructure de données |
| **ML engineer** | Industrialiser et déployer des modèles en production |

Ces rôles fonctionnent en chaîne — les frontières exactes varient selon l'organisation.

## Les outils (écosystème Python)

| Outil | Rôle |
|---|---|
| `pandas` / `NumPy` | Manipulation de données — voir [[Pandas — Index des fiches]], [[NumPy — Index des fiches]] |
| `scikit-learn` | ML classique |
| Jupyter | Analyse interactive — voir [[Environnements 02 — Jupyter — architecture & écosystème]] |
| `matplotlib` / `seaborn` | Visualisation — voir [[Matplotlib & Seaborn — Index des fiches]] |

## Prérequis & suite

- [[ML Fondamentaux — Index des fiches]] ← retour à l'index du module
- [[ML Fondamentaux 01 — Qu'est-ce que le Machine Learning]] ← précédent
- [[ML Fondamentaux 03 — Types d'apprentissage]] ← suite logique
