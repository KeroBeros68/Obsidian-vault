#cpp #templates #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **clause `requires`** | Syntaxe exprimant une ou plusieurs contraintes de concept sur un template. |
| **concept (C++20)** | Prédicat évalué à la compilation contraignant les types acceptés par un template, et produisant des erreurs de compilation lisibles. Voir [[Templates C++ 07 — Concepts (C++20)]]. |
| **CTAD (Class Template Argument Deduction)** | Déduction automatique du/des paramètres de type d'une classe template à partir de son constructeur (C++17). Voir [[Templates C++ 02 — Class templates]]. |
| **déduction de type** | Mécanisme par lequel le compilateur détermine `T` d'après les arguments fournis à l'appel, sans que le programmeur le précise. |
| **fold expression** | Syntaxe C++17 dépliant un pack de paramètres en une expression combinée (`(args + ...)`), sans récursion manuelle. |
| **instanciation** | Génération à la compilation du code concret d'un template pour un type/une valeur donnée. |
| **pack de paramètres** | Ensemble de zéro, un ou plusieurs types/valeurs représenté par `typename... Args`. Voir [[Templates C++ 05 — Variadic templates]]. |
| **paramètre de type** | Paramètre de template représentant un type quelconque (`typename T`). Voir [[Templates C++ 01 — Function templates]]. |
| **paramètre non-type** | Paramètre de template représentant une valeur (généralement entière) connue à la compilation, ex. `int N`. Voir [[Templates C++ 04 — Paramètres non-type & templates à plusieurs paramètres]]. |
| **perfect forwarding** | Technique consistant à transmettre des arguments à une autre fonction en préservant fidèlement leur catégorie de valeur, via `T&&` + `std::forward`. |
| **reference collapsing** | Règles de réduction appliquées quand la déduction produit une « référence de référence » (`& &`, `& &&`, `&& &` → `&` ; `&& &&` → `&&`). |
| **référence universelle (forwarding reference)** | `T&&` dans un contexte de déduction de template (ou `auto&&`) : se lie à une lvalue ou une rvalue selon l'argument, contrairement à une vraie référence rvalue à type fixe. Voir [[Templates C++ 06 — Perfect forwarding]]. |
| **requires-expression** | Expression `requires(T a) { ... }` définissant ce qu'un type doit supporter pour satisfaire un concept. |
| **`sizeof...`** | Opérateur donnant le nombre d'éléments d'un pack de paramètres, à la compilation. |
| **spécialisation partielle** | Implémentation dédiée pour une famille de types (`Boite<T*>`) ; réservée aux class templates, interdite pour les function templates. |
| **spécialisation totale** | Implémentation entièrement dédiée d'un template pour un type précis (`template<> class Boite<bool>`). Voir [[Templates C++ 03 — Spécialisation]]. |
| **`std::forward`** | Transmet un argument en préservant sa catégorie de valeur d'origine (lvalue reste lvalue, rvalue reste rvalue) — cœur du perfect forwarding. |
| **template** | Mécanisme de généricité du C++ : un modèle de fonction ou de classe paramétré par un ou plusieurs types/valeurs, instancié à la compilation pour chaque usage concret. |
