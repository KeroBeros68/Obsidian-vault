#cpp #stl #sort #comparateurs

## `std::sort` — tri par défaut

```cpp
#include <algorithm>

std::vector<int> v = {5, 2, 8, 1, 9};
std::sort(v.begin(), v.end());   // {1, 2, 5, 8, 9} — croissant, via operator<
```

`std::sort` exige des itérateurs à accès direct (voir [[STL Conteneurs 02 — Itérateurs]]) — fonctionne sur `vector`, `deque`, un tableau C-style, mais pas sur `std::list` (voir [[STL Conteneurs 03 — std::list & std::deque]], qui a sa propre méthode `.sort()`). Complexité O(n log n).

## Comparateur personnalisé

```cpp
std::sort(v.begin(), v.end(), [](int a, int b) {
    return a > b;   // ordre décroissant
});
// {9, 8, 5, 2, 1}
```

Un comparateur est une lambda (voir [[STL Algorithmes 01 — Lambdas]]) — ou tout appelable — qui répond à « `a` doit-il venir avant `b` ? ».

```cpp
struct Personne { std::string nom; int age; };

std::vector<Personne> gens = {{"Bob", 25}, {"Alice", 30}, {"Chloe", 20}};

std::sort(gens.begin(), gens.end(), [](const Personne& a, const Personne& b) {
    return a.age < b.age;   // tri par âge croissant
});
// Chloe (20), Bob (25), Alice (30)
```

## Le comparateur doit définir un ordre strict faible

```cpp
std::sort(v.begin(), v.end(), [](int a, int b) {
    return a <= b;   // ❌ PIÈGE — <= au lieu de <
});
```

> [!warning] `<=` dans un comparateur est un comportement indéterminé
> Un comparateur valide doit renvoyer `false` quand `a` et `b` sont égaux (« `a` ne vient pas strictement avant `b` s'ils sont égaux »). Avec `<=`, `comp(a, a)` renvoie `true` — viole l'exigence d'ordre strict faible que `std::sort` suppose respectée, sans le vérifier. Résultat concret : comportement indéterminé, allant d'un tri incorrect à un plantage, selon l'implémentation de la bibliothèque standard. Toujours utiliser une comparaison **stricte** (`<`, `>`) dans un comparateur.

## `std::stable_sort` — préserver l'ordre relatif des éléments égaux

```cpp
std::vector<Personne> gens = {{"Bob", 25}, {"Alice", 25}, {"Chloe", 20}};

std::stable_sort(gens.begin(), gens.end(), [](const Personne& a, const Personne& b) {
    return a.age < b.age;
});
// Chloe (20), Bob (25), Alice (25) — Bob reste avant Alice, comme dans l'ordre d'origine
```

> [!info] `sort` ne garantit pas cet ordre relatif
> Avec `std::sort` (non stable), deux éléments de même âge pourraient se retrouver dans un ordre différent de celui d'origine — sans que ce soit un bug, juste une garantie que `sort` ne fournit pas. `stable_sort` la fournit, au prix d'une complexité légèrement supérieure en mémoire dans certains cas (généralement O(n log n) également, mais avec une constante plus élevée). Utile dès qu'un second critère de tri implicite (l'ordre d'arrivée) doit être respecté après le premier.

## `std::partial_sort` — trier seulement le début

```cpp
std::vector<int> v = {5, 2, 8, 1, 9, 3};

std::partial_sort(v.begin(), v.begin() + 3, v.end());   // les 3 plus petits, triés, en tête
// v = {1, 2, 3, ...} — le reste après l'indice 3 n'est PAS trié, ordre non spécifié
```

Utile quand seuls les N plus petits/plus grands éléments importent, sans besoin de trier l'ensemble — moins coûteux qu'un `sort` complet suivi d'une troncature.

## Prérequis & suite

- [[STL Algorithmes — Index des fiches]] ← retour à l'index du module
- [[STL Algorithmes 04 — Recherche & test]] ← précédent
- [[STL Conteneurs 02 — Itérateurs]] ← prérequis (itérateurs random access requis)
- [[STL Algorithmes 06 — Transformation & erase-remove idiom]] ← suite logique
