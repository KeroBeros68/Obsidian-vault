#cpp #héritage #masquage #liaison-statique

## Redéfinir une méthode sans `virtual`

```cpp
class Animal {
public:
    void parler() const { std::cout << "...\n"; }
};

class Chien : public Animal {
public:
    void parler() const { std::cout << "Wouf !\n"; }   // redéfinit parler()
};

Chien rex;
rex.parler();   // Wouf ! — appel direct sur un Chien, comportement attendu
```

Jusqu'ici, rien de surprenant. Le problème apparaît dès qu'on manipule l'objet à travers un pointeur ou une référence vers la classe de base.

## Le piège : liaison statique

```cpp
Animal* a = new Chien();
a->parler();   // ⚠️ affiche "..." — PAS "Wouf !"

delete a;
```

> [!warning] Sans `virtual`, le compilateur choisit la méthode à la compilation
> `a` a pour **type statique** `Animal*` (le type déclaré du pointeur), même s'il pointe réellement vers un `Chien` (son **type dynamique**, le type réel de l'objet en mémoire). Sans `virtual`, le compilateur décide *à la compilation*, uniquement d'après le type statique de `a`, que `a->parler()` signifie `Animal::parler()` — peu importe ce que `a` désigne réellement à l'exécution. C'est exactement le comportement qui motive les fonctions virtuelles, voir [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]].

```
Animal* a = new Chien();

a (type statique  : Animal*) ──┐
                                 ├──→ objet réel en mémoire (type dynamique : Chien)
a->parler() sans virtual        │
  → résolu au type STATIQUE ────┘   → Animal::parler()
```

## Masquage de nom (*name hiding*)

Redéfinir une méthode dans une classe dérivée ne surcharge pas seulement cette signature précise : elle **masque toutes les surcharges** de ce nom héritées de la base, même celles à signature différente.

```cpp
class Animal {
public:
    void parler() const { std::cout << "...\n"; }
    void parler(int volume) const { std::cout << "... (volume " << volume << ")\n"; }
};

class Chien : public Animal {
public:
    void parler() const { std::cout << "Wouf !\n"; }   // redéfinit UNE seule surcharge
};

Chien rex;
rex.parler();       // ✅ Wouf !
rex.parler(5);       // ❌ erreur de compilation — Animal::parler(int) est masquée, pas juste remplacée
```

> [!info] Différence avec la surcharge classique
> En [[Bases C++ 05 — Fonctions]], plusieurs fonctions au même nom mais à paramètres différents coexistent normalement. Ici, dès qu'une classe dérivée introduit **un seul** `parler` (quelle que soit sa signature), toutes les autres surcharges de `parler` héritées de la base deviennent invisibles par nom dans `Chien` — ce n'est pas une extension de l'ensemble de surcharges, c'est un masquage complet.

## Récupérer les surcharges masquées avec `using`

```cpp
class Chien : public Animal {
public:
    using Animal::parler;               // ✅ réintroduit toutes les surcharges de Animal::parler
    void parler() const { std::cout << "Wouf !\n"; }   // et Chien ajoute/redéfinit celle-ci
};

Chien rex;
rex.parler();     // Wouf !
rex.parler(5);     // ✅ ... (volume 5) — de nouveau accessible
```

## Prérequis & suite

- [[Héritage & Polymorphisme — Index des fiches]] ← retour à l'index du module
- [[Héritage & Polymorphisme 01 — Héritage simple]] ← précédent
- [[Bases C++ 05 — Fonctions]] ← prérequis (surcharge, pour contraster avec le masquage)
- [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]] ← suite logique — résout le piège de liaison statique
