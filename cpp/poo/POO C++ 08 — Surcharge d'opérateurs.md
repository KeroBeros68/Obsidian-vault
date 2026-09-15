#cpp #poo #operator #surcharge

## Rappel — ce qui a déjà été vu

[[Bases C++ 03 — Opérateurs & expressions]] a introduit la surcharge d'opérateurs en aperçu (`bool` natif en retour de comparaison, `<=>`), et [[POO C++ 07 — friend]] a détaillé `operator<<` en fonction amie. Cette fiche couvre la surcharge en méthode membre et les règles générales.

## Opérateur binaire en méthode membre

```cpp
class Vecteur2D {
public:
    Vecteur2D(double x, double y) : x(x), y(y) {}

    Vecteur2D operator+(const Vecteur2D& autre) const {   // this = opérande de gauche
        return Vecteur2D(x + autre.x, y + autre.y);
    }

    double x, y;
};

Vecteur2D a(1, 2), b(3, 4);
Vecteur2D c = a + b;   // équivaut à a.operator+(b) — this = a, autre = b
// c = (4, 6)
```

> [!info] `a + b` devient `a.operator+(b)`
> Écrire `a + b` sur un type utilisateur est du sucre syntaxique pour l'appel de méthode `a.operator+(b)` : `this` correspond à l'opérande de gauche (`a`), le paramètre à l'opérande de droite (`b`). C'est pour cette raison qu'un opérateur dont l'opérande de gauche n'est **pas** un objet de la classe (comme `std::cout << p`, voir [[POO C++ 07 — friend]]) ne peut pas être une méthode membre.

## Opérateur de comparaison

```cpp
class Vecteur2D {
public:
    bool operator==(const Vecteur2D& autre) const {
        return x == autre.x && y == autre.y;
    }
    double x, y;
};

Vecteur2D a(1, 2), b(1, 2);
a == b;   // true
```

> [!tip] `<=>` (C++20) pour générer les six comparaisons d'un coup
> ```cpp
> #include <compare>
> class Vecteur2D {
> public:
>     auto operator<=>(const Vecteur2D&) const = default;   // génère ==, !=, <, <=, >, >=
>     double x, y;
> };
> ```
> Voir [[Bases C++ 03 — Opérateurs & expressions]] — évite d'écrire manuellement les six opérateurs de comparaison un par un quand une comparaison membre à membre suffit.

## Opérateur d'indexation `operator[]`

```cpp
class Vecteur {
public:
    double& operator[](int i) { return donnees[i]; }              // accès modifiable
    const double& operator[](int i) const { return donnees[i]; }   // accès en lecture seule

private:
    double donnees[10];
};

Vecteur v;
v[0] = 3.14;              // ✅ appelle operator[] non-const, retourne une référence modifiable
std::cout << v[0];         // 3.14
```

> [!info] Deux surcharges, pas une seule
> Fournir à la fois une version `const` et non-`const` de `operator[]` permet à l'opérateur de fonctionner aussi bien sur un objet modifiable que sur un objet `const` — le compilateur choisit la bonne version selon la constance de l'objet appelant, exactement comme pour toute méthode (voir [[POO C++ 01 — Classes & Objets]]).

## Opérateur d'appel `operator()` — les foncteurs

```cpp
class Multiplieur {
public:
    Multiplieur(int facteur) : facteur(facteur) {}

    int operator()(int x) const {   // rend l'objet "appelable" comme une fonction
        return x * facteur;
    }

private:
    int facteur;
};

Multiplieur parTrois(3);
parTrois(5);   // 15 — parTrois se comporte comme une fonction
```

Un objet dont la classe définit `operator()` est appelé un **foncteur** — un objet qui se comporte comme une fonction, tout en conservant un état interne (`facteur` ici). Base conceptuelle des lambdas C++11, détaillées dans [[STL Algorithmes — Index des fiches]].

## Quels opérateurs peuvent être surchargés

> [!info] Limites de la surcharge d'opérateurs
> - Impossible de créer un nouvel opérateur (pas de `operator**` pour la puissance).
> - Impossible de changer l'arité d'un opérateur (`+` reste binaire) ou sa priorité.
> - Au moins un des opérandes doit être d'un type défini par l'utilisateur — impossible de redéfinir `int + int`.
> - `=`, `[]`, `()`, `->` doivent obligatoirement être des méthodes membres (jamais des fonctions libres/`friend`), contrairement à `+`, `==`, `<<`...

## Cas particuliers

> [!warning] Garder une sémantique intuitive
> Rien n'empêche techniquement de définir `operator+` pour qu'il soustraie — mais un lecteur du code s'attend légitimement à ce qu'un opérateur surchargé se comporte comme son équivalent sur les types natifs. S'écarter de cette attente sans raison impérative rend le code trompeur plutôt qu'expressif.

> [!warning] Ne pas retourner de référence vers un temporaire
> ```cpp
> Vecteur2D operator+(const Vecteur2D& autre) const {
>     Vecteur2D resultat(x + autre.x, y + autre.y);
>     return resultat;      // ✅ retour par valeur — copie ou déplacement, pas de référence pendante
> }
> ```
> Retourner `Vecteur2D&` au lieu de `Vecteur2D` ici créerait une référence vers un objet local détruit à la sortie de la fonction — même piège que [[Bases C++ 09 — Références]] "ne jamais référencer une variable locale". `operator+`, `operator-`... doivent retourner par valeur ; seul `operator=` (voir [[POO C++ 03 — Constructeur par copie & opérateur d'affectation]]) retourne `*this` par référence, car il modifie et renvoie un objet qui existe déjà.

## Prérequis & suite

- [[POO C++ — Index des fiches]] ← retour à l'index du module
- [[POO C++ 07 — friend]] ← précédent
- [[Bases C++ 03 — Opérateurs & expressions]] ← prérequis (aperçu initial de la surcharge)
- [[POO C++ 03 — Constructeur par copie & opérateur d'affectation]] ← prérequis (`operator=`)
- [[Héritage & Polymorphisme — Index des fiches]] ← suite logique du domaine C++
