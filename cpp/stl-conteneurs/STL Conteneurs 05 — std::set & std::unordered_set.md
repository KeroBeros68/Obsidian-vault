#cpp #stl #set #unordered_set

## `std::set` — ensemble ordonné de valeurs uniques

```cpp
#include <set>

std::set<int> s = {5, 1, 3, 1, 4};   // les doublons sont silencieusement ignorés
for (int x : s) std::cout << x << " ";   // 1 3 4 5 — trié, sans doublon
```

Même structure interne que `std::map` (voir [[STL Conteneurs 04 — std::map & std::unordered_map]]) — un arbre équilibré — mais sans valeur associée : `set` ne stocke que des clés, chacune unique, toujours itérées dans l'ordre.

## `std::unordered_set` — par hachage

```cpp
#include <unordered_set>

std::unordered_set<int> s = {5, 1, 3, 1, 4};
for (int x : s) std::cout << x << " ";   // ordre non garanti, mais toujours sans doublon
```

Même relation que `map`/`unordered_map` : recherche/insertion/suppression en O(1) moyen contre O(log n) pour `set`, au prix de la perte de l'ordre d'itération.

## Cas d'usage central : tester une appartenance rapidement

```cpp
std::vector<int> v = {10, 20, 30, 40, 50};
bool present = std::find(v.begin(), v.end(), 30) != v.end();   // O(n) — parcourt tout le vector

std::unordered_set<int> s = {10, 20, 30, 40, 50};
bool present2 = s.contains(30);   // O(1) en moyenne — direct
```

> [!tip] `set`/`unordered_set` pour un test d'appartenance répété
> Tester si une valeur est présente dans un `std::vector` (voir [[STL Conteneurs 01 — std::vector]]) coûte O(n) à chaque fois, faute de structure adaptée. Convertir la collection en `set`/`unordered_set` une fois, puis tester l'appartenance en O(log n) ou O(1) répétitivement, devient rentable dès que ce test est effectué plusieurs fois.

## `insert()` renvoie le succès de l'insertion

```cpp
std::set<int> s;
auto [it, insere] = s.insert(5);   // structured bindings — voir STL Conteneurs 04

if (insere) {
    std::cout << "5 a été ajouté\n";
} else {
    std::cout << "5 était déjà présent\n";
}
```

`insert()` renvoie une paire `(itérateur vers l'élément, bool)` — le booléen indique si l'insertion a réellement eu lieu (`false` si la valeur était déjà présente, puisque `set` interdit les doublons).

## Dédupliquer une collection

```cpp
std::vector<int> v = {3, 1, 4, 1, 5, 9, 2, 6, 5, 3};
std::set<int> unique(v.begin(), v.end());   // construction directe depuis une paire d'itérateurs — dédoublonne ET trie

std::vector<int> resultat(unique.begin(), unique.end());   // reconvertir en vector si besoin
// resultat = {1, 2, 3, 4, 5, 6, 9}
```

## `multiset`/`unordered_multiset` — aperçu

```cpp
std::multiset<int> ms = {5, 1, 3, 1, 4};   // les doublons sont CONSERVÉS, contrairement à set
for (int x : ms) std::cout << x << " ";      // 1 1 3 4 5
```

Variante autorisant les doublons, plus rarement utilisée que `set`/`unordered_set` — signalée ici pour mémoire, sans développement supplémentaire.

## Cas particuliers

> [!info] Même piège potentiel que `map` : pas d'`operator[]`
> `set` n'a pas d'`operator[]` (il n'y a pas de "valeur" à indexer par une clé, juste une présence/absence) — `find()`/`contains()`/`insert()` sont les seules opérations pertinentes, sans le risque d'insertion silencieuse vu avec `map[cle]` en [[STL Conteneurs 04 — std::map & std::unordered_map]].

## Prérequis & suite

- [[STL Conteneurs — Index des fiches]] ← retour à l'index du module
- [[STL Conteneurs 04 — std::map & std::unordered_map]] ← précédent, prérequis direct (structure interne partagée)
- [[STL Conteneurs 01 — std::vector]] ← prérequis (contraste sur le coût d'un test d'appartenance)
- [[STL Conteneurs 06 — std::pair & std::tuple]] ← suite logique
