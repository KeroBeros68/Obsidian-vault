#cpp #moderne #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **`consteval`** | Qualifie une « fonction immédiate », évaluable uniquement à la compilation — appel avec un argument non constant = erreur de compilation. |
| **coroutine** | Fonction pouvant se suspendre (`co_yield`/`co_await`) et reprendre son exécution plus tard, base de la génération paresseuse et de la programmation asynchrone. |
| **évaluation paresseuse (lazy)** | Calcul différé jusqu'au moment où une valeur est réellement consommée, sans conteneur intermédiaire matérialisé. |
| **fonction `constexpr`** | Fonction évaluable à la compilation si ses arguments le sont, sinon exécutée normalement à l'exécution. Voir [[C++ Moderne 04 — constexpr & consteval]]. |
| **`if constexpr`** | Branchement conditionnel résolu à la compilation ; la branche non retenue n'est pas compilée. |
| **module C++ (C++20)** | Unité de compilation alternative à `#include`, compilée une fois et importée (`import`), avec contrôle explicite de ce qui est exporté. Voir [[C++ Moderne 06 — Aperçu Modules & Coroutines (C++20)]]. |
| **pattern `overload`** | Idiome combinant plusieurs lambdas en un seul objet via héritage multiple, pour fournir un visiteur par type à `std::visit`. |
| **`promise_type`** | Type interne définissant le comportement d'une coroutine (comment elle produit des valeurs, se termine, gère les erreurs). |
| **range** | Tout type exposant `begin()`/`end()` de façon cohérente, accepté directement par les algorithmes `std::ranges::*`. Voir [[C++ Moderne 05 — Ranges (C++20)]]. |
| **`std::bad_optional_access`** | Exception levée par `optional::value()` sur un `optional` vide. |
| **`std::get<T>`/`std::get<i>`** | Accède à la valeur d'un `variant` (ou `tuple`/`pair`), en vérifiant le type ou l'index. |
| **`std::holds_alternative<T>`** | Teste si un `variant` contient actuellement le type `T`. |
| **`std::nullopt`** | Valeur constante représentant l'absence dans un `std::optional`. |
| **`std::optional<T>`** | Type stockant soit une valeur de type `T`, soit son absence explicite (`std::nullopt`) — remplace les valeurs sentinelles ambiguës. Voir [[C++ Moderne 01 — std::optional]]. |
| **`std::span<T>`** | Généralisation de `string_view` à toute séquence contiguë d'un type `T` quelconque (C++20). |
| **`std::string_view`** | Vue non-possédante (pointeur + longueur) sur une séquence de caractères existante, sans allocation. Voir [[C++ Moderne 03 — std::string_view & std::span]]. |
| **`std::variant<Types...>`** | Union type-safe, stockant exactement une valeur parmi un ensemble fixe de types, avec suivi du type actif. Voir [[C++ Moderne 02 — std::variant]]. |
| **`std::visit`** | Applique un appelable au type actif d'un `variant`, sans `switch` manuel ni coût de vtable. |
| **vue (`std::views`)** | Transformation paresseuse et non-possédante sur un range, composable avec l'opérateur `\|`. |
