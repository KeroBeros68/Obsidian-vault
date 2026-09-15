#cpp #poo #classes #objets

## Déclarer une classe

```cpp
class Personne {
public:                          // section publique — voir POO C++ 04 pour le détail
    std::string nom;
    int age;

    void afficher() const {       // méthode — const = ne modifie pas l'objet
        std::cout << nom << " (" << age << " ans)\n";
    }
};
```

> [!info] Rappel — `class` vs `struct`
> Techniquement identiques (voir [[Bases C++ 07 — Structures (struct)]]) : une `class` a simplement ses membres `private` par défaut, contre `public` pour une `struct`. Ici, `public:` est explicite précisément parce que `class` l'exigerait sinon.

## Créer et utiliser un objet

```cpp
Personne p;              // objet — comme n'importe quelle variable
p.nom = "Alice";
p.age = 30;
p.afficher();             // "Alice (30 ans)"

Personne q{"Bob", 25};    // initialisation uniforme si les membres sont publics
```

Chaque objet possède son propre exemplaire des membres de données — modifier `p.nom` n'affecte pas `q.nom`.

```cpp
Personne p1{"Alice", 30};
Personne p2{"Bob", 25};

p1.afficher();   // Alice (30 ans)
p2.afficher();   // Bob (25 ans) — état complètement indépendant
```

## Membres : données et méthodes

```cpp
class Compteur {
public:
    int valeur = 0;             // donnée membre, avec valeur par défaut (voir Bases C++ 07)

    void incrementer() {         // méthode qui modifie l'objet
        valeur++;
    }

    int lire() const {            // méthode qui ne modifie pas l'objet → const
        return valeur;
    }
};

Compteur c;
c.incrementer();
c.incrementer();
std::cout << c.lire();   // 2
```

> [!tip] `const` sur une méthode qui ne modifie pas l'objet
> Marquer `const` toute méthode qui ne change pas l'état de l'objet permet de l'appeler aussi sur un objet ou une référence `const`, et documente l'intention. Le compilateur refuse toute tentative de modification d'un membre à l'intérieur d'une méthode `const`.

## Séparer déclaration et définition

Comme pour les fonctions (voir [[Bases C++ 01 — Compilation & structure d'un programme]]), une classe se déclare généralement dans un `.hpp` et ses méthodes se définissent dans un `.cpp`, préfixées par `NomClasse::` :

```cpp
// personne.hpp
class Personne {
public:
    std::string nom;
    int age;

    void afficher() const;    // déclaration seule
};

// personne.cpp
#include "personne.hpp"
#include <iostream>

void Personne::afficher() const {   // définition — NomClasse:: obligatoire
    std::cout << nom << " (" << age << " ans)\n";
}
```

> [!info] `::` — opérateur de résolution de portée
> `Personne::afficher` indique explicitement que cette définition appartient à la classe `Personne`. Sans ce préfixe, le compilateur ne saurait pas à quelle classe rattacher le corps de la méthode.

## Objets et tableaux/conteneurs

```cpp
Personne gens[2] = { {"Alice", 30}, {"Bob", 25} };

for (const auto& p : gens) {   // range-based for — voir Bases C++ 04
    p.afficher();
}
```

## Cas particuliers

> [!warning] Un objet non initialisé a des membres indéterminés
> ```cpp
> class Point { public: int x, y; };
> Point p;              // x et y non initialisés — comme une struct C ⚠️
> p.afficher();          // valeurs imprévisibles si affichées
> ```
> Sans constructeur ni valeurs par défaut sur les membres, une classe se comporte comme une struct C sur ce point. [[POO C++ 02 — Constructeurs & Destructeurs]] montre comment garantir un état initial valide systématiquement.

## Prérequis & suite

- [[POO C++ — Index des fiches]] ← retour à l'index du module
- [[Bases C++ 07 — Structures (struct)]] ← prérequis direct (méthodes dans une struct)
- [[POO C++ 02 — Constructeurs & Destructeurs]] ← suite logique
