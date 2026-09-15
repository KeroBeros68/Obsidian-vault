#cpp #héritage #override #final

## Le problème que résout `override`

```cpp
class Animal {
public:
    virtual void parler(int volume) const { std::cout << "...\n"; }
};

class Chien : public Animal {
public:
    void parler(int volum) const { std::cout << "Wouf !\n"; }   // ⚠️ faute de frappe : "volum"
};

Animal* a = new Chien();
a->parler(5);   // affiche "..." — PAS "Wouf !"
```

> [!warning] Une signature légèrement différente ne redéfinit rien — elle ajoute une méthode masquante
> La faute de frappe change la signature (`volum` n'est qu'un nom de paramètre, donc sans effet ; mais un mauvais type, un `const` manquant, ou un paramètre en trop produiraient le même problème). `Chien::parler` devient une méthode **distincte** qui masque celle de la base (voir [[Héritage & Polymorphisme 02 — Redéfinition & masquage]]) au lieu de la redéfinir — le compilateur ne signale **aucune erreur**, car rien ne l'empêche syntaxiquement.

## `override` — vérification par le compilateur

```cpp
class Chien : public Animal {
public:
    void parler(int volum) const override { std::cout << "Wouf !\n"; }
    // ❌ erreur de compilation : aucune méthode virtuelle correspondante dans Animal
};
```

`override` déclare explicitement l'intention de redéfinir une méthode virtuelle héritée — le compilateur vérifie qu'une méthode virtuelle de signature **identique** existe bien dans une classe de base, et refuse de compiler sinon.

```cpp
class Chien : public Animal {
public:
    void parler(int volume) const override { std::cout << "Wouf !\n"; }   // ✅ compile
};
```

> [!tip] Toujours écrire `override` sur une redéfinition
> Sans coût à l'exécution (c'est une vérification purement à la compilation), `override` transforme une classe de bugs silencieux (masquage accidentel) en erreurs de compilation immédiates. Réflexe recommandé sur toute méthode censée redéfinir une fonction virtuelle de la base.

## `final` sur une méthode — interdire une redéfinition ultérieure

```cpp
class Animal {
public:
    virtual void parler() const { std::cout << "...\n"; }
};

class Chien : public Animal {
public:
    void parler() const final { std::cout << "Wouf !\n"; }   // plus aucune classe dérivée de Chien ne peut redéfinir parler()
};

class ChienDeChasse : public Chien {
public:
    void parler() const override { std::cout << "Wouf fort !\n"; }   // ❌ erreur — parler() est final dans Chien
};
```

## `final` sur une classe — interdire l'héritage

```cpp
class Chien final : public Animal {   // aucune classe ne peut hériter de Chien
public:
    void parler() const override { std::cout << "Wouf !\n"; }
};

class ChienDeChasse : public Chien { };   // ❌ erreur de compilation — Chien est final
```

> [!info] Pourquoi figer une hiérarchie
> `final` sur une classe communique une décision de conception explicite : ce type est un point d'arrêt de la hiérarchie, pas prévu pour être spécialisé davantage — utile par exemple pour un type dont l'implémentation ferait une hypothèse invalide si un comportement supplémentaire venait s'y greffer par héritage.

## Cas particuliers

> [!info] `override` et `final` ne sont pas des mots-clés réservés
> Contrairement à `virtual` ou `class`, `override` et `final` sont des identifiants à signification spéciale uniquement dans le contexte d'une déclaration de méthode ou de classe — un programme peut légalement avoir une variable nommée `override` ailleurs dans le code. Cela n'a aucune incidence pratique sur leur usage courant.

## Prérequis & suite

- [[Héritage & Polymorphisme — Index des fiches]] ← retour à l'index du module
- [[Héritage & Polymorphisme 04 — Classes abstraites & interfaces]] ← précédent
- [[Héritage & Polymorphisme 02 — Redéfinition & masquage]] ← prérequis (le piège que `override` détecte)
- [[Héritage & Polymorphisme 06 — Destructeur virtuel]] ← suite logique
