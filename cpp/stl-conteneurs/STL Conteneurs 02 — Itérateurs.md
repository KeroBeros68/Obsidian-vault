#cpp #stl #itérateurs

## Qu'est-ce qu'un itérateur

Un itérateur est une généralisation du pointeur : un objet qui peut être déréférencé (`*it`) et avancé (`++it`) pour parcourir un conteneur, quelle que soit sa structure interne réelle (tableau contigu, liste chaînée, arbre...).

```cpp
std::vector<int> v = {10, 20, 30};

std::vector<int>::iterator it = v.begin();   // pointe vers le premier élément
*it            // 10
++it;
*it            // 20
```

## `begin()`/`end()` — un intervalle semi-ouvert

```cpp
for (auto it = v.begin(); it != v.end(); ++it) {
    std::cout << *it << " ";
}
```

> [!warning] `end()` ne pointe vers AUCUN élément valide
> `end()` désigne une position **juste après** le dernier élément, jamais un élément réel — la déréférencer (`*v.end()`) est un comportement indéterminé. C'est un intervalle semi-ouvert `[begin, end)`, exactement comme une taille de tableau exclut l'indice final. La boucle s'arrête précisément quand `it == v.end()`.

## C'est ce que fait vraiment le range-based `for`

```cpp
for (const auto& x : v) { std::cout << x << " "; }

// équivaut exactement à :
for (auto it = v.begin(); it != v.end(); ++it) {
    const auto& x = *it;
    std::cout << x << " ";
}
```

> [!info] Le sucre syntaxique du range-based `for`
> [[Bases C++ 04 — Conditions & boucles]] a introduit le range-based `for` sans détailler son mécanisme : le compilateur le réécrit exactement sous cette forme, en appelant `begin()`/`end()` sur le conteneur. C'est pour cette raison que n'importe quel type fournissant `begin()`/`end()` (y compris un type utilisateur) peut être utilisé dans un range-based `for`.

## Catégories d'itérateurs

| Catégorie | Capacités | Exemple de conteneur |
|---|---|---|
| Entrée (input) | Lecture, avance uniquement | flux (`std::istream_iterator`) |
| Sortie (output) | Écriture, avance uniquement | `std::ostream_iterator` |
| Avant (forward) | Lecture/écriture, avance, relecture possible | `std::forward_list` |
| Bidirectionnel | Forward + recul (`--it`) | `std::list`, `std::map`, `std::set` |
| Accès direct (random access) | Bidirectionnel + `it + n`, `it[n]`, comparaisons `<`/`>` | `std::vector`, `std::deque`, tableau C-style |

> [!info] Pourquoi cette hiérarchie compte
> Un algorithme générique (voir [[STL Algorithmes — Index des fiches]]) écrit pour fonctionner avec des itérateurs bidirectionnels fonctionne aussi avec des itérateurs random access (catégorie plus puissante), mais pas l'inverse. `std::sort`, par exemple, exige des itérateurs random access (accès direct nécessaire pour son algorithme) — impossible de l'utiliser directement sur un `std::list`, dont les itérateurs ne sont que bidirectionnels.

## `const_iterator` — lecture seule

```cpp
std::vector<int> v = {1, 2, 3};

std::vector<int>::const_iterator cit = v.cbegin();
*cit = 99;   // ❌ erreur de compilation — lecture seule

for (auto it = v.cbegin(); it != v.cend(); ++it) {
    std::cout << *it << " ";   // ✅ lecture seulement, intention explicite
}
```

`cbegin()`/`cend()` renvoient des itérateurs constants, quel que soit le type du conteneur (même non-`const`) — même logique que `const auto&` en [[Bases C++ 04 — Conditions & boucles]] : documenter qu'aucune modification n'est prévue.

## Itération inversée : `rbegin()`/`rend()`

```cpp
std::vector<int> v = {1, 2, 3};

for (auto it = v.rbegin(); it != v.rend(); ++it) {
    std::cout << *it << " ";   // 3 2 1
}
```

## `++it` plutôt que `it++`

```cpp
for (auto it = v.begin(); it != v.end(); ++it) { }    // ✅ pré-incrément
for (auto it = v.begin(); it != v.end(); it++) { }     // ⚠️ post-incrément — copie l'itérateur avant d'avancer
```

> [!tip] Habitude à prendre, même si l'impact est souvent négligeable
> Rappel de [[Bases C++ 03 — Opérateurs & expressions]] : le post-incrément crée une copie de la valeur précédente avant de modifier l'original. Pour un `int`, le coût est nul ; pour un itérateur non trivial (arbre équilibré derrière `std::map`, par exemple), cette copie a un coût réel. `++it` reste correct et légèrement plus rapide dans tous les cas — un réflexe à adopter par défaut.

## Prérequis & suite

- [[STL Conteneurs — Index des fiches]] ← retour à l'index du module
- [[STL Conteneurs 01 — std::vector]] ← précédent
- [[Bases C++ 04 — Conditions & boucles]] ← prérequis (range-based `for`)
- [[STL Conteneurs 03 — std::list & std::deque]] ← suite logique
