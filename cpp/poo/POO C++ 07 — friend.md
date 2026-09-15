#cpp #poo #friend

## Fonction amie — contourner l'encapsulation, ponctuellement

`friend` autorise une fonction (ou une classe) extérieure à accéder aux membres `private`/`protected` d'une classe — une dérogation explicite à l'encapsulation vue en [[POO C++ 04 — Encapsulation]].

```cpp
class Point {
public:
    Point(int x, int y) : x(x), y(y) {}

    friend void afficher(const Point& p);   // déclaration d'amitié — dans la classe

private:
    int x, y;
};

void afficher(const Point& p) {              // définition — PAS de Point:: devant, ce n'est pas une méthode
    std::cout << "(" << p.x << ", " << p.y << ")\n";   // ✅ accès direct à p.x/p.y, privés
}

Point pt(3, 4);
afficher(pt);   // (3, 4)
```

> [!info] `friend` déclare, ne définit pas
> La ligne `friend void afficher(const Point& p);` à l'intérieur de la classe ne fait qu'autoriser l'accès — `afficher` reste une fonction libre ordinaire, définie et appelée comme telle, sans `Point::` ni `this`.

## Cas d'usage le plus courant : surcharger `<<`

```cpp
class Point {
public:
    Point(int x, int y) : x(x), y(y) {}

    friend std::ostream& operator<<(std::ostream& os, const Point& p);

private:
    int x, y;
};

std::ostream& operator<<(std::ostream& os, const Point& p) {
    os << "(" << p.x << ", " << p.y << ")";
    return os;
}

Point pt(3, 4);
std::cout << pt << "\n";   // (3, 4) — grâce à l'opérateur surchargé
```

> [!info] Pourquoi `friend` est nécessaire ici
> `std::cout << pt` appelle `operator<<(std::cout, pt)` : l'opérande de gauche est un `std::ostream`, pas un `Point` — cette fonction ne peut donc pas être une méthode de `Point` (une méthode a toujours l'objet de la classe comme opérande de gauche implicite, via `this`). Elle doit être une fonction libre, et `friend` lui donne l'accès aux membres privés dont elle a besoin pour afficher `x`/`y`. Détaillé dans [[POO C++ 08 — Surcharge d'opérateurs]].

## Classe amie

```cpp
class Moteur {
private:
    int puissance = 300;
    friend class Voiture;   // Voiture a accès à TOUS les membres privés de Moteur
};

class Voiture {
public:
    void afficherPuissance(const Moteur& m) {
        std::cout << m.puissance << "\n";   // ✅ accès direct, grâce à friend class Voiture
    }
};
```

## Ce que `friend` n'est PAS

> [!warning] L'amitié n'est ni symétrique, ni héritée, ni transitive
> - **Non symétrique** : `Moteur` déclare `Voiture` amie, mais `Voiture` ne donne pas automatiquement accès à ses propres membres privés à `Moteur`.
> - **Non héritée** : si `Voiture` a une classe dérivée `VoitureSport`, celle-ci n'est pas automatiquement amie de `Moteur`.
> - **Non transitive** : si `Voiture` est amie de `Moteur`, et qu'une autre classe `Garage` est amie de `Voiture`, `Garage` n'a aucun accès privilégié à `Moteur`.

## Cas particuliers

> [!tip] Utiliser `friend` avec parcimonie
> Chaque `friend` est une brèche délibérée dans l'encapsulation d'une classe — utile pour des cas précis (opérateurs non-membres, classes étroitement couplées par conception comme un conteneur et son itérateur), mais un usage excessif signale souvent qu'un découpage différent des responsabilités entre les classes serait préférable à une multiplication des accès privilégiés.

## Prérequis & suite

- [[POO C++ — Index des fiches]] ← retour à l'index du module
- [[POO C++ 06 — this]] ← précédent
- [[POO C++ 04 — Encapsulation]] ← prérequis (ce que `friend` contourne délibérément)
- [[POO C++ 08 — Surcharge d'opérateurs]] ← suite logique, cas d'usage principal de `friend`
