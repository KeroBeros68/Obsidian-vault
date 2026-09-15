#cpp #bases #opérateurs #expressions

## Opérateurs arithmétiques, bit à bit, affectation, incrémentation

Syntaxe strictement identique au C — voir [[Bases 03 — Opérateurs & expressions]] pour le détail (`+ - * / %`, `& | ^ ~ << >>`, `= += -= ...`, `++`/`--` pré/post-fixe, priorité des opérateurs).

```cpp
int a = 10, b = 3;
a / b        // 3 — division entière (troncature vers zéro), comme en C
a % b        // 1

unsigned int flags = 0;
flags |= (1 << 2);   // activer un bit — identique au C
```

> [!warning] Division entière
> `7 / 2` vaut `3`, pas `3.5`. Caster au moins un opérande : `static_cast<double>(7) / 2` (voir [[Bases C++ 02 — Variables, types & auto]]).

## Opérateurs de comparaison — un vrai `bool`

```cpp
bool egal = (a == b);   // le résultat est un bool natif, pas un int comme en C
a != b
a <  b
a <= b
```

> [!info] Différence avec le C
> En C, une comparaison produit un `int` (0 ou 1) faute de type booléen natif. En C++, `bool` existe depuis l'origine du langage : `a == b` a le type `bool`, ce qui rend l'intention explicite dans les signatures de fonctions et évite l'ambiguïté « est-ce un compteur ou une condition ? ».

## Le comparateur à trois voies `<=>` (C++20)

```cpp
#include <compare>

auto resultat = (a <=> b);
// resultat < 0  si a < b
// resultat == 0 si a == b
// resultat > 0  si a > b
```

Remplace en une seule opération l'écriture manuelle de `<`, `<=`, `>`, `>=`, `==`, `!=` — surtout utile lors de la surcharge d'opérateurs sur un type utilisateur (une seule définition de `<=>` génère automatiquement les six comparaisons). Détaillé dans [[C++ Moderne — Index des fiches]].

## Opérateurs logiques

```cpp
a && b    // ET logique — court-circuit : b non évalué si a est faux
a || b    // OU logique — court-circuit : b non évalué si a est vrai
!a        // NON logique
```

Identique au C dans la syntaxe, mais opère nativement sur des `bool` plutôt que sur des entiers réinterprétés.

## Opérateur ternaire

```cpp
int max = (a > b) ? a : b;
```

## Cas particuliers

> [!tip] La surcharge d'opérateurs existe en C++
> Contrairement au C, un type utilisateur (`class`/`struct`) peut redéfinir le sens de `+`, `==`, `<<`, etc. (`operator+`, `operator==`...). Une expression comme `point1 + point2` peut donc appeler du code utilisateur plutôt qu'une opération machine — abordé dans [[POO C++ — Index des fiches]]. En lisant du C++, ne pas supposer qu'un opérateur sur un objet fait toujours « ce qu'il ferait sur un `int` ».

> [!warning] Priorité des opérateurs : même piège qu'en C
> Les règles de priorité ne changent pas par rapport au C — voir la table complète dans [[Bases 03 — Opérateurs & expressions]]. En cas de doute, parenthéser reste la règle la plus fiable, d'autant plus vrai en C++ où `<<` peut être à la fois « décalage de bits » et « insertion dans un flux » (`std::cout << x`) selon le contexte.

## Prérequis & suite

- [[Bases C++ — Index des fiches]] ← retour à l'index du module
- [[Bases 03 — Opérateurs & expressions]] ← version C, référence pour la syntaxe commune
- [[Bases C++ 02 — Variables, types & auto]] ← précédent
- [[Bases C++ 04 — Conditions & boucles]] ← suite logique
