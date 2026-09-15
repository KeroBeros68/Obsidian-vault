#cpp #stl #list #deque

## `std::list` — liste doublement chaînée

```cpp
#include <list>

std::list<int> l = {1, 2, 3};
l.push_front(0);    // ✅ O(1) — impossible efficacement avec un vector (voir plus bas)
l.push_back(4);      // O(1)

auto it = l.begin();
std::advance(it, 2);       // avance l'itérateur de 2 positions — pas de it + 2 (pas random access)
l.insert(it, 99);           // O(1) — insertion à une position donnée par itérateur
```

Contrairement à [[STL Conteneurs 01 — std::vector]], `std::list` ne stocke pas ses éléments de façon contiguë : chaque élément est un nœud séparé, relié au précédent et au suivant. Résultat : pas d'`operator[]` (accès par indice impossible directement), mais insertion/suppression en O(1) n'importe où dans la liste **une fois positionné** par un itérateur.

> [!warning] `std::advance` en O(n) sur une liste
> Atteindre le 100ᵉ élément d'une `std::list` prend un temps proportionnel à sa position (O(n)), en suivant les liens un par un — contrairement à `vector[99]` qui est O(1). Les itérateurs de `list` sont **bidirectionnels**, pas random access (voir [[STL Conteneurs 02 — Itérateurs]]).

## Stabilité des itérateurs — l'avantage central de `list`

```cpp
std::list<int> l = {1, 2, 3, 4, 5};
auto it = l.begin();
std::advance(it, 2);        // it pointe vers le 3ᵉ élément

l.push_back(6);               // ✅ it reste valide — contrairement à un vector (voir Conteneurs 01)
l.push_front(0);               // ✅ it reste valide également
std::cout << *it;               // toujours l'élément visé initialement
```

> [!info] Aucune réallocation, donc aucune invalidation par croissance
> `std::list` n'a jamais besoin de déplacer ses éléments existants en mémoire pour grandir — chaque nœud garde son adresse tant qu'il n'est pas explicitement supprimé. C'est l'inverse exact du piège vu en [[STL Conteneurs 01 — std::vector]] : ici, insérer ou supprimer ailleurs dans la liste n'invalide **jamais** les itérateurs pointant vers d'autres éléments.

## `std::deque` — file à double entrée

```cpp
#include <deque>

std::deque<int> d = {1, 2, 3};
d.push_front(0);    // ✅ O(1)
d.push_back(4);      // ✅ O(1)
d[0]                  // ✅ 0 — accès par indice, contrairement à list
```

`std::deque` (*double-ended queue*) combine un accès par indice en O(1) (comme `vector`) avec un ajout en O(1) aux **deux extrémités** (comme `list`, mais uniquement aux extrémités, pas au milieu). En interne, `deque` gère plusieurs blocs de mémoire contigus séparés — ni un bloc unique comme `vector`, ni des nœuds isolés comme `list`.

> [!warning] `deque` n'est pas totalement contigu
> Contrairement à `vector`, `deque` ne garantit **pas** que tous ses éléments occupent un bloc mémoire unique et continu — `d.data()` n'existe d'ailleurs pas pour `deque`. Une fonction C qui attend un pointeur brut vers un buffer contigu (voir [[STL Conteneurs 01 — std::vector]]) doit recevoir un `vector`, jamais un `deque`.

## Comparatif

| Opération | `vector` | `deque` | `list` |
|---|---|---|---|
| Accès par indice `[i]` | O(1) | O(1) | ❌ non disponible |
| Ajout/suppression en fin | O(1) amorti | O(1) | O(1) |
| Ajout/suppression en début | O(n) | O(1) | O(1) |
| Ajout/suppression au milieu | O(n) | O(n) | O(1) *(une fois positionné)* |
| Mémoire contiguë | ✅ | ⚠️ par blocs | ❌ nœuds séparés |
| Itérateurs stables après insertion ailleurs | ❌ | ⚠️ partiellement | ✅ |
| Catégorie d'itérateur | Random access | Random access | Bidirectionnel |

## Cas particuliers

> [!tip] `vector` reste le choix par défaut, même quand `list` semble tentant
> La contiguïté mémoire de `vector` (localité de cache) le rend souvent plus rapide en pratique que `list` même pour des insertions/suppressions fréquentes au milieu, sauf sur de très gros éléments ou de très grandes collections — la complexité O(1) théorique de `list` ne se traduit pas toujours en gain réel mesuré. Réserver `list` aux cas où la stabilité des itérateurs à travers des insertions/suppressions fréquentes est une exigence réelle du code, pas une optimisation supposée. Détail dans [[STL Conteneurs 07 — Choisir le bon conteneur]].

## Prérequis & suite

- [[STL Conteneurs — Index des fiches]] ← retour à l'index du module
- [[STL Conteneurs 02 — Itérateurs]] ← précédent, prérequis direct (catégories d'itérateurs)
- [[STL Conteneurs 01 — std::vector]] ← prérequis (contraste sur l'invalidation et la contiguïté)
- [[STL Conteneurs 04 — std::map & std::unordered_map]] ← suite logique
