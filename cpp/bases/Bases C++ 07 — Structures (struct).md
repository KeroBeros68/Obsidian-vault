#cpp #bases #struct #structures

## Déclarer et utiliser une struct — sans `typedef`

```cpp
struct Point {
    int x;
    int y;
};

Point p;              // ✅ pas besoin du mot-clé "struct" devant, contrairement au C
p.x = 3;
p.y = 7;

Point q = {3, 7};      // initialisation positionnelle
Point r{3, 7};          // initialisation uniforme — voir Bases C++ 02
Point s = {.x = 3, .y = 7};  // initialisation désignée (C++20, existait déjà en C99)
```

> [!info] Différence avec le C
> En C, `struct Point p;` exige le mot-clé `struct` sauf à passer par un `typedef` (voir [[Bases 07 — Structures (struct)]]). En C++, le nom de la struct devient directement un nom de type utilisable — le `typedef struct { ... } Point;` du C est un non-sens en C++, `struct Point { ... };` suffit.

## Accès aux membres, structs imbriquées, tableau de structs, alignement

Identique au C — voir [[Bases 07 — Structures (struct)]] pour le détail complet (`.` pour un objet, `->` pour un pointeur, imbrication, padding/alignement, `offsetof`).

```cpp
Point p{1, 2};
Point* ptr = &p;
ptr->x        // accès via pointeur — même syntaxe qu'en C
```

## Une struct peut avoir des méthodes

Différence majeure avec le C : une struct C++ peut contenir des **fonctions membres**, pas seulement des données.

```cpp
struct Point {
    int x;
    int y;

    void afficher() const {           // méthode — const = ne modifie pas l'objet
        std::cout << "(" << x << ", " << y << ")\n";
    }

    void deplacer(int dx, int dy) {
        x += dx;
        y += dy;
    }
};

Point p{1, 2};
p.afficher();       // (1, 2) — pas de pointeur ni d'adresse à passer explicitement
p.deplacer(3, 4);
p.afficher();       // (4, 6)
```

Comparer avec la version C, qui doit passer un pointeur explicite (`deplacer(&p, 3, 4)`) car une fonction C ne peut pas être "attachée" à un type — voir [[Bases 07 — Structures (struct)]] section "Structs et fonctions".

> [!info] `struct` vs `class` : uniquement une question de visibilité par défaut
> En C++, `struct` et `class` sont la même chose sur le plan technique (les deux peuvent avoir des méthodes, des constructeurs, de l'héritage). La seule différence : les membres d'une `struct` sont `public` par défaut, ceux d'une `class` sont `private` par défaut. Convention courante : `struct` pour un regroupement de données simples sans invariant à protéger, `class` dès qu'il y a une logique d'encapsulation — détaillé dans [[POO C++ — Index des fiches]].

## Valeurs par défaut des membres

```cpp
struct Config {
    int timeout = 30;        // valeur par défaut si non précisée à l'initialisation
    bool verbose = false;
};

Config c1;               // timeout = 30, verbose = false
Config c2{60};            // timeout = 60, verbose = false
Config c3{60, true};      // timeout = 60, verbose = true
```

Impossible en C : une struct C ne peut pas porter de valeur par défaut, chaque variable doit être initialisée explicitement à chaque déclaration.

## Passer une struct à une fonction

```cpp
void afficher(Point p);          // copie — comme en C
void afficher(const Point& p);   // ✅ pas de copie, pas de modification possible
void deplacer(Point& p, int dx, int dy);  // référence non-const — modifie l'original
```

> [!tip] Référence plutôt que pointeur
> Le C n'a que le pointeur (`Point*`) pour éviter une copie ou permettre une modification. Le C++ ajoute la référence (`Point&`), à la syntaxe plus légère (pas de `&`/`->` à l'appel) — voir [[Bases C++ 09 — Références]] pour le détail complet du choix entre valeur, référence et référence constante.

## Prérequis & suite

- [[Bases C++ — Index des fiches]] ← retour à l'index du module
- [[Bases 07 — Structures (struct)]] ← version C, référence pour le socle commun (alignement, imbrication)
- [[Bases C++ 06 — Tableaux & std::string]] ← précédent
- [[Bases C++ 09 — Références]] ← approfondit le passage par référence utilisé ici
- [[POO C++ — Index des fiches]] ← suite logique : encapsulation, constructeurs, `class`
- [[Bases C++ 08 — Entrées & sorties (iostream)]] ← suite immédiate dans ce module
