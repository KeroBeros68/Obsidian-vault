#cpp #stl #transform #erase-remove

## `std::transform` — appliquer une fonction à chaque élément

```cpp
#include <algorithm>

std::vector<int> v = {1, 2, 3, 4};
std::vector<int> resultats(v.size());   // destination déjà dimensionnée

std::transform(v.begin(), v.end(), resultats.begin(), [](int x) {
    return x * x;
});
// resultats = {1, 4, 9, 16}
```

`std::transform` prend une plage source, une destination (un itérateur de sortie), et une fonction — elle écrit le résultat de la fonction appliquée à chaque élément dans la destination. Peut aussi écrire dans le conteneur source lui-même :

```cpp
std::transform(v.begin(), v.end(), v.begin(), [](int x) { return x * 2; });
// v = {2, 4, 6, 8} — transformation en place
```

## `std::copy` et `std::copy_if`

```cpp
std::vector<int> source = {1, 2, 3, 4, 5};
std::vector<int> destination(source.size());

std::copy(source.begin(), source.end(), destination.begin());   // copie intégrale

std::vector<int> pairs;
std::copy_if(source.begin(), source.end(), std::back_inserter(pairs), [](int x) {
    return x % 2 == 0;
});
// pairs = {2, 4}
```

> [!info] `std::back_inserter`
> `std::copy_if` a besoin d'un itérateur de sortie déjà valide — mais `pairs` est vide, sans emplacement à écrire. `std::back_inserter(pairs)` produit un itérateur spécial qui appelle `push_back` à chaque écriture, permettant de remplir un conteneur initialement vide sans le pré-dimensionner.

## Le problème : supprimer des éléments d'un `vector`

```cpp
std::vector<int> v = {1, 2, 3, 4, 5, 6};

std::remove(v.begin(), v.end(), 4);   // ⚠️ ne change PAS v.size() !
std::cout << v.size();                 // 6 — toujours 6, malgré le "remove"
```

> [!warning] `std::remove` ne supprime rien du conteneur
> `std::remove` (comme tout algorithme de `<algorithm>`) ne connaît que des itérateurs — voir [[STL Conteneurs 02 — Itérateurs]] — jamais le conteneur lui-même, et ne peut donc pas appeler `erase` ou changer sa taille. Il déplace les éléments à garder vers le début de la plage et renvoie un itérateur marquant la nouvelle "fin logique" — les éléments après cet itérateur ont une valeur non spécifiée (souvent des doublons des éléments gardés), mais restent physiquement présents dans le conteneur.

## L'idiome *erase-remove*

```cpp
std::vector<int> v = {1, 2, 3, 4, 5, 6};

auto nouvelleFinLogique = std::remove(v.begin(), v.end(), 4);
v.erase(nouvelleFinLogique, v.end());   // ✅ supprime réellement les éléments devenus superflus

std::cout << v.size();   // 5 — {1, 2, 3, 5, 6}
```

```cpp
// forme condensée, la plus courante
v.erase(std::remove(v.begin(), v.end(), 4), v.end());

// avec un prédicat — retirer tous les nombres pairs
v.erase(std::remove_if(v.begin(), v.end(), [](int x) { return x % 2 == 0; }), v.end());
```

> [!info] Pourquoi cette séparation en deux étapes
> Reflète la philosophie de conception de la STL, déjà croisée en [[STL Conteneurs 02 — Itérateurs]] : les algorithmes de `<algorithm>` sont génériques sur des itérateurs et ignorent tout du conteneur concret qui les fournit — `std::remove` fonctionnerait identiquement sur un tableau C-style, qui n'a pas de méthode `erase` du tout. Seul le conteneur lui-même (`v.erase(...)`) sait comment ajuster réellement sa taille et sa mémoire.

## Alternative moderne : `std::erase`/`std::erase_if` (C++20)

```cpp
#include <vector>   // std::erase/erase_if déclarés dans l'en-tête du conteneur, depuis C++20

std::erase(v, 4);                                              // ✅ équivalent à l'idiome erase-remove, en un appel
std::erase_if(v, [](int x) { return x % 2 == 0; });              // équivalent avec un prédicat
```

> [!tip] Préférer `std::erase`/`std::erase_if` si le standard le permet
> Depuis C++20, ces fonctions libres encapsulent directement l'idiome erase-remove pour `vector`, `deque`, `list`... — plus court et moins sujet à l'oubli du `.erase()` final que la forme historique. À réserver aux projets qui ciblent C++20 ou plus récent ; l'idiome erase-remove reste la forme à connaître pour tout code antérieur.

## Prérequis & suite

- [[STL Algorithmes — Index des fiches]] ← retour à l'index du module
- [[STL Algorithmes 05 — Tri & comparateurs]] ← précédent
- [[STL Conteneurs 02 — Itérateurs]] ← prérequis (limite fondamentale exploitée ici)
- [[Exceptions C++ — Index des fiches]] ← suite logique du domaine C++
