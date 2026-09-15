#cpp #poo #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **classe** | Type composite regroupant données (membres) et comportements (méthodes) ; `private` par défaut. Voir [[POO C++ 01 — Classes & Objets]]. |
| **objet / instance** | Variable dont le type est une classe ; chaque objet possède son propre exemplaire des membres non `static`. |
| **constructeur** | Méthode spéciale appelée automatiquement à la création d'un objet, même nom que la classe, sans type de retour. Voir [[POO C++ 02 — Constructeurs & Destructeurs]]. |
| **liste d'initialisation** | Syntaxe `Ctor(...) : membre(valeur) {}` qui construit directement les membres avec leur valeur finale ; obligatoire pour `const` et les références. |
| **constructeur par défaut** | Constructeur sans paramètre ; généré implicitement par le compilateur, sauf si un autre constructeur est défini. |
| **constructeur délégant** | Constructeur qui appelle un autre constructeur de la même classe dans sa liste d'initialisation (C++11). |
| **`explicit`** | Empêche un constructeur à un paramètre de servir de conversion implicite. |
| **destructeur** | Méthode `~NomClasse()` appelée automatiquement à la fin de vie d'un objet ; base du RAII. |
| **RAII** | *Resource Acquisition Is Initialization* — lier la durée de vie d'une ressource à celle d'un objet, libérée automatiquement par son destructeur. Détaillé dans [[Mémoire moderne C++ — Index des fiches]]. |
| **constructeur de copie** | `NomClasse(const NomClasse&)` — appelé à la création d'un objet à partir d'un autre. Voir [[POO C++ 03 — Constructeur par copie & opérateur d'affectation]]. |
| **copie superficielle (shallow copy)** | Copie membre à membre par défaut ; copie un pointeur sans copier ce qu'il pointe. |
| **copie profonde (deep copy)** | Copie qui duplique aussi la ressource pointée, pas seulement le pointeur. |
| **opérateur d'affectation par copie** | `operator=(const NomClasse&)` — appelé sur un objet déjà existant. Doit se protéger de l'auto-affectation. |
| **Rule of Three** | Règle empirique : destructeur, constructeur de copie et opérateur d'affectation doivent presque toujours être définis ensemble. |
| **Rule of Five** | Extension de la Rule of Three avec le constructeur et l'opérateur d'affectation par déplacement (C++11). |
| **`= delete`** | Marque une méthode générée implicitement comme explicitement interdite (ex. interdire la copie). |
| **encapsulation** | Restreindre l'accès aux données internes d'une classe pour garantir des invariants, via `public`/`private`/`protected`. Voir [[POO C++ 04 — Encapsulation]]. |
| **invariant** | Propriété qu'un objet garantit toujours vraie entre deux appels de méthode. |
| **accesseur (getter)** | Méthode retournant la valeur d'un membre privé. |
| **mutateur (setter)** | Méthode modifiant un membre privé, généralement après validation. |
| **membre statique** | Membre partagé par tous les objets de la classe, un seul exemplaire en mémoire. Voir [[POO C++ 05 — Membres statiques]]. |
| **méthode statique** | Méthode sans `this`, appelable via la classe sans créer d'objet. |
| **`this`** | Pointeur implicite vers l'objet courant dans une méthode non statique. Voir [[POO C++ 06 — this]]. |
| **fluent interface** | Style d'API où chaque méthode retourne `*this` par référence pour permettre le chaînage d'appels. |
| **`friend`** | Déclaration donnant à une fonction ou une classe externe l'accès aux membres `private`/`protected`. Voir [[POO C++ 07 — friend]]. |
| **foncteur** | Objet dont la classe définit `operator()`, utilisable comme une fonction tout en gardant un état interne. Voir [[POO C++ 08 — Surcharge d'opérateurs]]. |
| **résolution de portée `::`** | Opérateur indiquant à quelle classe (ou quel namespace) appartient une définition, ex. `Personne::afficher`. |
