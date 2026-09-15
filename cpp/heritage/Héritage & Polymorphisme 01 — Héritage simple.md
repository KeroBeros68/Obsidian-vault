#cpp #héritage #classes

## Déclarer une classe dérivée

```cpp
class Animal {
public:
    Animal(std::string nom) : nom(nom) {}

    void manger() const {
        std::cout << nom << " mange\n";
    }

protected:
    std::string nom;   // protected — voir POO C++ 04 : accessible aussi depuis les classes dérivées
};

class Chien : public Animal {   // Chien hérite publiquement de Animal
public:
    Chien(std::string nom) : Animal(nom) {}   // appelle le constructeur de la base

    void aboyer() const {
        std::cout << nom << " aboie\n";   // ✅ nom est protected, accessible ici
    }
};

Chien rex("Rex");
rex.manger();    // Rex mange   — méthode héritée de Animal
rex.aboyer();     // Rex aboie   — méthode propre à Chien
```

`Chien` hérite de tous les membres `public` et `protected` de `Animal` — `rex` possède à la fois les capacités d'`Animal` et celles ajoutées par `Chien`. C'est la relation **« est-un »** (*is-a*) : un `Chien` **est un** `Animal`.

## Le constructeur de la base doit être appelé

```cpp
class Chien : public Animal {
public:
    Chien(std::string nom) {           // ⚠️ n'appelle pas explicitement Animal(nom)
        // Animal() par défaut est appelé implicitement ici — erreur si Animal n'en a pas
    }
};
```

> [!warning] Pas de constructeur par défaut dans la base → obligation d'appeler explicitement
> Si `Animal` ne définit **aucun** constructeur sans paramètre, le code ci-dessus ne compile pas : le compilateur tente d'appeler `Animal()` implicitement avant d'entrer dans le corps de `Chien(std::string nom)`, et cette surcharge n'existe pas. Il faut appeler explicitement le constructeur voulu dans la liste d'initialisation : `Chien(std::string nom) : Animal(nom) {}` — voir [[POO C++ 02 — Constructeurs & Destructeurs]] pour la syntaxe de liste d'initialisation, ici appliquée à la classe de base plutôt qu'à un membre.

## Ordre de construction et de destruction

```cpp
class Animal {
public:
    Animal() { std::cout << "Animal construit\n"; }
    ~Animal() { std::cout << "Animal détruit\n"; }
};

class Chien : public Animal {
public:
    Chien() { std::cout << "Chien construit\n"; }
    ~Chien() { std::cout << "Chien détruit\n"; }
};

Chien rex;
// affiche à la construction : Animal construit / Chien construit
// affiche à la destruction  : Chien détruit / Animal détruit
```

> [!info] Construction base → dérivée, destruction dérivée → base
> La classe de base est toujours entièrement construite avant que le corps du constructeur de la classe dérivée ne s'exécute — logique, puisque `Chien` peut avoir besoin d'un `Animal` déjà valide. La destruction se fait dans l'ordre exactement inverse.

## Accéder explicitement à une méthode de la base

```cpp
class Chien : public Animal {
public:
    Chien(std::string nom) : Animal(nom) {}

    void manger() const {              // redéfinit manger() — voir fiche suivante
        Animal::manger();                // appelle explicitement la version de la base
        std::cout << nom << " remue la queue en mangeant\n";
    }
};
```

`Base::methode()` permet d'appeler explicitement la version de la classe de base même si elle est masquée dans la classe dérivée — utile pour étendre un comportement plutôt que le remplacer entièrement. Détaillé en [[Héritage & Polymorphisme 02 — Redéfinition & masquage]].

## Les trois formes d'héritage

```cpp
class A : public Base    { /* ... */ };   // le cas quasi systématique — relation "est-un"
class B : protected Base { /* ... */ };   // rare
class C : private Base   { /* ... */ };   // rare — réutilisation d'implémentation sans relation "est-un"
```

> [!info] `public` dans l'immense majorité des cas
> L'héritage `protected` et `private` changent le niveau d'accès des membres hérités dans la classe dérivée elle-même, sans exprimer de relation « est-un » vis-à-vis de l'extérieur. En pratique, l'héritage public domine largement — les deux autres formes sont volontairement laissées de côté ici, hors du périmètre courant.

## Cas particuliers

> [!warning] Les membres `private` de la base restent inaccessibles
> ```cpp
> class Animal {
> private:
>     int age;
> };
> class Chien : public Animal {
>     void f() { age = 3; }   // ❌ erreur — age est private dans Animal, même en héritant
> };
> ```
> Seuls `protected` et `public` sont hérités avec accès direct — voir [[POO C++ 04 — Encapsulation]]. Un membre `private` de la base reste entièrement encapsulé, y compris pour ses propres classes dérivées.

## Prérequis & suite

- [[Héritage & Polymorphisme — Index des fiches]] ← retour à l'index du module
- [[POO C++ 04 — Encapsulation]] ← prérequis (`protected`, niveaux d'accès)
- [[POO C++ 02 — Constructeurs & Destructeurs]] ← prérequis (liste d'initialisation)
- [[Héritage & Polymorphisme 02 — Redéfinition & masquage]] ← suite logique
