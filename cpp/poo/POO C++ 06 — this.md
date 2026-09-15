#cpp #poo #this

## `this` — pointeur implicite vers l'objet courant

Dans toute méthode non statique, `this` est un pointeur implicite vers l'objet sur lequel la méthode a été appelée.

```cpp
class Point {
public:
    int x, y;

    void afficher() const {
        std::cout << this->x << ", " << this->y << "\n";   // this->x équivaut à x
        std::cout << x << ", " << y << "\n";                  // ✅ forme habituelle, this implicite
    }
};
```

`x` seul et `this->x` désignent exactement la même chose — le compilateur insère `this->` implicitement à chaque accès à un membre à l'intérieur d'une méthode. C'est ce mécanisme qui explique pourquoi une méthode statique (voir [[POO C++ 05 — Membres statiques]]) ne peut pas accéder aux membres normaux : elle n'a pas de `this`.

## Lever l'ambiguïté nom de paramètre / nom de membre

```cpp
class Personne {
public:
    std::string nom;

    Personne(std::string nom) {   // paramètre nom masque le membre nom
        this->nom = nom;           // this->nom = le membre, nom seul = le paramètre
    }
};
```

> [!tip] Alternative : préférer la liste d'initialisation
> ```cpp
> Personne(std::string nom) : nom(nom) {}   // ✅ dans la liste, pas d'ambiguïté à résoudre
> ```
> Voir [[POO C++ 02 — Constructeurs & Destructeurs]] — la liste d'initialisation distingue déjà `nom(nom)` (membre à gauche, paramètre à droite) sans nécessiter `this->`. `this->` reste utile en dehors du constructeur, dans le corps d'une méthode.

## Chaînage de méthodes (*fluent interface*)

```cpp
class Requete {
public:
    Requete& ou(std::string condition) {
        conditions += " OU " + condition;
        return *this;             // *this déréférence le pointeur → retourne l'objet lui-même
    }
    Requete& et(std::string condition) {
        conditions += " ET " + condition;
        return *this;
    }

private:
    std::string conditions;
};

Requete r;
r.et("age > 18").ou("statut = 'admin'");   // chaînage — chaque appel retourne *this
```

> [!info] `this` vs `*this`
> `this` est un pointeur (`Requete*`) : il désigne l'adresse de l'objet. `*this` le déréférence et désigne l'objet lui-même — c'est ce qu'il faut retourner (par référence, `Requete&`) pour permettre d'enchaîner un nouvel appel de méthode directement sur le résultat.

## `this` dans une méthode `const`

```cpp
class Point {
public:
    int x;

    void deplacer(int dx) {         // méthode non-const
        this->x += dx;               // ✅ this a le type Point*
    }
    void afficher() const {           // méthode const
        this->x = 0;                  // ❌ erreur — this a le type const Point* ici
    }
};
```

Dans une méthode `const` (voir [[POO C++ 01 — Classes & Objets]]), le type de `this` devient lui-même `const` — c'est le mécanisme exact par lequel le compilateur interdit toute modification des membres.

## Cas particuliers

> [!warning] `this` ne peut jamais être réassigné
> `this` n'est pas une variable ordinaire : c'est un pointeur en lecture seule fourni par le compilateur pour la durée de l'appel de méthode. Écrire `this = &autreObjet;` est une erreur de compilation — contrairement à un pointeur classique (voir [[Pointeurs 01 — Adresses & déclaration]]), `this` ne peut pas être réassigné à une autre adresse.

## Prérequis & suite

- [[POO C++ — Index des fiches]] ← retour à l'index du module
- [[POO C++ 05 — Membres statiques]] ← précédent
- [[POO C++ 02 — Constructeurs & Destructeurs]] ← prérequis (liste d'initialisation, alternative à `this->`)
- [[POO C++ 07 — friend]] ← suite logique
