#cpp #poo #constructeurs #destructeurs

## Le constructeur — garantir un état initial valide

Un constructeur est une méthode spéciale, appelée automatiquement à la création d'un objet, portant le même nom que la classe et sans type de retour.

```cpp
class Personne {
public:
    std::string nom;
    int age;

    Personne(std::string n, int a) {   // constructeur
        nom = n;
        age = a;
    }
};

Personne p("Alice", 30);   // le constructeur s'exécute automatiquement
Personne q{"Bob", 25};      // initialisation uniforme — appelle aussi le constructeur
```

Répond directement au problème soulevé en [[POO C++ 01 — Classes & Objets]] : avec un constructeur, `Personne p("Alice", 30);` ne peut pas exister avec des membres indéterminés.

## Liste d'initialisation — la forme recommandée

```cpp
class Personne {
public:
    std::string nom;
    int age;

    Personne(std::string n, int a) : nom(n), age(a) {   // ✅ liste d'initialisation
        // corps vide — les membres sont déjà initialisés ici
    }
};
```

> [!tip] Liste d'initialisation plutôt qu'affectation dans le corps
> ```cpp
> Personne(std::string n, int a) {
>     nom = n;   // ⚠️ nom est d'abord construit (vide), puis affecté — deux opérations
>     age = a;
> }
> Personne(std::string n, int a) : nom(n), age(a) {}   // ✅ construit directement avec la bonne valeur
> ```
> La liste d'initialisation construit chaque membre directement avec sa valeur finale — évite une construction par défaut suivie d'une affectation. Pour un membre `const` ou une référence (voir [[Bases C++ 09 — Références]]), elle est **obligatoire** : ces membres ne peuvent pas être affectés après construction.

```cpp
class Config {
public:
    const int id;          // membre const — doit être initialisé à la construction
    std::string& ref;       // membre référence — doit être initialisé à la construction

    Config(int i, std::string& r) : id(i), ref(r) {}   // ✅ seule forme possible
};
```

## Constructeur par défaut

```cpp
class Point {
public:
    int x, y;
};

Point p;   // ✅ constructeur par défaut généré automatiquement par le compilateur
```

> [!warning] Le constructeur par défaut disparaît dès qu'un autre constructeur est écrit
> ```cpp
> class Personne {
> public:
>     Personne(std::string n) : nom(n) {}
>     std::string nom;
> };
>
> Personne p;          // ❌ erreur de compilation — plus de constructeur par défaut implicite
> Personne p("Alice");  // ✅
> ```
> Pour le récupérer explicitement : `Personne() = default;`.

## Surcharge de constructeurs

Comme pour les fonctions ([[Bases C++ 05 — Fonctions]]), plusieurs constructeurs peuvent coexister avec des paramètres différents :

```cpp
class Rectangle {
public:
    int largeur, hauteur;

    Rectangle() : largeur(1), hauteur(1) {}                    // carré unité par défaut
    Rectangle(int cote) : largeur(cote), hauteur(cote) {}       // carré
    Rectangle(int l, int h) : largeur(l), hauteur(h) {}         // rectangle
};

Rectangle r1;         // 1x1
Rectangle r2(5);       // 5x5
Rectangle r3(4, 6);    // 4x6
```

## Constructeurs délégants (C++11)

```cpp
class Rectangle {
public:
    int largeur, hauteur;

    Rectangle(int l, int h) : largeur(l), hauteur(h) {}
    Rectangle(int cote) : Rectangle(cote, cote) {}   // délègue au constructeur (int, int)
    Rectangle() : Rectangle(1) {}                     // délègue au constructeur (int)
};
```

Évite de dupliquer la logique d'initialisation entre plusieurs constructeurs.

## `explicit` — éviter les conversions implicites

```cpp
class Rectangle {
public:
    Rectangle(int cote) : largeur(cote), hauteur(cote) {}
    int largeur, hauteur;
};

void afficherAire(Rectangle r) { std::cout << r.largeur * r.hauteur << "\n"; }

afficherAire(5);   // ⚠️ compile — 5 est implicitement converti en Rectangle(5)
```

```cpp
class Rectangle {
public:
    explicit Rectangle(int cote) : largeur(cote), hauteur(cote) {}   // ✅
    int largeur, hauteur;
};

afficherAire(5);              // ❌ erreur de compilation — conversion implicite interdite
afficherAire(Rectangle(5));   // ✅ conversion explicite requise
```

> [!tip] `explicit` par défaut sur un constructeur à un seul paramètre
> Sans `explicit`, tout constructeur acceptant un seul argument définit une conversion implicite silencieuse depuis ce type — souvent une source de bugs inattendus. Réflexe recommandé : ajouter `explicit`, et ne l'omettre que si la conversion implicite est réellement voulue.

## Le destructeur

```cpp
class Ressource {
public:
    Ressource() { std::cout << "acquisition\n"; }
    ~Ressource() { std::cout << "libération\n"; }   // destructeur — ~ + nom de la classe
};

void f() {
    Ressource r;
    std::cout << "utilisation\n";
}   // ← ~Ressource() appelé ici automatiquement, à la sortie du bloc

f();
// affiche : acquisition / utilisation / libération
```

> [!info] Aperçu RAII
> Ce mécanisme — libération automatique et garantie à la fin de la portée — est la base du RAII (*Resource Acquisition Is Initialization*), le principe central de gestion de ressources en C++ (mémoire, fichiers, verrous). Détaillé dans [[Mémoire moderne C++ — Index des fiches]].

## Prérequis & suite

- [[POO C++ — Index des fiches]] ← retour à l'index du module
- [[POO C++ 01 — Classes & Objets]] ← précédent
- [[Bases C++ 09 — Références]] ← prérequis pour les membres référence dans une liste d'initialisation
- [[POO C++ 03 — Constructeur par copie & opérateur d'affectation]] ← suite logique
