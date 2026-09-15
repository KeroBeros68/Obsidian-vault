#cpp #bases #conditions #boucles

## if / else, switch, while, do...while, for classique

Syntaxe identique au C — voir [[Bases 04 — Conditions & boucles]] pour le détail complet (`switch` limité aux entiers/`char`, piège du `break` manquant, `do...while` exécuté au moins une fois, `for` classique à trois clauses optionnelles, `break`/`continue` limités à la boucle englobante).

```cpp
if (x > 0) {
    std::cout << "positif\n";
} else if (x < 0) {
    std::cout << "négatif\n";
} else {
    std::cout << "zéro\n";
}

for (int i = 0; i < 10; i++) {
    std::cout << i << "\n";
}
```

## Instruction d'initialisation dans `if` et `switch` (C++17)

```cpp
#include <map>
std::map<std::string, int> ages{{"Alice", 30}};

if (auto it = ages.find("Alice"); it != ages.end()) {
    std::cout << it->second << "\n";   // it visible seulement dans ce if/else
} else {
    std::cout << "introuvable\n";
}
```

`it` est déclarée dans l'instruction `if` elle-même et n'existe que dans son bloc (y compris le `else`) — évite de polluer la portée englobante avec une variable qui ne sert qu'au test.

```cpp
switch (auto code = calculerCode(); code) {
    case 1: /* ... */ break;
    default: /* ... */
}
```

> [!info] Sans équivalent en C
> Le C ne permet pas cette syntaxe `if (init; condition)` — c'est une addition C++17 pensée pour limiter la portée des variables temporaires utilisées uniquement pour un test.

## Range-based `for` (C++11)

```cpp
#include <vector>
std::vector<int> nombres{1, 2, 3, 4, 5};

for (int n : nombres) {          // copie chaque élément dans n
    std::cout << n << " ";
}

for (const int& n : nombres) {   // ✅ référence const — pas de copie, pas de modification
    std::cout << n << " ";
}

for (int& n : nombres) {         // référence non-const — permet de modifier l'élément
    n *= 2;
}
```

Parcourt directement les éléments d'un conteneur ou d'un tableau, sans indice ni condition d'arrêt à écrire — le pendant C++ le plus direct de `for x in liste:` en Python. N'existe pas en C.

> [!tip] Quelle forme choisir
> `const auto&` (voir [[Bases C++ 02 — Variables, types & auto]]) est le choix par défaut le plus sûr et le plus performant : pas de copie inutile, pas de risque de modifier accidentellement l'élément. Ne passer par une copie (`auto n`) ou une référence non-const (`auto&`) que si c'est explicitement nécessaire — la notion de référence est détaillée dans [[Bases C++ 09 — Références]].

```cpp
int tableau[] = {10, 20, 30};
for (const auto& x : tableau) {   // fonctionne aussi sur un tableau C-style
    std::cout << x << " ";
}
```

## Valeurs de vérité

```cpp
bool ok = true;
if (ok)          // ✅ condition directement sur un bool natif
if (n != 0)       // pour un entier, comparaison explicite recommandée
if (ptr != nullptr)  // pour un pointeur — voir Bases C++ 02 pour nullptr

if (x = 5)        // ❌ toujours vrai : affectation, pas comparaison — même piège qu'en C
if (x == 5)        // ✅
```

> [!warning] Le piège de l'affectation dans une condition existe toujours
> Identique au C : `if (x = 5)` compile et vaut toujours vrai. Certains compilateurs (`-Wall`) avertissent sur ce cas précis (`-Wparentheses`) — ne jamais désactiver cet avertissement.

## Prérequis & suite

- [[Bases C++ — Index des fiches]] ← retour à l'index du module
- [[Bases 04 — Conditions & boucles]] ← version C, référence pour la syntaxe commune
- [[Bases C++ 03 — Opérateurs & expressions]] ← précédent
- [[Bases C++ 05 — Fonctions]] ← suite logique
