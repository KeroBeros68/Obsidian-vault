#cpp #héritage #abstraction #interfaces

## Fonction virtuelle pure — `= 0`

```cpp
class Forme {
public:
    virtual double aire() const = 0;   // fonction virtuelle PURE — pas de corps fourni ici
};
```

`= 0` déclare une méthode que `Forme` ne définit pas elle-même : elle délègue entièrement l'implémentation aux classes dérivées. Une classe contenant au moins une fonction virtuelle pure est une **classe abstraite**.

## Une classe abstraite ne peut pas être instanciée

```cpp
Forme f;   // ❌ erreur de compilation — Forme est abstraite (aire() n'a pas de corps)
```

```cpp
class Cercle : public Forme {
public:
    Cercle(double rayon) : rayon(rayon) {}

    double aire() const override {   // ✅ fournit une implémentation — override, voir fiche 05
        return 3.14159 * rayon * rayon;
    }

private:
    double rayon;
};

Cercle c(2.0);
std::cout << c.aire();   // 12.566...
```

> [!warning] Une classe dérivée qui n'implémente pas toutes les fonctions pures reste abstraite
> ```cpp
> class Rectangle : public Forme {
>     // aire() non redéfinie
> };
> Rectangle r;   // ❌ toujours abstraite — erreur de compilation
> ```
> Il faut fournir un corps à **chaque** fonction virtuelle pure héritée pour qu'une classe devienne concrète (instanciable).

## Le cas d'usage central : le polymorphisme via une base abstraite

```cpp
class Rectangle : public Forme {
public:
    Rectangle(double l, double h) : largeur(l), hauteur(h) {}
    double aire() const override { return largeur * hauteur; }
private:
    double largeur, hauteur;
};

std::vector<Forme*> formes;
formes.push_back(new Cercle(2.0));
formes.push_back(new Rectangle(3.0, 4.0));

for (Forme* f : formes) {
    std::cout << f->aire() << "\n";   // 12.56... / 12
}
```

> [!info] Impossible d'instancier `Forme`, mais possible de la pointer
> Bien qu'on ne puisse jamais écrire `Forme f;`, un `Forme*` ou une `Forme&` peut parfaitement désigner un objet concret (`Cercle`, `Rectangle`) — c'est exactement ce qui rend le polymorphisme utile : le code qui manipule `std::vector<Forme*>` n'a besoin de connaître ni `Cercle` ni `Rectangle`, seulement l'interface commune `Forme`.

## Classe abstraite vs interface pure

```cpp
class Forme {          // classe abstraite "classique" — peut mélanger pur et concret
public:
    virtual double aire() const = 0;               // pure — pas d'implémentation
    virtual void afficher() const {                // non pure — implémentation par défaut fournie
        std::cout << "Forme d'aire " << aire() << "\n";
    }
    std::string couleur = "noir";                    // peut avoir des données membres
};

class IComparable {    // interface pure — uniquement des fonctions virtuelles pures
public:
    virtual bool comparer(const IComparable& autre) const = 0;
    virtual ~IComparable() = default;                 // voir fiche 06 — destructeur virtuel
    // aucune donnée membre
};
```

> [!info] Le C++ ne distingue pas syntaxiquement les deux
> Contrairement à des langages qui ont un mot-clé `interface` dédié, le C++ n'a qu'un seul mécanisme : la classe abstraite via `= 0`. Rien n'empêche de mélanger méthodes pures, méthodes concrètes et données membres dans la même classe (comme `Forme` ci-dessus). Le terme **« interface »** en C++ désigne par convention une classe abstraite qui ne contient que des fonctions virtuelles pures et aucune donnée — une discipline volontaire, pas une contrainte du langage.

## Cas particuliers

> [!tip] Une classe abstraite peut avoir un constructeur
> ```cpp
> class Forme {
> public:
>     Forme(std::string nom) : nom(nom) {}   // ✅ valide, appelé depuis les classes dérivées
>     virtual double aire() const = 0;
> protected:
>     std::string nom;
> };
> ```
> Le constructeur de `Forme` s'exécute normalement lors de la construction d'un `Cercle` ou d'un `Rectangle` (voir [[Héritage & Polymorphisme 01 — Héritage simple]]) — seule l'instanciation directe de `Forme` elle-même est interdite.

## Prérequis & suite

- [[Héritage & Polymorphisme — Index des fiches]] ← retour à l'index du module
- [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]] ← précédent
- [[Héritage & Polymorphisme 05 — override & final]] ← suite logique
- [[Héritage & Polymorphisme 06 — Destructeur virtuel]] ← indispensable dès qu'on supprime un objet via un pointeur vers une base abstraite
