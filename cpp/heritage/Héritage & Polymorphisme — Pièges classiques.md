#cpp #héritage #pièges #erreurs #debugging

## 🪤 Piège 1 — Appel figé par liaison statique (oubli de `virtual`)

```cpp
class Animal { public: void parler() const { std::cout << "...\n"; } };   // ❌ pas virtual
class Chien : public Animal { public: void parler() const { std::cout << "Wouf !\n"; } };

Animal* a = new Chien();
a->parler();   // "..." — pas "Wouf !"
```

Ajouter `virtual` sur `Animal::parler` — voir [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]].

---

## 🪤 Piège 2 — Signature légèrement différente = masquage silencieux

```cpp
class Animal { public: virtual void parler(int volume) const {} };
class Chien : public Animal { public: void parler(int volum) const {} };   // faute de frappe, nouvelle méthode
```

Toujours écrire `override` : le compilateur refuse alors de compiler si la signature ne correspond à rien — voir [[Héritage & Polymorphisme 05 — override & final]].

---

## 🪤 Piège 3 — Object slicing par passage par valeur

```cpp
void afficher(Animal a) { a.parler(); }   // ⚠️ paramètre par valeur
Chien rex;
afficher(rex);   // affiche le comportement d'Animal, pas de Chien
```

Passer par référence ou pointeur (`const Animal&`, `Animal*`) — voir [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]].

---

## 🪤 Piège 4 — Classe dérivée toujours abstraite par oubli

```cpp
class Forme { public: virtual double aire() const = 0; };
class Rectangle : public Forme { };   // aire() non redéfinie

Rectangle r;   // ❌ erreur — Rectangle reste abstraite
```

Implémenter **toutes** les fonctions virtuelles pures héritées — voir [[Héritage & Polymorphisme 04 — Classes abstraites & interfaces]].

---

## 🪤 Piège 5 — Destructeur non virtuel dans une base polymorphe

```cpp
class Animal { public: ~Animal() {} };   // ❌ pas virtual
class Chien : public Animal { public: ~Chien() { delete[] donnees; } int* donnees; };

Animal* a = new Chien();
delete a;   // ⚠️ ~Chien() jamais appelé — fuite mémoire
```

`virtual ~Animal() = default;` dès qu'une classe est destinée au polymorphisme — voir [[Héritage & Polymorphisme 06 — Destructeur virtuel]].

---

## 🪤 Piège 6 — Diamant non résolu (accès ambigu)

```cpp
class Appareil { public: std::string numeroSerie; };
class Telephone : public Appareil {};
class AppareilPhoto : public Appareil {};
class Smartphone : public Telephone, public AppareilPhoto {};

Smartphone s;
s.numeroSerie = "X";   // ❌ ambigu — deux sous-objets Appareil distincts
```

`public virtual Appareil` dans `Telephone` et `AppareilPhoto` — voir [[Héritage & Polymorphisme 07 — Héritage multiple & problème du diamant]].

---

## 🪤 Piège 7 — `static_cast` en downcasting sans vérification

```cpp
Animal* a = new Chat();
Chien* c = static_cast<Chien*>(a);   // ⚠️ compile, aucune vérification
c->aboyer();                          // ❌ comportement indéterminé — a n'est pas un Chien
```

Utiliser `dynamic_cast` et vérifier le résultat (`nullptr` pour un pointeur) — voir [[Héritage & Polymorphisme 08 — Downcasting & dynamic_cast]].

---

## 🪤 Piège 8 — `dynamic_cast` sur un type non polymorphe

```cpp
class Animal { public: void parler() const {} };   // aucune méthode virtual
class Chien : public Animal {};

Animal* a = new Chien();
Chien* c = dynamic_cast<Chien*>(a);   // ❌ erreur de compilation — Animal n'est pas polymorphe
```

`dynamic_cast` exige au moins une méthode `virtual` dans la base (typiquement le destructeur) — voir [[Héritage & Polymorphisme 08 — Downcasting & dynamic_cast]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Appel figé par liaison statique | Ajouter `virtual` sur la méthode de base |
| Signature différente masquant silencieusement | Toujours écrire `override` |
| Object slicing par valeur | Passer par référence/pointeur |
| Classe dérivée restée abstraite | Implémenter toutes les fonctions virtuelles pures |
| Destructeur non virtuel dans une base polymorphe | `virtual ~Base() = default;` |
| Diamant non résolu | Héritage virtuel (`public virtual Base`) |
| `static_cast` en downcasting risqué | `dynamic_cast` + vérification |
| `dynamic_cast` sur type non polymorphe | Ajouter une méthode `virtual` (destructeur) dans la base |
