#cpp #stl #std-function #callable

## Le problème : chaque lambda a un type unique et sans nom

```cpp
auto f1 = [](int a, int b) { return a + b; };
auto f2 = [](int a, int b) { return a - b; };

// f1 et f2 ont des types DIFFÉRENTS, générés par le compilateur — voir STL Algorithmes 01
std::vector<???> operations = {f1, f2};   // ❌ impossible d'écrire le type commun
```

`auto` (voir [[Bases C++ 02 — Variables, types & auto]]) fonctionne pour une variable individuelle, mais deux lambdas de signature identique n'ont pas pour autant le même type — impossible de les stocker dans le même conteneur sans un type commun explicite.

## `std::function` — une enveloppe à signature fixe

```cpp
#include <functional>

std::function<int(int, int)> f = [](int a, int b) { return a + b; };
f(3, 4);   // 7

f = [](int a, int b) { return a - b; };   // ✅ réassignable à n'importe quel appelable de même signature
f(3, 4);   // -1
```

`std::function<Retour(Params...)>` peut envelopper **n'importe quel** appelable ayant cette signature : une lambda, un pointeur de fonction, ou un foncteur (voir [[POO C++ 08 — Surcharge d'opérateurs]]).

```cpp
int addition(int a, int b) { return a + b; }        // fonction ordinaire

struct Multiplieur {                                    // foncteur
    int operator()(int a, int b) const { return a * b; }
};

std::vector<std::function<int(int, int)>> operations = {
    addition,
    Multiplieur(),
    [](int a, int b) { return a - b; }
};

for (auto& op : operations) {
    std::cout << op(6, 3) << " ";   // 9 18 3 — trois formes différentes, appelées uniformément
}
```

## Cas d'usage central : stocker des callbacks

```cpp
class Bouton {
public:
    void onClic(std::function<void()> callback) {
        this->callback = callback;
    }
    void declencher() { callback(); }

private:
    std::function<void()> callback;
};

Bouton b;
b.onClic([]() { std::cout << "cliqué !\n"; });
b.declencher();   // cliqué !
```

`std::function` permet à une classe de stocker un comportement personnalisable (callback, stratégie, gestionnaire d'événement) sans connaître à l'avance le type exact du code appelant.

## Le coût de `std::function`

> [!warning] Pas un simple pointeur de fonction
> `std::function` doit pouvoir envelopper des appelables de tailles très différentes (une lambda sans capture est minuscule, une lambda qui capture beaucoup de variables peut être volumineuse) — au-delà d'une petite taille interne, elle alloue de la mémoire sur le tas pour stocker l'appelable, et chaque appel passe par une indirection (proche d'un appel virtuel, voir [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]]). Un template générique (`template<typename F> void appliquer(F f)`, voir [[Templates C++ 01 — Function templates]]) reste résolu entièrement à la compilation, sans ce coût — à préférer dans un code sensible à la performance où le type de l'appelable est connu à la compilation.

> [!tip] `std::function` pour l'hétérogénéité, un template pour la performance
> Utiliser `std::function` quand plusieurs appelables de types différents doivent être stockés ensemble ou décidés à l'exécution (callback configurable, plugin) ; préférer un paramètre de template quand un seul appelable, connu à la compilation, doit simplement être passé à une fonction.

## `std::function` vide

```cpp
std::function<void()> f;   // vide — ne référence aucun appelable

if (f) {                     // ✅ convertible en bool — teste si un appelable est stocké
    f();
} else {
    std::cout << "aucun callback défini\n";
}

f();   // ❌ lève std::bad_function_call si f est vide et appelée directement
```

## Prérequis & suite

- [[STL Algorithmes — Index des fiches]] ← retour à l'index du module
- [[STL Algorithmes 02 — Lambdas avancées]] ← précédent
- [[Templates C++ 01 — Function templates]] ← prérequis (contraste coût compilation vs exécution)
- [[STL Algorithmes 04 — Recherche & test]] ← suite logique
