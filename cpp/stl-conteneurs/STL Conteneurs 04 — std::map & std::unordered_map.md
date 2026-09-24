#cpp #stl #map #unordered_map

## `std::map` — associatif ordonné

```cpp
#include <map>

std::map<std::string, int> ages;
ages["Alice"] = 30;
ages["Bob"] = 25;
ages.insert({"Chloe", 28});

for (const auto& [nom, age] : ages) {   // structured bindings (C++17) — déballe la paire clé/valeur
    std::cout << nom << " : " << age << "\n";
}
// Bob : 25
// Chloe : 28
// Alice : 30    ← itération TOUJOURS dans l'ordre des clés, ici alphabétique
```

`std::map` est implémenté en interne comme un arbre équilibré (typiquement rouge-noir) : insertion, recherche et suppression en **O(log n)**, et itération garantie dans l'ordre des clés — sans action supplémentaire.

## `std::unordered_map` — table de hachage

```cpp
#include <unordered_map>

std::unordered_map<std::string, int> ages;
ages["Alice"] = 30;
ages["Bob"] = 25;

for (const auto& [nom, age] : ages) {
    std::cout << nom << " : " << age << "\n";   // ordre NON garanti, ni stable, ni prévisible
}
```

Implémenté comme une table de hachage : insertion, recherche et suppression en **O(1) en moyenne** (O(n) au pire cas, en cas de collisions massives) — plus rapide en pratique que `map`, mais sans aucune garantie d'ordre d'itération.

## Le piège de `operator[]` : il insère silencieusement

```cpp
std::map<std::string, int> ages = {{"Alice", 30}};

std::cout << ages["Bob"];   // ⚠️ "Bob" n'existe pas — operator[] le CRÉE avec la valeur 0, puis l'affiche
std::cout << ages.size();    // 2 — "Bob" a bien été inséré, juste en le lisant !
```

> [!warning] Lire avec `[]` peut modifier le conteneur
> `operator[]` sur une clé absente insère automatiquement une entrée avec une valeur par défaut (`0` pour `int`, `""` pour `std::string`...) — un simple accès en lecture peut donc silencieusement grossir le conteneur. Ne jamais utiliser `[]` pour *vérifier* si une clé existe.

## Vérifier l'existence sans insérer

```cpp
if (ages.find("Bob") != ages.end()) {   // ✅ find() ne modifie jamais le conteneur
    std::cout << "Bob existe\n";
}

if (ages.contains("Bob")) {    // ✅ C++20 — plus lisible, équivalent
    std::cout << "Bob existe\n";
}

int compte = ages.count("Bob");   // 0 ou 1 pour une map/unordered_map (clés uniques)
```

```cpp
int a = ages.at("Bob");   // ❌ lève std::out_of_range si absente — jamais d'insertion silencieuse
```

> [!tip] `at()` ou `find()`/`contains()`, jamais `[]`, pour un accès en lecture
> `at()` lève une exception claire sur une clé absente ; `find()`/`contains()` permettent de tester sans risque avant d'agir. Réserver `operator[]` aux cas où insérer une valeur par défaut si la clé est absente est précisément le comportement voulu.

## Insérer sans écraser une valeur existante

```cpp
ages["Alice"] = 99;                    // ⚠️ écrase silencieusement la valeur existante
ages.insert({"Alice", 99});             // ✅ n'écrase rien — ignore silencieusement si la clé existe déjà
ages.emplace("Alice", 99);              // ✅ équivalent, construit en place (voir STL Conteneurs 01)
```

## Clé personnalisée dans `unordered_map`

```cpp
struct Point { int x, y; };

std::unordered_map<Point, std::string> carte;   // ❌ erreur de compilation — Point n'est pas hachable
```

> [!info] `std::hash` doit être spécialisé pour un type utilisateur
> `unordered_map` a besoin d'une fonction de hachage (`std::hash<Cle>`) et d'un test d'égalité (`operator==`) pour sa clé. Les types de base (`int`, `std::string`...) ont déjà une spécialisation fournie par la bibliothèque standard ; un type utilisateur comme `Point` nécessite de spécialiser `std::hash<Point>` explicitement (voir [[Templates C++ 03 — Spécialisation]]) avant de pouvoir servir de clé — voir [[STL Conteneurs 08 — Combiner des hachages (hash_combine)]] pour la technique quand la clé a plusieurs champs.

## Quand choisir l'un ou l'autre

> [!tip] Ordre nécessaire → `map`, vitesse pure → `unordered_map`
> `map` s'impose dès qu'un parcours dans l'ordre des clés est utile (rapports triés, recherche de plage avec `lower_bound`/`upper_bound`). `unordered_map` s'impose pour la simple association clé → valeur sans besoin d'ordre, où sa complexité O(1) moyenne prime. Détail complet dans [[STL Conteneurs 07 — Choisir le bon conteneur]].

## Prérequis & suite

- [[STL Conteneurs — Index des fiches]] ← retour à l'index du module
- [[STL Conteneurs 03 — std::list & std::deque]] ← précédent
- [[STL Conteneurs 02 — Itérateurs]] ← prérequis (`find()` retourne un itérateur)
- [[STL Conteneurs 05 — std::set & std::unordered_set]] ← suite logique
