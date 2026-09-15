#cpp #bases #compilation

## Structure minimale d'un programme C++

```cpp
#include <iostream>      // en-tête standard C++ (sans extension .h)

int main() {
    std::cout << "Hello\n";
    return 0;            // code de retour au système (0 = succès)
}
```

`main` est le point d'entrée, comme en C. Contrairement au C, `main()` sans paramètre est équivalent à `main(void)` — pas besoin de préciser `void`.

> [!info] `std::cout` plutôt que `printf`
> `<iostream>` fournit les flux `std::cin`/`std::cout`/`std::cerr`. Voir [[Bases C++ 08 — Entrées & sorties (iostream)]] pour le détail — `printf`/`scanf` restent utilisables (via `<cstdio>`) mais ne sont pas idiomatiques en C++.

## Compiler avec g++

```bash
g++ fichier.cpp -o mon_programme    # compile et produit l'exécutable
./mon_programme                     # exécuter
```

## Options courantes

| Option | Rôle |
|--------|------|
| `-Wall` | Active la plupart des avertissements |
| `-Wextra` | Avertissements supplémentaires |
| `-Werror` | Traite les avertissements comme des erreurs |
| `-g` | Inclut les infos de debug (gdb) |
| `-O2` | Optimisation niveau 2 |
| `-std=c++17` | Force le standard (c++11, c++14, c++17, c++20, c++23...) |
| `-o nom` | Nomme l'exécutable produit |

```bash
g++ -Wall -Wextra -Werror -g -std=c++20 fichier.cpp -o prog   # ✅ invocation recommandée
```

> [!tip] Toujours préciser `-std=`
> Sans cette option, le compilateur retient un standard par défaut qui varie selon la version de g++/clang++ installée. Fixer explicitement le standard rend la compilation reproductible d'une machine à l'autre.

## `namespace std`

Toutes les entités de la bibliothèque standard (`cout`, `string`, `vector`...) vivent dans le namespace `std`, pour éviter les collisions de noms avec le code utilisateur.

```cpp
#include <iostream>

int main() {
    std::cout << "Sans using\n";        // ✅ toujours correct

    using namespace std;                 // importe tout le namespace std
    cout << "Avec using namespace\n";    // fonctionne, mais...

    return 0;
}
```

> [!warning] Éviter `using namespace std;` dans un en-tête (`.hpp`)
> Ce `using` se propage à tout fichier qui inclut l'en-tête, et peut provoquer des collisions de noms imprévisibles dans un gros projet. Le confiner à un fichier `.cpp`, ou préférer des `using std::cout;` ciblés, limite les dégâts. `std::` explicite reste la pratique la plus sûre.

## Compilation multi-fichiers

Les en-têtes C++ utilisent classiquement `.hpp` (convention, pas une règle du langage — `.h` fonctionne aussi).

```
projet/
├── main.cpp
├── calcul.cpp
└── calcul.hpp
```

```cpp
// calcul.hpp — déclarations publiques
#pragma once                      // évite les inclusions multiples (voir plus bas)
int addition(int a, int b);

// calcul.cpp — définitions
#include "calcul.hpp"
int addition(int a, int b) { return a + b; }

// main.cpp
#include <iostream>
#include "calcul.hpp"
int main() { std::cout << addition(2, 3) << "\n"; }
```

```bash
g++ -Wall -g -std=c++20 main.cpp calcul.cpp -o projet   # compiler tous les .cpp ensemble
```

> [!tip] `#pragma once` plutôt que les include guards C
> Le C utilise classiquement `#ifndef HEADER_H` / `#define HEADER_H` / `#endif` pour éviter qu'un en-tête soit inclus deux fois dans la même unité de compilation. `#pragma once` fait la même chose en une ligne. Non standardisé officiellement, mais supporté par tous les compilateurs majeurs (GCC, Clang, MSVC) — usage très répandu en C++.

## Étapes de compilation

```
source.cpp → [préprocesseur] → source étendu
           → [compilateur]    → fichier objet (.o)
           → [éditeur de liens (ld)] → exécutable
```

Identique au C : le préprocesseur traite les directives `#`, le compilateur produit du code objet, l'éditeur de liens assemble le tout. La différence C++ se joue surtout à l'étape de compilation (surcharge de fonctions, templates, espaces de noms résolus ici).

## Cas particuliers

> [!warning] `.c` compilé en mode C, pas C++
> `g++` compile un fichier `.c` comme du C++ implicitement selon son extension réelle détectée par certains outils, mais la convention stricte est : extension `.cpp`/`.cc`/`.cxx` pour du C++, `.c` pour du C. Mélanger les deux dans un même projet nécessite `extern "C"` pour appeler du code C depuis du C++ (nom mangling différent) — détaillé dans une fiche ultérieure sur l'interopérabilité C/C++.

> [!info] Pas de `void` dans une liste de paramètres vide
> ```cpp
> int f();       // ✅ C++ : fonction sans paramètre
> int f(void);   // ✅ valide aussi (hérité du C), mais redondant en C++
> ```
> En C, `int f()` a un sens différent (paramètres non spécifiés) — un piège classique lors du portage de code C vers C++.

## Prérequis & suite

- [[Bases C++ — Index des fiches]] ← retour à l'index du module
- [[Bases 01 — Compilation & structure d'un programme]] ← version C, pour le contraste direct
- [[Bases C++ 02 — Variables, types & auto]] ← suite logique
