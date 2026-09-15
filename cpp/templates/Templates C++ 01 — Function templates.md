#cpp #templates #function-templates

## Le problème : une fonction par type

```cpp
int maxInt(int a, int b) { return a > b ? a : b; }
double maxDouble(double a, double b) { return a > b ? a : b; }
std::string maxString(std::string a, std::string b) { return a > b ? a : b; }
```

La surcharge (voir [[Bases C++ 05 — Fonctions]]) permet de leur donner le même nom, mais le corps identique doit toujours être réécrit pour chaque type — pure duplication.

## `template` — écrire une fois, pour n'importe quel type

```cpp
template<typename T>
T maxi(T a, T b) {
    return a > b ? a : b;
}

maxi(3, 7);            // T déduit à int — 7
maxi(3.5, 2.1);          // T déduit à double — 3.5
maxi(std::string("a"), std::string("b"));   // T déduit à std::string — "b"
```

`T` est un paramètre de type : à chaque appel, le compilateur déduit `T` d'après les arguments fournis, puis génère (à la compilation) une version de `maxi` spécifique à ce type — comme si on avait écrit `maxInt`, `maxDouble`... à la main, mais sans dupliquer le code source.

> [!info] `typename` ou `class` — équivalents ici
> `template<typename T>` et `template<class T>` sont strictement interchangeables pour déclarer un paramètre de type. `typename` est généralement préféré car plus explicite sur l'intention (« un type quelconque », pas nécessairement une `class`).

## Déduction de type — implicite ou explicite

```cpp
maxi(3, 7);            // ✅ déduction implicite — T = int
maxi<double>(3, 7);     // ✅ instanciation explicite — force T = double, même avec des int en argument
```

```cpp
maxi(3, 7.5);   // ❌ erreur de compilation — T ne peut pas être déduit de façon unique (int ET double)
maxi<double>(3, 7.5);         // ✅ force T = double
maxi(3, static_cast<int>(7.5)); // ✅ ou caster pour que les deux arguments correspondent
```

> [!warning] La déduction exige des types cohérents entre les arguments
> Le compilateur ne choisit pas silencieusement une conversion pour unifier les types comme il le ferait pour une fonction non générique — voir [[Bases C++ 02 — Variables, types & auto]] pour `static_cast`. Un décalage de type entre arguments destinés au même paramètre `T` est une erreur de compilation, pas une conversion implicite.

## Plusieurs paramètres de type

```cpp
template<typename T, typename U>
void afficherPaire(T a, U b) {
    std::cout << a << " / " << b << "\n";
}

afficherPaire(42, "texte");     // T = int, U = const char*
afficherPaire(3.14, true);        // T = double, U = bool
```

## Ce que le compilateur fait réellement : l'instanciation

> [!info] Un template n'est pas du code exécutable en soi
> `template<typename T> T maxi(T a, T b) { ... }` ne compile en rien tant qu'aucun appel ne force une **instanciation** — le compilateur génère alors une version concrète de la fonction pour le `T` déduit (`int`, `double`...), comme s'il avait recopié le corps en substituant `T`. Appeler `maxi` avec 3 types différents génère 3 fonctions distinctes dans le binaire final — c'est un mécanisme de compilation, pas d'exécution.

## Une contrainte implicite : `T` doit supporter les opérations utilisées

```cpp
struct Point { int x, y; };

Point p1{1, 2}, p2{3, 4};
maxi(p1, p2);   // ❌ erreur de compilation — Point n'a pas d'operator> défini
```

> [!warning] Message d'erreur souvent peu clair
> Sans rien de plus, l'erreur de compilation pointe vers l'intérieur du corps de `maxi` (`a > b`) plutôt que de dire clairement « `Point` ne supporte pas `operator>` » — les templates classiques n'expriment aucune contrainte explicite sur `T`, seulement un ensemble d'opérations implicitement requises par le corps de la fonction. Les concepts (C++20) rendent ces exigences explicites et les messages d'erreur bien plus lisibles — voir [[Templates C++ 07 — Concepts (C++20)]].

## Définir un template : toujours dans l'en-tête

```cpp
// maxi.hpp
template<typename T>
T maxi(T a, T b) { return a > b ? a : b; }   // ✅ définition complète dans le .hpp
```

> [!warning] Pas de séparation déclaration/définition comme pour une fonction ordinaire
> Contrairement à une fonction classique ([[Bases C++ 01 — Compilation & structure d'un programme]]), un template ne peut généralement pas être déclaré dans un `.hpp` et défini dans un `.cpp` séparé : le compilateur a besoin de voir le corps complet du template à chaque endroit où il est instancié, pour générer la version concrète correspondante. La définition complète vit donc directement dans l'en-tête.

## Prérequis & suite

- [[Templates C++ — Index des fiches]] ← retour à l'index du module
- [[Bases C++ 05 — Fonctions]] ← prérequis (surcharge, pour contraster avec la généricité)
- [[Templates C++ 02 — Class templates]] ← suite logique
