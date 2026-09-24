#cpp #bases #glossaire #référence

Termes propres au C++ introduits dans ce module — pour le socle commun avec le C (variable locale/globale, `static`, `extern`, `sizeof`, padding, UB, préprocesseur...), voir [[Bases — Glossaire]].

| Terme | Définition |
|-------|-----------|
| **`#pragma once`** | Directive de préprocesseur évitant l'inclusion multiple d'un en-tête — alternative courante aux include guards `#ifndef`/`#define`/`#endif` du C. |
| **`auto`** | Déduction du type d'une variable à partir de son expression d'initialisation, à la compilation. Voir [[Bases C++ 02 — Variables, types & auto]]. |
| **`c_str()`** | Méthode de `std::string` retournant un pointeur C-style (`const char*`) terminé par `'\0'`, pour l'interopérabilité avec des fonctions C. |
| **`constexpr`** | Qualificatif garantissant qu'une valeur est connue à la compilation — plus fort que `const`. |
| **dangling reference** | Référence (ou pointeur) vers un objet déjà détruit — équivalent C++ du pointeur pendouillant en C. |
| **initialisation uniforme** | Syntaxe `Type v{...}` qui refuse les conversions réductrices (narrowing), contrairement à `=` ou `()`. |
| **`inline`** | Suggestion au compilateur de substituer l'appel par le corps de la fonction ; permet aussi de définir une fonction dans un en-tête sans erreur de symbole dupliqué à l'édition de liens. |
| **manipulateur (`<iomanip>`)** | Objet comme `std::setw`, `std::setprecision`, `std::fixed` qui modifie le formatage d'un flux ; l'effet persiste jusqu'à changement explicite. |
| **`namespace`** | Espace de noms regroupant des identifiants pour éviter les collisions (`std::cout`). |
| **narrowing** | Conversion qui perd de l'information (`double` → `int` tronqué). Interdite silencieusement en initialisation uniforme `{}`. |
| **`nullptr`** | Littéral de pointeur nul typé (`std::nullptr_t`), remplace `NULL`/`0` pour éviter les ambiguïtés de surcharge. |
| **paramètre par défaut** | Valeur utilisée pour un paramètre de fonction non fourni à l'appel ; doit être placé en fin de liste de paramètres. |
| **range-based `for`** | Syntaxe `for (const auto& x : conteneur)` qui parcourt directement les éléments, sans indice. C++11. |
| **référence** | Alias d'une variable existante (`int&`) : pas un objet séparé, ne peut être ni nulle ni réassignée à un autre objet. Voir [[Bases C++ 09 — Références]]. |
| **référence rvalue** | Second type de référence (`T&&`, C++11), liée aux valeurs temporaires — base du move semantics. Détaillé dans [[Mémoire moderne C++ — Index des fiches]]. |
| **résolution de surcharge** | Mécanisme du compilateur qui choisit, à la compilation, quelle version surchargée appeler selon les arguments fournis. |
| **`static_cast`** | Conversion de type explicite et restreinte aux cas sûrs, préférée au cast C-style `(type)valeur`. |
| **`std::array`** | Tableau de taille fixe de la bibliothèque standard, connaissant sa propre taille (`.size()`), alternative moderne au tableau C-style. |
| **`std::cin` / `std::cout` / `std::cerr`** | Flux d'entrée standard, de sortie standard, et d'erreur, de `<iostream>` — remplacent `scanf`/`printf`/`stderr`. |
| **`std::string`** | Type de chaîne de la bibliothèque standard, gérant sa mémoire et sa taille automatiquement — remplace le tableau de `char` terminé par `'\0'`. |
| **`struct` vs `class`** | Techniquement identiques en C++ ; seule différence : membres `public` par défaut pour `struct`, `private` par défaut pour `class`. |
| **surcharge (overloading)** | Plusieurs fonctions partageant le même nom, distinguées par leur liste de paramètres. Résolue à la compilation. Voir [[Bases C++ 05 — Fonctions]]. |
