#cpp #bases #tableaux #chaînes

## Tableaux C-style — identique au C

Déclaration, initialisation, accès par indice, absence de vérification de limites (UB en cas de dépassement), tableaux multidimensionnels : voir [[Bases 06 — Tableaux & chaînes de caractères]] pour le détail complet — la syntaxe ne change pas.

```cpp
int tab[] = {1, 2, 3, 4, 5};
int n = sizeof(tab) / sizeof(tab[0]);   // nombre d'éléments — toujours nécessaire en C-style
```

## `std::array` — alternative moderne (C++11)

```cpp
#include <array>

std::array<int, 5> tab = {1, 2, 3, 4, 5};   // taille fixe, connue à la compilation

tab[0]           // 10 — accès identique à un tableau C
tab.size()        // 5 — taille connue de l'objet lui-même, plus besoin de sizeof/sizeof
tab.at(10)        // ❌ lève une exception (std::out_of_range) — contrairement à tab[10]
```

> [!tip] `std::array` plutôt qu'un tableau C-style
> Même performance (pas d'allocation dynamique, taille fixe), mais connaît sa propre taille (`.size()`), s'intègre aux algorithmes de la STL (voir [[STL Algorithmes — Index des fiches]]), et `.at()` offre un accès vérifié en plus de `[]`. Un tableau C-style reste utile pour l'interopérabilité avec du code C.

## `std::string` — remplace les chaînes C-style

Une chaîne C++ gère elle-même sa mémoire, sa taille, et sa terminaison — plus de tableau de `char` à gérer manuellement.

```cpp
#include <string>

std::string s = "bonjour";
std::string t{"monde"};
std::string vide;                 // chaîne vide, pas de valeur indéterminée

s.length()          // 7 — ou s.size(), équivalent
s + " " + t          // "bonjour monde" — concaténation avec +, pas de strcat
s == "bonjour"        // ✅ compare le contenu, pas l'adresse — contrairement au C
s[0]                  // 'b' — accès par indice comme un tableau
s.substr(0, 3)        // "bon" — sous-chaîne (début, longueur)
s.find("jour")        // 3 — position, ou std::string::npos si absent
```

> [!info] Différence fondamentale avec le C
> `s == "bonjour"` compare le **contenu** en C++ (opérateur surchargé, voir [[Bases C++ 03 — Opérateurs & expressions]]), alors que la même écriture en C comparerait deux adresses de pointeurs. C'est l'un des pièges classiques du portage C → C++.

```cpp
std::string s = "hello";
s += " world";        // concaténation en place — pas de risque de dépassement de tampon
s.append("!");         // équivalent
```

> [!tip] Plus de gestion manuelle de taille
> `std::string` réalloue sa mémoire automatiquement quand elle grandit — les problèmes classiques du C (`strcpy` qui déborde, oubli du `'\0'`, calcul manuel de la taille du buffer) n'existent plus.

## Interopérabilité avec le C : `c_str()`

```cpp
std::string s = "bonjour";
const char* c = s.c_str();   // pointeur C-style, terminé par '\0', valide tant que s existe

printf("%s\n", s.c_str());   // nécessaire pour utiliser une fonction C comme printf
```

> [!warning] Le pointeur de `c_str()` peut devenir invalide
> Si `s` est modifiée ou détruite après l'appel à `c_str()`, le pointeur obtenu devient invalide (dangling pointer). Ne jamais le conserver au-delà de la durée de vie de `s`, ni après une modification de `s`.

## Passer une `std::string` en paramètre

```cpp
void afficher(std::string s);         // ⚠️ copie la chaîne entière à chaque appel
void afficher(const std::string& s);  // ✅ pas de copie, et garantit que s n'est pas modifiée
```

> [!tip] `const std::string&` par défaut
> Comme pour le range-based `for` (voir [[Bases C++ 04 — Conditions & boucles]]), passer une chaîne par référence constante évite une copie coûteuse tout en documentant qu'elle ne sera pas modifiée. Ne passer par valeur que si une copie est réellement nécessaire à l'intérieur de la fonction.

## Prérequis & suite

- [[Bases C++ — Index des fiches]] ← retour à l'index du module
- [[Bases 06 — Tableaux & chaînes de caractères]] ← version C, référence pour le socle commun (tableaux C-style)
- [[Bases C++ 05 — Fonctions]] ← précédent
- [[Bases C++ 09 — Références]] ← approfondit le `const&` utilisé ici pour les paramètres
- [[Bases C++ 07 — Structures (struct)]] ← suite logique
