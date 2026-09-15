#cpp #stl #pair #tuple

## `std::pair` — deux valeurs de types différents

```cpp
#include <utility>

std::pair<std::string, int> p{"Alice", 30};
p.first     // "Alice"
p.second     // 30

auto p2 = std::make_pair("Bob", 25);   // déduction automatique des types
```

Exactement le `Paire<T1, T2>` esquissé en [[Templates C++ 02 — Class templates]], mais la version réelle de la bibliothèque standard. `std::map` (voir [[STL Conteneurs 04 — std::map & std::unordered_map]]) stocke en interne ses éléments sous forme de `std::pair<const Cle, Valeur>`.

## Déballer un `pair` avec les structured bindings (C++17)

```cpp
auto [nom, age] = p;   // équivalent à : auto nom = p.first; auto age = p.second;
std::cout << nom << " a " << age << " ans\n";
```

Déjà utilisé sans le nommer en [[STL Conteneurs 04 — std::map & std::unordered_map]] (`for (const auto& [nom, age] : ages)`) — les structured bindings fonctionnent sur tout type exposant une interface compatible `pair`/`tuple`, y compris les paires générées par le parcours d'une `map`.

## Comparer des `pair`

```cpp
std::pair<int, std::string> a{1, "z"};
std::pair<int, std::string> b{1, "a"};

a < b   // false — comparaison lexicographique : first d'abord (égaux ici), puis second ("z" > "a")
```

> [!tip] Tri par plusieurs critères sans écrire de comparateur
> `pair` (et `tuple`) implémente déjà `<`/`==`/... par comparaison lexicographique champ par champ — trier un `std::vector<std::pair<int,std::string>>` avec `std::sort` (voir [[STL Algorithmes — Index des fiches]]) trie automatiquement d'abord sur `first`, puis sur `second` en cas d'égalité, sans écrire de fonction de comparaison.

## `std::tuple` — généralisation à N valeurs

```cpp
#include <tuple>

std::tuple<std::string, int, double> t{"Alice", 30, 1.75};

std::get<0>(t)    // "Alice" — accès par index (à la compilation)
std::get<1>(t)     // 30
std::get<2>(t)      // 1.75

auto t2 = std::make_tuple("Bob", 25, 1.80);
```

```cpp
std::get<std::string>(t)   // "Alice" — accès par TYPE, si ce type n'apparaît qu'une seule fois dans le tuple
```

## Déballer un `tuple`

```cpp
auto [nom, age, taille] = t;   // structured bindings — même mécanisme que pour pair
std::cout << nom << ", " << age << ", " << taille << "\n";
```

```cpp
std::string nom;
int age;
std::tie(nom, age, std::ignore) = t;   // ✅ alternative pré-C++17 — std::ignore ignore un champ
```

> [!info] `std::tie` avant les structured bindings
> Avant C++17, `std::tie` était la façon habituelle de déballer un `tuple` dans des variables déjà existantes (les structured bindings créent toujours de *nouvelles* variables). `std::ignore` permet d'ignorer explicitement un champ dont la valeur ne sert pas — utile quand seule une partie du `tuple` est exploitée.

## Retourner plusieurs valeurs depuis une fonction

```cpp
std::tuple<bool, int, std::string> analyser(const std::string& entree) {
    if (entree.empty()) return {false, 0, "vide"};
    return {true, entree.length(), "ok"};
}

auto [succes, longueur, message] = analyser("bonjour");   // ✅ déballage direct du retour
```

> [!tip] `tuple`/`pair` + structured bindings, l'alternative moderne à un paramètre de sortie
> Avant C++17, retourner plusieurs valeurs passait souvent par des paramètres de sortie (`void f(int& resultat1, std::string& resultat2)`), moins lisible qu'un vrai retour. `std::tuple`/`std::pair` combiné aux structured bindings donne une syntaxe d'appel aussi claire qu'un retour simple, tout en retournant plusieurs valeurs distinctes.

## Prérequis & suite

- [[STL Conteneurs — Index des fiches]] ← retour à l'index du module
- [[STL Conteneurs 05 — std::set & std::unordered_set]] ← précédent
- [[Templates C++ 02 — Class templates]] ← prérequis (`Paire<T1, T2>`, préfiguration de `std::pair`)
- [[Templates C++ 05 — Variadic templates]] ← prérequis conceptuel (`tuple` généralise `pair` via un pack de types)
- [[STL Conteneurs 07 — Choisir le bon conteneur]] ← suite logique, dernière fiche du module
