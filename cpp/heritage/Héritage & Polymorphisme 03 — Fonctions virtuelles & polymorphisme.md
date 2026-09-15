#cpp #héritage #virtual #polymorphisme

## `virtual` — résoudre le piège de la liaison statique

```cpp
class Animal {
public:
    virtual void parler() const { std::cout << "...\n"; }   // ✅ virtual
};

class Chien : public Animal {
public:
    void parler() const override { std::cout << "Wouf !\n"; }   // override — voir fiche 05
};

Animal* a = new Chien();
a->parler();   // ✅ Wouf ! — la bonne version est choisie à l'EXÉCUTION, pas à la compilation

delete a;
```

Exactement le même code que dans [[Héritage & Polymorphisme 02 — Redéfinition & masquage]], à un seul mot-clé près (`virtual` sur `Animal::parler`) — le résultat change complètement : c'est le type **dynamique** de l'objet (`Chien`), pas le type statique du pointeur (`Animal*`), qui détermine la méthode appelée.

## Le cas d'usage central : conteneur polymorphe

```cpp
class Chat : public Animal {
public:
    void parler() const override { std::cout << "Miaou !\n"; }
};

std::vector<Animal*> animaux;
animaux.push_back(new Chien());
animaux.push_back(new Chat());
animaux.push_back(new Animal());

for (Animal* a : animaux) {
    a->parler();   // Wouf ! / Miaou ! / ...
}
```

C'est la raison d'être du polymorphisme : manipuler une collection d'objets de types différents (mais dérivant d'une base commune) de façon uniforme, chacun réagissant selon son propre type réel — impossible sans `virtual`, où la boucle afficherait `...` trois fois (voir la fiche précédente).

## Mécanisme : la table virtuelle (vtable) — aperçu

> [!info] Comment ça fonctionne en interne
> Une classe qui déclare au moins une méthode `virtual` embarque, dans chaque objet, un pointeur caché vers une **table virtuelle** (vtable) — un tableau de pointeurs vers les implémentations réelles des méthodes virtuelles de son type dynamique. Appeler une méthode virtuelle consulte cette table à l'exécution plutôt que de résoudre l'adresse directement à la compilation. Coût : un pointeur supplémentaire par objet, et une indirection par appel virtuel — négligeable dans l'immense majorité des cas face au bénéfice du polymorphisme.

## `virtual` est "collant"

```cpp
class Animal {
public:
    virtual void parler() const { /* ... */ }
};
class Chien : public Animal {
public:
    void parler() const { /* ... */ }   // reste virtuelle, même sans réécrire "virtual"
};
class ChienDeChasse : public Chien {
public:
    void parler() const { /* ... */ }   // reste virtuelle également, un niveau plus loin
};
```

Une fois une méthode déclarée `virtual` dans une classe de base, toute redéfinition dans une classe dérivée (à n'importe quel niveau de la hiérarchie) reste virtuelle, que le mot-clé soit répété ou non. Le répéter n'est pas nécessaire mais reste une pratique lisible ; `override` (fiche 05) est la façon moderne et sûre de le signaler.

## Le slicing — piège quand on ne passe pas par pointeur/référence

```cpp
void afficher(Animal a) {   // ⚠️ paramètre par VALEUR — pas par référence
    a.parler();
}

Chien rex;
afficher(rex);   // affiche "..." — PAS "Wouf !"
```

> [!warning] Object slicing
> Passer un `Chien` par valeur dans un paramètre de type `Animal` **copie uniquement la partie `Animal`** de l'objet — la partie spécifique à `Chien` est « tranchée » (slicing) et perdue. Le polymorphisme ne fonctionne qu'à travers un pointeur (`Animal*`) ou une référence (`Animal&`), jamais par valeur. Toujours utiliser `const Animal&` ou `Animal*` en paramètre dès qu'une hiérarchie polymorphe est en jeu — voir [[Bases C++ 09 — Références]].

## Prérequis & suite

- [[Héritage & Polymorphisme — Index des fiches]] ← retour à l'index du module
- [[Héritage & Polymorphisme 02 — Redéfinition & masquage]] ← précédent
- [[Bases C++ 09 — Références]] ← prérequis (référence vs valeur, essentiel pour éviter le slicing)
- [[Héritage & Polymorphisme 04 — Classes abstraites & interfaces]] ← suite logique
