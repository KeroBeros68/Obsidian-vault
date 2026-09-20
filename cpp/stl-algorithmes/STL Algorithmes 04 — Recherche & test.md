#cpp #stl #algorithm #recherche

## `std::find` — recherche linéaire générique

```cpp
#include <algorithm>

std::vector<int> v = {10, 20, 30, 40};
auto it = std::find(v.begin(), v.end(), 30);

if (it != v.end()) {
    std::cout << "trouvé, position : " << std::distance(v.begin(), it) << "\n";
} else {
    std::cout << "absent\n";
}
```

`std::find` prend deux itérateurs (voir [[STL Conteneurs 02 — Itérateurs]]) délimitant une plage, et une valeur à chercher — fonctionne sur **n'importe quel** conteneur exposant des itérateurs d'entrée, pas seulement `vector`.

> [!info] O(n), contrairement à `map::find`/`set::find`
> `std::find` parcourt la plage élément par élément, sans hypothèse sur son organisation — O(n) dans tous les cas. Les méthodes `.find()` propres à `std::map`/`std::set` (voir [[STL Conteneurs 04 — std::map & std::unordered_map]]) exploitent leur structure interne (arbre ou table de hachage) pour un coût bien meilleur — préférer `m.find(cle)` à `std::find(m.begin(), m.end(), ...)` sur un conteneur associatif.

## `std::find_if` — recherche par prédicat

```cpp
std::vector<int> v = {1, 4, 7, 8, 10};

auto it = std::find_if(v.begin(), v.end(), [](int x) {
    return x % 2 == 0;   // premier élément pair
});

if (it != v.end()) std::cout << *it;   // 4
```

Combine `std::find` avec une lambda (voir [[STL Algorithmes 01 — Lambdas]]) : trouve le premier élément satisfaisant une condition arbitraire, plutôt qu'une égalité exacte.

## `std::count` et `std::count_if`

```cpp
std::vector<int> v = {1, 2, 2, 3, 2, 4};

std::count(v.begin(), v.end(), 2);            // 3 — occurrences de la valeur 2
std::count_if(v.begin(), v.end(), [](int x) {  // occurrences satisfaisant une condition
    return x % 2 == 0;
});                                              // 4 — {2, 2, 2, 4}
```

## `std::all_of`, `std::any_of`, `std::none_of`

```cpp
std::vector<int> v = {2, 4, 6, 8};

std::all_of(v.begin(), v.end(), [](int x) { return x % 2 == 0; });    // true — tous pairs
std::any_of(v.begin(), v.end(), [](int x) { return x > 5; });          // true — au moins un > 5
std::none_of(v.begin(), v.end(), [](int x) { return x < 0; });          // true — aucun négatif
```

> [!tip] Plus expressif qu'une boucle manuelle
> ```cpp
> bool tousPairs = true;
> for (int x : v) { if (x % 2 != 0) { tousPairs = false; break; } }   // ⚠️ verbeux
> bool tousPairs2 = std::all_of(v.begin(), v.end(), [](int x) { return x % 2 == 0; });   // ✅
> ```
> `all_of`/`any_of`/`none_of` expriment directement l'intention (« est-ce que tous... », « est-ce qu'au moins un... ») sans réimplémenter la boucle et son drapeau de sortie anticipée à chaque fois.

## `std::for_each` — appliquer une action à chaque élément

```cpp
std::vector<int> v = {1, 2, 3};

std::for_each(v.begin(), v.end(), [](int x) {
    std::cout << x * x << " ";   // 1 4 9
});
```

> [!info] Le plus souvent équivalent à un range-based `for`
> ```cpp
> for (int x : v) { std::cout << x * x << " "; }   // ✅ tout aussi clair, voir Bases C++ 04
> ```
> `std::for_each` devient réellement utile surtout quand la fonction à appliquer existe déjà indépendamment (une fonction nommée, un foncteur réutilisé ailleurs) plutôt qu'une lambda écrite sur place — dans ce dernier cas, le range-based `for` reste généralement plus lisible.

## Prérequis & suite

- [[STL Algorithmes — Index des fiches]] ← retour à l'index du module
- [[STL Algorithmes 01 — Lambdas]] ← prérequis (prédicats passés aux algorithmes)
- [[STL Conteneurs 02 — Itérateurs]] ← prérequis (plage `begin()`/`end()`)
- [[STL Algorithmes 05 — Tri & comparateurs]] ← suite logique
