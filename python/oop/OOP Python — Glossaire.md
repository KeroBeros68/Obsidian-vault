#python #oop #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **classe** | Modèle (blueprint) définissant attributs et méthodes. Créée avec `class`. |
| **instance** | Objet concret créé depuis une classe. Chaque instance a ses propres attributs. |
| **`self`** | Référence à l'instance courante. Premier paramètre de toute méthode d'instance. |
| **`__init__`** | Méthode d'initialisation appelée automatiquement à la création d'une instance. |
| **attribut d'instance** | Variable propre à une instance, créée via `self.nom`. |
| **attribut de classe** | Variable partagée par toutes les instances, déclarée dans le corps de la classe. |
| **méthode d'instance** | Méthode recevant `self`. Accède à l'état de l'instance. |
| **`@classmethod`** | Méthode recevant `cls` (la classe). Utilisée pour les factory methods. |
| **`@staticmethod`** | Méthode sans `self` ni `cls`. Utilitaire logiquement lié à la classe. |
| **héritage** | Mécanisme permettant à une classe d'hériter des attributs et méthodes d'une autre. |
| **sous-classe** | Classe qui hérite d'une autre. Peut surcharger ou étendre ses méthodes. |
| **`super()`** | Accède à la classe parente selon le MRO. Utilisé pour appeler le `__init__` ou une méthode parente. |
| **surcharge (override)** | Redéfinir dans une sous-classe une méthode héritée. |
| **MRO** | Method Resolution Order — ordre dans lequel Python cherche une méthode dans la hiérarchie de classes (algorithme C3). |
| **mixin** | Classe conçue pour ajouter des fonctionnalités via héritage multiple, sans être instanciée seule. |
| **duck typing** | Style Python : un objet est utilisable s'il possède les méthodes requises, quelle que soit sa classe. |
| **dunder** | Double underscore. Les méthodes `__xxx__` sont des méthodes spéciales interprétées par Python. |
| **`__repr__`** | Représentation développeur — utilisée dans le REPL, les logs, et `repr()`. |
| **`__str__`** | Représentation utilisateur — utilisée par `print()` et `str()`. |
| **`@property`** | Transforme une méthode en attribut en lecture (avec setter/deleter optionnels). |
| **name mangling** | `__attr` est renommé en `_Classe__attr` — évite les conflits de nom en héritage. |
| **`__slots__`** | Restreint les attributs autorisés sur une instance. Réduit la consommation mémoire. |
| **ABC** | Abstract Base Class (`abc.ABC`). Classe ne pouvant pas être instanciée directement — force l'implémentation dans les sous-classes. |
| **`@abstractmethod`** | Déclare une méthode abstraite — les sous-classes doivent l'implémenter. |
| **`Protocol`** | Définit un contrat structurel (duck typing formel) vérifié par les outils de type statique. |
| **`@dataclass`** | Décorateur générant automatiquement `__init__`, `__repr__`, `__eq__` à partir des annotations. Ne valide pas les types à l'exécution. |
| **`field(default_factory=...)`** | Fournit un défaut mutable (liste, dict) à un champ de dataclass — appelé une fois par instance, contrairement à un défaut direct qui serait partagé et rejeté par Python (`ValueError`). |
| **`__post_init__`** | Méthode d'une dataclass appelée automatiquement juste après le constructeur généré — sert à calculer un champ dérivé ou valider les données reçues. |
| **`@dataclass(frozen=True)`** | Rend une dataclass immuable après construction — et par conséquent hachable, utilisable comme clé de dict ou élément de set. |
| **`@dataclass(order=True)`** | Ajoute les opérateurs de comparaison (`<`, `<=`, `>`, `>=`) à une dataclass, comparant les champs dans leur ordre de déclaration. |
| **`Enum`** | Classe de base pour une énumération : un ensemble fixe de membres nommés et constants, chacun unique en mémoire (singleton). |
| **`auto()`** | Génère automatiquement une valeur entière croissante pour un membre d'énumération, quand la valeur exacte n'a pas de sens métier. |
| **`@unique`** | Décorateur qui interdit deux membres d'une même énumération de partager une valeur — lève `ValueError` dès l'import si un doublon existe. |
| **`IntEnum` / `StrEnum`** | Variantes d'`Enum` dont les membres sont respectivement des `int` ou des `str` à part entière — compatibles avec du code existant, au prix d'un typage plus lâche (comparaison directe aux valeurs brutes). |
| **`Flag` / `IntFlag`** | Variantes d'`Enum` dont les membres se combinent par opérations sur les bits (`\|`, `&`) — pour représenter des ensembles d'options plutôt qu'une valeur unique. |
| **composition** | Inclure un objet d'une autre classe comme attribut — alternative à l'héritage pour la réutilisation. |
