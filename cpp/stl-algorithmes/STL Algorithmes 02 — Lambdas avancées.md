#cpp #stl #lambdas #avancé

## Lambdas génériques (C++14) — `auto` en paramètre

```cpp
auto addition = [](auto a, auto b) {   // ✅ auto dans les paramètres — comme un template
    return a + b;
};

addition(3, 4);        // int
addition(3.5, 2.1);      // double
addition(std::string("a"), std::string("b"));   // std::string
```

> [!info] Équivalent à un `operator()` template
> Une lambda avec des paramètres `auto` génère, en coulisse, une classe dont `operator()` est lui-même un function template ([[Templates C++ 01 — Function templates]]) — même mécanisme de déduction, juste sans avoir à écrire `template<typename T>` explicitement.

## `mutable` — modifier une capture par valeur

```cpp
int compteur = 0;

auto incrementer = [compteur]() mutable {   // ✅ mutable — autorise la modification de la copie
    compteur++;
    return compteur;
};

incrementer();   // 1
incrementer();    // 2 — la copie interne à la lambda progresse
std::cout << compteur;   // 0 — l'original, capturé par valeur, reste inchangé
```

> [!info] Une lambda est `const` par défaut
> Rappel de [[POO C++ 01 — Classes & Objets]] : `operator()` généré pour une capture par valeur est `const` par défaut, comme n'importe quelle méthode qui ne devrait pas modifier l'objet. `mutable` retire ce `const`, permettant de modifier les *copies* capturées d'un appel à l'autre — sans jamais affecter les variables originales de la portée englobante (contrairement à `[&compteur]`, qui les modifierait directement).

## Capturer `this` — accéder aux membres depuis une méthode

```cpp
class Compteur {
public:
    void executer() {
        auto f = [this]() { valeur++; };   // capture le pointeur this — voir POO C++ 06
        f();
        f();
        std::cout << valeur;   // 2
    }
private:
    int valeur = 0;
};
```

> [!warning] `[this]` capture un pointeur, pas une copie de l'objet
> Si la lambda survit plus longtemps que l'objet qui l'a créée (stockée pour un usage différé, passée à un thread...), `[this]` devient un pointeur pendouillant dès que l'objet est détruit — même piège que [[Bases C++ 09 — Références]] avec une référence vers une variable locale.

## Capturer `*this` — copie complète de l'objet (C++17)

```cpp
auto f = [*this]() { std::cout << valeur; };   // ✅ copie l'objet entier dans la lambda
```

> [!tip] `[*this]` pour une lambda qui doit survivre à son objet d'origine
> Copier l'objet entier dans la lambda (plutôt qu'un simple pointeur) élimine le risque de pointeur pendouillant vu ci-dessus — au prix d'une copie complète de l'objet. Pertinent pour une lambda transmise à un thread ou stockée au-delà de la durée de vie prévisible de l'objet.

## Init-capture (C++14) — capturer une expression, pas juste une variable

```cpp
auto ptr = std::make_unique<int>(42);

auto f = [p = std::move(ptr)]() {   // ✅ déplace ptr DANS la lambda — voir Mémoire moderne C++ 06
    std::cout << *p << "\n";
};
// ptr est maintenant vide — sa propriété a été transférée à la lambda

auto g = [carre = seuil * seuil]() {   // capture le RÉSULTAT d'un calcul, pas seuil lui-même
    return carre;
};
```

> [!info] Utile pour capturer un `unique_ptr`
> [[Mémoire moderne C++ 03 — std::unique_ptr]] a montré qu'un `unique_ptr` ne peut pas être copié — `[ptr]` (capture par valeur classique) échouerait donc à la compilation. `[p = std::move(ptr)]` est la seule façon de faire entrer un objet non copiable dans une lambda : l'init-capture définit une nouvelle variable membre de la lambda, initialisée par n'importe quelle expression, y compris un déplacement.

## Prérequis & suite

- [[STL Algorithmes — Index des fiches]] ← retour à l'index du module
- [[STL Algorithmes 01 — Lambdas]] ← précédent
- [[Mémoire moderne C++ 03 — std::unique_ptr]] ← prérequis (non-copiabilité, motive l'init-capture)
- [[STL Algorithmes 03 — std::function]] ← suite logique
