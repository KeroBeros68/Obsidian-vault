#cpp #moderne #variant #cpp17

## Le problème : une valeur qui peut être l'un de plusieurs types

```c
union Valeur {
    int entier;
    double flottant;
};

Valeur v;
v.entier = 42;
std::cout << v.flottant;   // ❌ UB — lit un double dans une mémoire qui contient un int
```

> [!warning] Un `union` C ne sait pas quel membre est actif
> Rien ne suit quel membre a été écrit en dernier — lire le mauvais membre est un comportement indéterminé, sans le moindre garde-fou.

## `std::variant` — un union type-safe

```cpp
#include <variant>

std::variant<int, std::string, double> v = 42;

std::cout << std::get<int>(v);        // ✅ 42 — le type actif est bien int
std::cout << std::get<std::string>(v);  // ❌ lève std::bad_variant_access — string n'est pas actif

v = "bonjour";                          // change le type actif
std::cout << std::get<std::string>(v);   // ✅ "bonjour"
```

`std::variant<Types...>` (voir [[Templates C++ 05 — Variadic templates]] pour le pack de types) stocke exactement une valeur parmi un ensemble fixe de types, et **sait** en permanence lequel est actif — `std::get` sur le mauvais type échoue proprement, au lieu de lire une mémoire mal interprétée.

## Vérifier le type actif

```cpp
std::variant<int, std::string> v = 42;

if (std::holds_alternative<int>(v)) {
    std::cout << "c'est un int\n";
}

std::cout << v.index();   // 0 — index du type actif dans la liste des paramètres du variant
```

## `std::visit` — appliquer un traitement selon le type actif

```cpp
std::variant<int, std::string, double> v = "texte";

std::visit([](const auto& valeur) {   // lambda générique — voir STL Algorithmes 02
    std::cout << valeur << "\n";        // fonctionne quel que soit le type réellement actif
}, v);
```

> [!info] `std::visit` remplace un `switch` sur un type
> Sans `variant`, distinguer plusieurs cas selon un type nécessiterait un `switch` sur une étiquette manuelle, ou une hiérarchie polymorphe (voir [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]]). `std::visit` applique directement l'appelable fourni au type effectivement stocké, résolu à l'exécution mais sans coût de vtable ni allocation dynamique.

## Un visiteur différent par type — le pattern `overload`

```cpp
template<typename... Ts>
struct overload : Ts... {   // héritage multiple — voir Héritage & Polymorphisme 07
    using Ts::operator()...;   // ramène tous les operator() des bases dans la classe dérivée
};

std::variant<int, std::string, double> v = 3.14;

std::visit(overload{
    [](int i)          { std::cout << "entier : " << i << "\n"; },
    [](const std::string& s) { std::cout << "texte : " << s << "\n"; },
    [](double d)         { std::cout << "flottant : " << d << "\n"; }
}, v);
// "flottant : 3.14"
```

> [!info] Une lambda par type géré, combinées en un seul objet
> `overload{...}` construit, via héritage multiple, un objet dont `operator()` est surchargé une fois par lambda fournie (voir [[POO C++ 08 — Surcharge d'opérateurs]] pour la surcharge, [[Héritage & Polymorphisme 07 — Héritage multiple & problème du diamant]] pour l'héritage multiple sans diamant ici, chaque base étant indépendante). `std::visit` choisit ensuite automatiquement la bonne surcharge selon le type actif du `variant` — équivalent d'un pattern matching exhaustif par type.

## `variant` vs héritage polymorphe

> [!tip] Un ensemble de types fermé et connu à la compilation
> `std::variant<A, B, C>` convient quand l'ensemble des types possibles est fixé et limité, sans allocation dynamique ni vtable (voir [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]]) — souvent plus rapide qu'une hiérarchie `Base*` pour ce cas précis. À l'inverse, une hiérarchie polymorphe reste préférable quand de nouveaux types doivent pouvoir être ajoutés sans modifier le code existant (extensibilité ouverte) — un `variant` doit lister tous ses types à l'avance, un nouveau type y ajouter oblige à modifier sa déclaration partout où elle apparaît.

## Prérequis & suite

- [[C++ Moderne — Index des fiches]] ← retour à l'index du module
- [[C++ Moderne 01 — std::optional]] ← précédent
- [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]] ← prérequis (contraste avec le polymorphisme)
- [[C++ Moderne 03 — std::string_view & std::span]] ← suite logique
