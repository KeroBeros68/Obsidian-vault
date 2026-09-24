#cpp #stl #pièges #erreurs #debugging

## 🪤 Piège 1 — Pointeur/référence conservé après un `push_back`

```cpp
std::vector<int> v = {1, 2, 3};
int* p = &v[0];
v.push_back(4);   // ⚠️ peut réallouer
std::cout << *p;   // ❌ comportement indéterminé si réallocation
```

Ne jamais conserver de pointeur/référence/itérateur vers un `vector` à travers un appel qui peut le faire grandir — voir [[STL Conteneurs 01 — std::vector]].

---

## 🪤 Piège 2 — `[]` au lieu de `at()` sur un indice hors limites

```cpp
std::vector<int> v = {1, 2, 3};
v[10]      // ❌ comportement indéterminé, aucune vérification
v.at(10)    // ✅ lève std::out_of_range
```

Voir [[STL Conteneurs 01 — std::vector]].

---

## 🪤 Piège 3 — Déréférencer `end()`

```cpp
auto it = v.end();
std::cout << *it;   // ❌ comportement indéterminé — end() ne pointe vers aucun élément valide
```

Voir [[STL Conteneurs 02 — Itérateurs]].

---

## 🪤 Piège 4 — Utiliser `std::sort` sur un conteneur aux itérateurs non random access

```cpp
std::list<int> l = {3, 1, 2};
std::sort(l.begin(), l.end());   // ❌ erreur de compilation — list n'a que des itérateurs bidirectionnels
```

Utiliser `l.sort()` (méthode dédiée de `list`) à la place — voir [[STL Conteneurs 02 — Itérateurs]] et [[STL Conteneurs 03 — std::list & std::deque]].

---

## 🪤 Piège 5 — `std::advance` en boucle sur une `list` pour simuler un indice

```cpp
std::list<int> l = {1, 2, 3, 4, 5};
for (int i = 0; i < l.size(); i++) {
    auto it = l.begin();
    std::advance(it, i);   // ❌ O(n) à chaque itération → boucle en O(n²)
}
```

Parcourir directement avec un itérateur qui avance une fois, pas un indice recalculé — voir [[STL Conteneurs 03 — std::list & std::deque]].

---

## 🪤 Piège 6 — Utiliser `map[cle]` pour tester une présence

```cpp
std::map<std::string, int> m = {{"a", 1}};
if (m["b"] > 0) { }   // ⚠️ insère "b" avec la valeur 0 avant même de faire la comparaison
```

`find()`/`contains()` pour tester sans modifier — voir [[STL Conteneurs 04 — std::map & std::unordered_map]].

---

## 🪤 Piège 7 — Clé utilisateur non hachable dans `unordered_map`/`unordered_set`

```cpp
struct Point { int x, y; };
std::unordered_map<Point, std::string> m;   // ❌ erreur de compilation
```

Spécialiser `std::hash<Point>` — voir [[STL Conteneurs 04 — std::map & std::unordered_map]] et [[STL Conteneurs 08 — Combiner des hachages (hash_combine)]].

---

## 🪤 Piège 7bis — Combiner des hachages avec un simple XOR

```cpp
struct HashPoint {
    size_t operator()(const Point& p) const {
        return std::hash<int>{}(p.x) ^ std::hash<int>{}(p.y);   // ❌ Point{1,2} et Point{2,1} collisionnent
    }
};
```

Utiliser `hash_combine` plutôt qu'un XOR direct — voir [[STL Conteneurs 08 — Combiner des hachages (hash_combine)]].

---

## 🪤 Piège 8 — Compter sur un ordre d'itération dans un conteneur `unordered_*`

```cpp
std::unordered_map<std::string, int> m = {{"a", 1}, {"b", 2}};
for (const auto& [cle, val] : m) { /* ⚠️ ordre non garanti, peut varier entre exécutions */ }
```

Utiliser `std::map`/`std::set` si un ordre est nécessaire — voir [[STL Conteneurs 04 — std::map & std::unordered_map]].

---

## 🪤 Piège 9 — Choisir `list` par anticipation de performance non mesurée

```cpp
std::list<int> l;   // "insertion au milieu, donc list est plus rapide"... pas nécessairement en pratique
```

`vector` l'emporte souvent malgré une complexité asymptotique moins bonne, grâce à la localité de cache — voir [[STL Conteneurs 07 — Choisir le bon conteneur]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Pointeur/référence conservé après `push_back` | Ne jamais conserver à travers une opération qui peut réallouer |
| `[]` sans vérification sur indice invalide | `at()` en développement, `[]` seulement si l'indice est garanti valide |
| Déréférencer `end()` | Toujours vérifier `it != end()` avant `*it` |
| `std::sort` sur `list` | Utiliser `list::sort()` |
| `std::advance` recalculé à chaque itération | Avancer un seul itérateur au fil de la boucle |
| `map[cle]` pour tester une présence | `find()`/`contains()` |
| Clé utilisateur non hachable | Spécialiser `std::hash` |
| Combiner des hachages avec un simple XOR | `hash_combine` |
| Ordre supposé dans `unordered_*` | `map`/`set` si l'ordre compte |
| `list` choisi sans mesure | Mesurer, sinon `vector` par défaut |
