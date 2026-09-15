#cpp #stl #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **`size()`** | Nombre d'éléments réellement stockés dans un conteneur. |
| **`capacity()`** | Place réservée en mémoire par un `vector`, pouvant excéder `size()`. Voir [[STL Conteneurs 01 — std::vector]]. |
| **complexité amortie** | Coût moyen d'une opération répétée un grand nombre de fois, même si certaines occurrences individuelles sont plus coûteuses (ex. réallocation d'un `vector`). |
| **invalidation d'itérateur** | Perte de validité d'un pointeur/référence/itérateur suite à une opération sur le conteneur (réallocation, insertion, suppression) — varie selon le conteneur. |
| **`emplace_back`** | Construit un élément directement à son emplacement final, via perfect forwarding, sans objet temporaire intermédiaire. Voir [[Templates C++ 06 — Perfect forwarding]]. |
| **itérateur** | Objet généralisant le pointeur pour parcourir un conteneur uniformément. Voir [[STL Conteneurs 02 — Itérateurs]]. |
| **intervalle semi-ouvert `[begin, end)`** | Convention où `begin()` désigne le premier élément valide et `end()` une position juste après le dernier, jamais déréférençable. |
| **catégorie d'itérateur** | Classification (entrée, sortie, avant, bidirectionnel, accès direct) selon les opérations qu'un itérateur supporte. |
| **`const_iterator`** | Itérateur ne permettant que la lecture des éléments. |
| **liste doublement chaînée** | Structure interne de `std::list` : chaque élément (nœud) référence son prédécesseur et son successeur. Voir [[STL Conteneurs 03 — std::list & std::deque]]. |
| **`std::deque`** | Conteneur à accès indexé O(1) et insertion/suppression O(1) aux deux extrémités, mémoire non totalement contiguë. |
| **arbre équilibré** | Structure interne de `std::map`/`std::set` (typiquement rouge-noir), garantissant O(log n) et un ordre de parcours trié. Voir [[STL Conteneurs 04 — std::map & std::unordered_map]]. |
| **table de hachage** | Structure interne de `std::unordered_map`/`std::unordered_set`, offrant O(1) moyen sans garantie d'ordre. |
| **`std::hash`** | Type fonction fournissant le hachage d'une clé ; doit être spécialisé pour un type utilisateur utilisé dans un conteneur `unordered_*`. |
| **structured bindings** | Syntaxe C++17 (`auto [a, b] = paire;`) déballant directement les champs d'un `pair`/`tuple`/struct simple. Voir [[STL Conteneurs 04 — std::map & std::unordered_map]] et [[STL Conteneurs 06 — std::pair & std::tuple]]. |
| **`std::pair`** | Type standard regroupant deux valeurs de types potentiellement différents (`.first`/`.second`). Voir [[STL Conteneurs 06 — std::pair & std::tuple]]. |
| **`std::tuple`** | Généralisation de `pair` à un nombre arbitraire de valeurs de types différents, accessibles via `std::get`. |
| **`std::tie`** | Déballe un `tuple` dans des variables existantes ; `std::ignore` permet d'ignorer un champ. |
| **localité de cache** | Avantage de performance réel d'une mémoire contiguë (`vector`) par rapport à une mémoire dispersée (`list`), au-delà de la seule complexité asymptotique. Voir [[STL Conteneurs 07 — Choisir le bon conteneur]]. |
