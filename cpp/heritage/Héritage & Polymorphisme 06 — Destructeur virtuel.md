#cpp #héritage #destructeur #virtual

## Le bug : détruire un objet dérivé via un pointeur de base

```cpp
class Animal {
public:
    ~Animal() { std::cout << "~Animal\n"; }   // ⚠️ destructeur NON virtuel
};

class Chien : public Animal {
public:
    Chien() { donnees = new int[100]; }
    ~Chien() { std::cout << "~Chien\n"; delete[] donnees; }
private:
    int* donnees;
};

Animal* a = new Chien();
delete a;   // ⚠️ affiche seulement "~Animal" — ~Chien() n'est JAMAIS appelé
```

> [!warning] Fuite mémoire et comportement indéterminé
> Sans `virtual` sur le destructeur de `Animal`, `delete a` résout l'appel à la **compilation** d'après le type statique de `a` (`Animal*`) — exactement le même piège de liaison statique que [[Héritage & Polymorphisme 02 — Redéfinition & masquage]], mais appliqué à la destruction. Résultat : `~Chien()` n'est jamais exécuté, le tableau `donnees` n'est jamais libéré (fuite mémoire), et le standard qualifie même ce cas de comportement indéterminé lorsque les types de base et dérivée diffèrent en taille.

## Le correctif : `virtual` sur le destructeur de la base

```cpp
class Animal {
public:
    virtual ~Animal() { std::cout << "~Animal\n"; }   // ✅ virtual
};

class Chien : public Animal {
public:
    Chien() { donnees = new int[100]; }
    ~Chien() override { std::cout << "~Chien\n"; delete[] donnees; }   // override — voir fiche 05
private:
    int* donnees;
};

Animal* a = new Chien();
delete a;   // ✅ affiche "~Chien" puis "~Animal" — les deux destructeurs s'exécutent, dans l'ordre inverse de construction
```

Une fois `~Animal()` déclaré `virtual`, `delete a` consulte la vtable (voir [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]]) pour trouver le vrai type dynamique de l'objet (`Chien`), appelle `~Chien()`, qui à son tour appelle automatiquement `~Animal()` — même ordre de destruction que [[Héritage & Polymorphisme 01 — Héritage simple]] (dérivée → base).

## La règle à retenir

> [!tip] Destructeur virtuel dès qu'une classe est destinée au polymorphisme
> Toute classe possédant au moins une méthode `virtual` (donc conçue pour être manipulée via un pointeur ou une référence de base) doit avoir un destructeur `virtual` — y compris une classe abstraite qui n'a que des méthodes pures (voir l'exemple `IComparable` de [[Héritage & Polymorphisme 04 — Classes abstraites & interfaces]], qui déclare `virtual ~IComparable() = default;`). Un simple `virtual ~Animal() = default;` suffit si aucune logique de destruction spécifique n'est nécessaire.

```cpp
class Animal {
public:
    virtual ~Animal() = default;   // ✅ forme la plus courante quand rien de spécial à faire
    virtual void parler() const = 0;
};
```

## Cas particuliers

> [!info] Pas nécessaire si la classe n'est jamais utilisée polymorphiquement
> Une classe sans aucune méthode `virtual`, jamais détruite via un pointeur vers une base, n'a pas besoin de destructeur virtuel — l'ajouter systématiquement fait payer à chaque objet le coût d'un pointeur de vtable (voir [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]]) sans bénéfice. La règle ne s'applique qu'aux classes de base d'une hiérarchie polymorphe.

> [!warning] Les classes standard non polymorphes ne doivent pas être héritées publiquement pour être détruites via leur pointeur
> `std::vector`, `std::string` n'ont pas de destructeur virtuel — hériter publiquement de l'une d'elles puis la détruire via `std::vector<int>*` reproduit exactement ce bug. Préférer la composition (avoir un `std::vector` comme membre) à l'héritage d'un conteneur standard.

## Prérequis & suite

- [[Héritage & Polymorphisme — Index des fiches]] ← retour à l'index du module
- [[Héritage & Polymorphisme 05 — override & final]] ← précédent
- [[POO C++ 02 — Constructeurs & Destructeurs]] ← prérequis (mécanique du destructeur)
- [[Héritage & Polymorphisme 07 — Héritage multiple & problème du diamant]] ← suite logique
