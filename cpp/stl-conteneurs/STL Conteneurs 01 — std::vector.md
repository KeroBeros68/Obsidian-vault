#cpp #stl #vector

## Le conteneur par défaut

```cpp
#include <vector>

std::vector<int> v = {1, 2, 3};
v.push_back(4);           // ajoute à la fin
v[0]                       // 1 — accès par indice, comme un tableau

for (const auto& x : v) {   // range-based for — voir Bases C++ 04
    std::cout << x << " ";
}
```

`std::vector<T>` gère un tableau **dynamique** et **contigu** en mémoire — la même garantie de contiguïté qu'un tableau C-style (voir [[Bases C++ 06 — Tableaux & std::string]]), mais avec redimensionnement automatique.

## `size()` vs `capacity()`

```cpp
std::vector<int> v;
std::cout << v.size();       // 0 — nombre d'éléments réellement stockés
std::cout << v.capacity();    // 0 (ou une valeur d'implémentation) — place réservée en mémoire

v.push_back(1);
v.push_back(2);
std::cout << v.size();        // 2
std::cout << v.capacity();     // souvent > 2 — de la place a été réservée en avance
```

> [!info] La capacité anticipe la croissance
> Quand `push_back` dépasse la capacité actuelle, `vector` alloue un nouveau bloc **plus grand** (généralement le double, selon l'implémentation), y copie/déplace tous les éléments existants, puis libère l'ancien bloc — coûteux, mais amorti sur l'ensemble des appels (complexité amortie O(1) par `push_back`, voir [[STL Conteneurs 07 — Choisir le bon conteneur]]).

## `reserve()` pour éviter les réallocations inutiles

```cpp
std::vector<int> v;
v.reserve(1000);           // réserve la capacité une fois, sans créer d'éléments

for (int i = 0; i < 1000; i++) {
    v.push_back(i);          // ✅ aucune réallocation pendant cette boucle
}
```

> [!tip] `reserve()` quand la taille finale est connue à l'avance
> Sans `reserve`, remplir un `vector` de 1000 éléments déclenche potentiellement une dizaine de réallocations (doublement successif de la capacité). Réserver la capacité en une fois élimine tout ce travail redondant — un gain de performance simple dès que la taille approximative est connue avant la boucle.

## Piège central : invalidation après réallocation

```cpp
std::vector<int> v = {1, 2, 3};
int* p = &v[0];         // pointeur vers le premier élément

v.push_back(4);          // ⚠️ peut déclencher une réallocation
std::cout << *p;          // ❌ comportement indéterminé si réallocation — p pointe vers l'ancien bloc, libéré
```

> [!warning] Un `push_back` peut invalider tous les pointeurs, références et itérateurs existants
> Si la capacité est dépassée, `vector` déplace tous ses éléments vers un nouveau bloc mémoire et libère l'ancien — tout pointeur, référence ou itérateur pris **avant** cet appel devient invalide, sans avertissement du compilateur. Ne jamais conserver de pointeur/référence vers un élément d'un `vector` à travers un appel qui pourrait le faire croître.

## Accès : `operator[]` vs `at()`

```cpp
std::vector<int> v = {1, 2, 3};
v[10]        // ❌ comportement indéterminé — aucune vérification, comme un tableau C-style
v.at(10)      // ❌ lève std::out_of_range — vérifié, plus lent
```

> [!tip] `at()` en phase de développement/debug, `[]` dans du code critique en performance
> `at()` vérifie les limites à chaque accès (coût non négligeable dans une boucle chaude), `[]` ne vérifie rien — même compromis que [[Bases C++ 06 — Tableaux & std::string]] avec `std::array::at()` vs `[]`.

## `emplace_back` — construire directement en place

```cpp
struct Personne {
    Personne(std::string n, int a) : nom(n), age(a) {}
    std::string nom; int age;
};

std::vector<Personne> gens;
gens.push_back(Personne("Alice", 30));    // ⚠️ construit un temporaire, puis le déplace dans le vector
gens.emplace_back("Bob", 25);               // ✅ construit directement dans le vector, sans temporaire
```

> [!info] `emplace_back` transmet ses arguments au constructeur via perfect forwarding
> `emplace_back` utilise exactement la technique vue en [[Templates C++ 06 — Perfect forwarding]] (`Args&&...` + `std::forward`) pour construire l'élément directement à son emplacement final dans le buffer, sans construire un objet temporaire intermédiaire comme le fait `push_back(Personne(...))`.

## `data()` — accès au buffer contigu

```cpp
std::vector<int> v = {1, 2, 3};
int* brut = v.data();       // pointeur vers le premier élément — utile pour l'interopérabilité C
uneFonctionC(v.data(), v.size());
```

## Prérequis & suite

- [[STL Conteneurs — Index des fiches]] ← retour à l'index du module
- [[Bases C++ 06 — Tableaux & std::string]] ← prérequis (contiguïté mémoire)
- [[Templates C++ 06 — Perfect forwarding]] ← prérequis (mécanisme derrière `emplace_back`)
- [[STL Conteneurs 02 — Itérateurs]] ← suite logique
