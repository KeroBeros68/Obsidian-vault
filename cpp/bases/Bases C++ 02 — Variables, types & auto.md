#cpp #bases #types #variables

## Types primitifs

| Type | Taille (64 bits) | Remarque |
|------|-----------------|----------|
| `bool` | 1 octet | Type natif — `true`/`false` (en C, un entier via `<stdbool.h>`) |
| `char` | 1 octet | -128 à 127 (ou 0 à 255) |
| `int` | 4 octets | -2 147 483 648 à 2 147 483 647 |
| `unsigned int` | 4 octets | 0 à 4 294 967 295 |
| `long` | 8 octets (Linux) | ±9.2 × 10¹⁸ |
| `float` | 4 octets | ~7 chiffres significatifs |
| `double` | 8 octets | ~15 chiffres significatifs |
| `size_t` | 8 octets | 0 à SIZE_MAX — pour les tailles |

Mêmes types machine qu'en C (même ABI), mais `bool` est un type à part entière plutôt qu'un entier réinterprété.

## Déclaration et initialisation

```cpp
int x;              // déclaration — valeur indéterminée ⚠️ (comme en C)
int y = 10;         // initialisation "à la C" ✅
int z(10);          // initialisation directe (parenthèses)
int w{10};           // initialisation uniforme (accolades) ✅ recommandée en C++ moderne
bool actif = true;
```

> [!tip] Préférer l'initialisation uniforme `{}`
> ```cpp
> int a{3.14};    // ❌ erreur de compilation — conversion réductrice (narrowing) interdite
> int b = 3.14;   // ✅ compile silencieusement, b vaut 3 — perte de précision non signalée
> ```
> Les accolades `{}` refusent les conversions qui perdent de l'information, contrairement à `=` ou `()`. C'est le style recommandé en C++ moderne (voir aussi le « most vexing parse » évité par `{}` — une fiche C++ Moderne y reviendra en détail).

## `auto` — déduction de type

```cpp
auto x = 42;        // int
auto y = 3.14;       // double
auto z = 'A';        // char
auto s = std::string{"bonjour"};  // std::string, pas juste "bonjour" (voir Bases C++ 06)
auto n = 10L;         // long — le suffixe compte dans la déduction

auto liste = {1, 2, 3};  // ⚠️ std::initializer_list<int>, rarement l'intention
```

Le type est déduit à la compilation à partir de l'expression d'initialisation — `auto` n'est pas un typage dynamique comme en Python : le type reste fixé une fois pour toutes, seule sa saisie est allégée.

> [!warning] `auto` exige une initialisation
> ```cpp
> auto x;        // ❌ erreur de compilation — rien à déduire
> auto y = 0;    // ✅
> ```

> [!info] Quand utiliser `auto`
> Utile quand le type est long ou évident dans le contexte (itérateurs, résultats de templates), à éviter quand il nuit à la lisibilité (`auto resultat = calculer();` cache ce que retourne `calculer`).

## `const` et `constexpr`

```cpp
const int MAX = 100;         // constante — valeur non modifiable, connue à l'exécution ou la compilation
constexpr int TAILLE = 256;  // constante évaluée obligatoirement à la compilation

int tableau[TAILLE];         // ✅ constexpr utilisable pour une taille de tableau statique
int n = calculer();
const int LIMITE = n;        // ✅ valide — const n'exige pas une valeur connue à la compilation
constexpr int LIMITE2 = n;   // ❌ erreur si n n'est pas lui-même constexpr
```

> [!info] `const` vs `constexpr`
> `const` promet seulement « je ne serai pas modifié après initialisation ». `constexpr` promet en plus « ma valeur est connue à la compilation » — condition nécessaire pour une taille de tableau statique, un `case` de `switch`, ou un paramètre de template.

## `nullptr`

```cpp
int* p = nullptr;   // ✅ C++11 — pointeur nul, type sûr
int* q = NULL;       // fonctionne (hérité du C) mais NULL est souvent juste 0
int* r = 0;           // ⚠️ compile, mais ambigu avec un entier dans une surcharge
```

> [!tip] `nullptr` plutôt que `NULL`
> `nullptr` a son propre type (`std::nullptr_t`), ce qui évite les ambiguïtés de résolution de surcharge entre un pointeur et un entier — un problème réel avec `NULL`/`0` dès qu'une fonction est surchargée pour les deux (voir [[Bases C++ 05 — Fonctions]]).

## Conversion de types

```cpp
int i = 3;
double d = i;                    // conversion implicite int → double ✅

double pi = 3.14;
int n1 = (int)pi;                 // cast à la C — fonctionne, mais peu explicite
int n2 = static_cast<int>(pi);    // ✅ équivalent, idiomatique en C++ — n2 = 3 (troncature)

int a = 5, b = 2;
double r = static_cast<double>(a) / b;  // ✅ 2.5 — caster avant la division
double r2 = a / b;                       // ❌ 2.0 — division entière d'abord
```

> [!tip] `static_cast` plutôt que le cast C-style
> Le cast `(type)valeur` hérité du C peut silencieusement faire n'importe quoi (conversion numérique, retrait de `const`, réinterprétation de pointeur...). `static_cast` restreint la conversion aux cas sûrs et documente l'intention ; les cas dangereux exigent `const_cast` ou `reinterpret_cast` explicitement — détaillés dans une fiche ultérieure sur les conversions.

## `sizeof`

```cpp
sizeof(int)        // taille en octets du type
sizeof(x)          // taille en octets de la variable x
```

Identique au C — retourne un `size_t`, utilisable dans une expression `constexpr`.

## Prérequis & suite

- [[Bases C++ — Index des fiches]] ← retour à l'index du module
- [[Bases 02 — Variables, types & constantes]] ← version C, pour le contraste direct
- [[Bases C++ 01 — Compilation & structure d'un programme]] ← précédent
- [[Bases C++ 03 — Opérateurs & expressions]] ← suite logique
