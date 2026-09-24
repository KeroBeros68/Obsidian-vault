#cpp #moderne #pièges #erreurs #debugging

## 🪤 Piège 1 — Déréférencer un `optional` vide sans vérifier

```cpp
std::optional<int> o;
std::cout << *o;   // ❌ comportement indéterminé — pas de vérification, comme *nullptr
```

`if (o)`/`has_value()` avant `*o`, ou `value()` qui lève proprement — voir [[C++ Moderne 01 — std::optional]].

---

## 🪤 Piège 2 — `std::get` sur le mauvais type actif d'un `variant`

```cpp
std::variant<int, std::string> v = 42;
std::get<std::string>(v);   // ❌ lève std::bad_variant_access — int est actif, pas string
```

Vérifier avec `holds_alternative` ou préférer `std::visit` — voir [[C++ Moderne 02 — std::variant]].

---

## 🪤 Piège 3 — `string_view`/`span` pendant après destruction de la source

```cpp
std::string_view creerVue() {
    std::string local = "temporaire";
    return local;   // ❌ local détruit à la sortie — vue pendante
}
```

Ne jamais faire survivre une vue à la donnée qu'elle observe — voir [[C++ Moderne 03 — std::string_view & std::span]].

---

## 🪤 Piège 4 — `span`/`string_view` invalidée par une réallocation

```cpp
std::vector<int> v = {1, 2, 3};
std::span<int> s = v;
v.push_back(4);   // ⚠️ peut réallouer — voir STL Conteneurs 01
s[0];              // ❌ comportement indéterminé si réallocation survenue
```

Même règle que l'invalidation d'itérateur d'un `vector` — voir [[C++ Moderne 03 — std::string_view & std::span]] et [[STL Conteneurs 01 — std::vector]].

---

## 🪤 Piège 5 — Attendre qu'une fonction `constexpr` soit toujours évaluée à la compilation

```cpp
constexpr int carre(int n) { return n * n; }

int x = valeurSaisieUtilisateur();
int y = carre(x);   // ⚠️ évalué à l'EXÉCUTION — constexpr ne le garantit pas avec un argument non constant
```

Utiliser `consteval` si l'évaluation à la compilation doit être garantie — voir [[C++ Moderne 04 — constexpr & consteval]].

---

## 🪤 Piège 6 — Appeler une fonction `consteval` avec un argument non constant

```cpp
consteval int carreImmediat(int n) { return n * n; }
int x = valeurSaisieUtilisateur();
carreImmediat(x);   // ❌ erreur de compilation
```

Réserver `consteval` aux appels dont l'argument est garanti constant — voir [[C++ Moderne 04 — constexpr & consteval]].

---

## 🪤 Piège 7 — Réutiliser une vue de `std::ranges`/`std::views` après modification de la source

```cpp
std::vector<int> v = {1, 2, 3, 4};
auto vue = v | std::views::filter([](int x) { return x % 2 == 0; });

v.clear();       // ⚠️ la source change
for (int x : vue) { /* ❌ comportement indéterminé */ }
```

Une vue reste une fenêtre sur les données d'origine — voir [[C++ Moderne 05 — Ranges (C++20)]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `*optional` vide déréférencé | Vérifier `has_value()`/`if (o)` avant |
| `std::get` sur le mauvais type d'un `variant` | `holds_alternative` ou `std::visit` |
| Vue (`string_view`/`span`) pendante après destruction | Ne jamais la faire survivre à la source |
| Vue invalidée par une réallocation | Revalider la vue après toute modification du conteneur source |
| `constexpr` supposée toujours compile-time | `consteval` si la garantie est nécessaire |
| `consteval` appelée avec un argument non constant | Vérifier que l'argument est bien connu à la compilation |
| Vue `ranges`/`views` réutilisée après modification de la source | Reconstruire la vue après tout changement |
