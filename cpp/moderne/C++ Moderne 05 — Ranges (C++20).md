#cpp #moderne #ranges #cpp20

## Rappel du problème

```cpp
std::sort(v.begin(), v.end());        // std::sort, voir STL Algorithmes 05
std::find(v.begin(), v.end(), 5);       // std::find, voir STL Algorithmes 04
```

> [!warning] Toujours une paire `begin()`/`end()`, jamais le conteneur directement
> Tous les algorithmes de `<algorithm>` (voir [[STL Algorithmes 04 — Recherche & test]] et suivantes) exigent deux itérateurs plutôt que le conteneur lui-même — verbeux, et risqué : rien n'empêche de mélanger `v.begin()` avec `w.end()` par erreur, deux conteneurs différents.

## `std::ranges` — les algorithmes prennent directement un conteneur

```cpp
#include <ranges>
#include <algorithm>

std::vector<int> v = {5, 2, 8, 1, 9};

std::ranges::sort(v);                     // ✅ pas de .begin()/.end() à répéter
std::ranges::find(v, 5);                    // idem
```

> [!info] Un « range », c'est n'importe quoi qui expose `begin()`/`end()`
> `std::ranges::sort` accepte directement `v` parce que la bibliothèque des ranges définit un concept (voir [[Templates C++ 07 — Concepts (C++20)]]) qui vérifie que `v` fournit une paire d'itérateurs cohérente — plus court à écrire, et élimine par construction le risque de mélanger les bornes de deux conteneurs différents.

## Les vues (`std::views`) — transformations paresseuses

```cpp
#include <ranges>

std::vector<int> v = {1, 2, 3, 4, 5, 6, 7, 8};

auto resultat = v
    | std::views::filter([](int x) { return x % 2 == 0; })   // garder les pairs
    | std::views::transform([](int x) { return x * x; });      // les élever au carré

for (int x : resultat) {
    std::cout << x << " ";   // 4 16 36 64
}
```

> [!info] Composition avec l'opérateur `|`
> Chaque vue s'enchaîne avec la suivante via `|`, dans un ordre qui se lit naturellement de gauche à droite — filtrer, puis transformer. Comparer avec [[STL Algorithmes 06 — Transformation & erase-remove idiom]] : `std::transform` classique écrit immédiatement son résultat dans un conteneur de destination à chaque étape ; ici, aucune donnée n'est copiée ni transformée tant que `resultat` n'est pas réellement parcouru.

## Évaluation paresseuse — rien n'est calculé avant l'itération

```cpp
auto vue = v | std::views::filter([](int x) {
    std::cout << "test de " << x << "\n";   // pour observer QUAND le filtre s'exécute
    return x % 2 == 0;
});

std::cout << "vue créée, rien affiché encore\n";

for (int x : vue) { /* ... */ }   // c'est SEULEMENT ici que "test de ..." s'affiche, élément par élément
```

> [!tip] Aucun conteneur intermédiaire alloué
> Contrairement à une chaîne d'appels `std::copy_if` puis `std::transform` (voir [[STL Algorithmes 06 — Transformation & erase-remove idiom]]) qui produirait un `vector` temporaire à chaque étape, les vues ne matérialisent jamais de conteneur intermédiaire — chaque élément traverse tout le pipeline (`filter` puis `transform`) un par un, seulement au moment où il est effectivement consommé par la boucle.

## Matérialiser une vue dans un conteneur concret

```cpp
std::vector<int> v = {1, 2, 3, 4, 5};

auto vue = v | std::views::filter([](int x) { return x % 2 == 0; });

std::vector<int> resultat(vue.begin(), vue.end());   // ✅ C++20 — construction depuis une paire d'itérateurs
// std::ranges::to<std::vector>(vue) — disponible en C++23, plus direct, hors périmètre C++20 ici
```

Une vue reste une fenêtre sur les données d'origine, pas un conteneur en soi — si un `vector` concret est nécessaire (pour le stocker, le passer ailleurs), il faut le construire explicitement depuis les itérateurs de la vue.

## Prérequis & suite

- [[C++ Moderne — Index des fiches]] ← retour à l'index du module
- [[C++ Moderne 04 — constexpr & consteval]] ← précédent
- [[Templates C++ 07 — Concepts (C++20)]] ← prérequis (les ranges reposent sur les concepts)
- [[STL Algorithmes 06 — Transformation & erase-remove idiom]] ← prérequis (contraste avec l'approche classique)
- [[C++ Moderne 06 — Aperçu Modules & Coroutines (C++20)]] ← suite logique, dernière fiche du module
