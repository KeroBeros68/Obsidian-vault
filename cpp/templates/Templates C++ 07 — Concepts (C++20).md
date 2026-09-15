#cpp #templates #concepts #cpp20

## Rappel du problème

[[Templates C++ 01 — Function templates]] a montré qu'un template classique n'exprime aucune exigence explicite sur `T` — le compilateur découvre l'incompatibilité seulement en essayant de compiler le corps de la fonction, avec un message d'erreur qui pointe vers l'intérieur de l'implémentation plutôt que vers l'exigence réelle (« `T` doit supporter `>` »).

## Définir un concept

```cpp
#include <concepts>

template<typename T>
concept Comparable = requires(T a, T b) {
    a > b;   // exige que l'expression a > b soit valide pour le type T
};
```

Un `concept` est un prédicat évalué à la compilation : `Comparable<T>` vaut `true` si `T` satisfait l'expression `a > b`, `false` sinon.

## Contraindre un template avec un concept

```cpp
template<Comparable T>            // ✅ T doit satisfaire Comparable
T maxi(T a, T b) {
    return a > b ? a : b;
}

maxi(3, 7);        // ✅ int satisfait Comparable
maxi(3.5, 2.1);      // ✅ double aussi

struct Point { int x, y; };
maxi(Point{1,2}, Point{3,4});   // ❌ erreur de compilation, message clair :
                                   // "Point ne satisfait pas la contrainte Comparable"
```

> [!tip] Un message d'erreur enfin lisible
> Contrairement à l'erreur cryptique de [[Templates C++ 01 — Function templates]] (qui pointait vers `a > b` au fond du corps de la fonction), l'erreur avec un concept nomme directement la contrainte non satisfaite et le type en cause — un gain de clarté réel dès qu'un template est utilisé avec un type inattendu.

## Syntaxe alternative — clause `requires`

```cpp
template<typename T>
requires Comparable<T>
T maxi(T a, T b) { return a > b ? a : b; }
```

Strictement équivalent à `template<Comparable T>` — la clause `requires` séparée devient utile dès que la contrainte combine plusieurs conditions :

```cpp
template<typename T>
requires Comparable<T> && std::is_copy_constructible_v<T>
T maxi(T a, T b) { return a > b ? a : b; }
```

## Concepts standard (`<concepts>`)

```cpp
#include <concepts>

template<std::integral T>          // T doit être un type entier (int, long, char...)
T doubler(T x) { return x * 2; }

template<std::floating_point T>     // T doit être float/double/long double
T diviserParDeux(T x) { return x / 2; }

doubler(5);         // ✅ int est integral
doubler(5.0);        // ❌ double n'est pas integral — erreur claire à la compilation
```

| Concept standard | Exige que `T`... |
|---|---|
| `std::integral` | soit un type entier |
| `std::floating_point` | soit un type à virgule flottante |
| `std::same_as<U>` | soit exactement le type `U` |
| `std::convertible_to<U>` | soit convertible vers `U` |
| `std::copyable` | soit copiable |

## Forme abrégée avec `auto`

```cpp
void afficherSiComparable(Comparable auto x, Comparable auto y) {   // ✅ équivalent à un template contraint
    std::cout << (x > y ? x : y) << "\n";
}
```

`Comparable auto` en paramètre est un raccourci syntaxique pour un template contraint par `Comparable` — la fonction reste générique, sans avoir à écrire `template<Comparable T>` explicitement au-dessus.

## Cas particuliers

> [!info] Un concept peut aussi contraindre une classe template
> ```cpp
> template<Comparable T>
> class Boite { /* ... */ };   // Boite<Point> serait rejetée à la compilation
> ```
> Même principe que pour une fonction — voir [[Templates C++ 02 — Class templates]] pour la classe template non contrainte de référence.

> [!tip] Les concepts documentent l'intention autant qu'ils vérifient
> Au-delà du message d'erreur amélioré, `template<Comparable T>` communique immédiatement au lecteur ce que le template attend de `T`, sans avoir à lire tout le corps pour le déduire — un gain de lisibilité qui vaut à lui seul l'adoption des concepts dès que le standard le permet (C++20 minimum).

## Prérequis & suite

- [[Templates C++ — Index des fiches]] ← retour à l'index du module
- [[Templates C++ 06 — Perfect forwarding]] ← précédent
- [[Templates C++ 01 — Function templates]] ← prérequis (le problème que les concepts résolvent)
- [[STL Conteneurs — Index des fiches]] ← suite logique du domaine C++
