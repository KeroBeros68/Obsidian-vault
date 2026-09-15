#cpp #poo #encapsulation #private #public

## Les trois niveaux d'accès

```cpp
class CompteBancaire {
public:                    // accessible depuis n'importe où
    void deposer(double montant);

private:                   // accessible uniquement depuis les méthodes de la classe
    double solde;

protected:                  // comme private, mais accessible aussi depuis une classe dérivée
    std::string titulaire;
};
```

| Niveau | Accessible depuis | Usage typique |
|---|---|---|
| `public` | Partout | Interface de la classe — ce que l'utilisateur du type est censé appeler |
| `private` | Uniquement les méthodes de la classe (et ses `friend`) | Détails d'implémentation à protéger |
| `protected` | `private` + les classes qui héritent | Réservé aux hiérarchies de classes — voir [[Héritage & Polymorphisme — Index des fiches]] |

> [!info] Par défaut
> Dans une `class`, tout membre déclaré avant la première étiquette d'accès est `private`. Dans une `struct`, il est `public` — voir [[Bases C++ 07 — Structures (struct)]].

## Pourquoi cacher les données

```cpp
class CompteBancaire {
public:
    double solde;   // ⚠️ public — rien n'empêche un solde négatif ou incohérent
};

CompteBancaire c;
c.solde = -500;      // ❌ compile sans problème, viole pourtant la logique métier
```

```cpp
class CompteBancaire {
public:
    void deposer(double montant) {
        if (montant > 0) solde += montant;         // ✅ le seul chemin pour modifier solde
    }
    bool retirer(double montant) {
        if (montant > 0 && montant <= solde) {
            solde -= montant;
            return true;
        }
        return false;                                // refus explicite plutôt qu'un état invalide
    }

private:
    double solde = 0;
};
```

> [!info] Invariant
> Un invariant est une propriété qu'un objet garantit toujours vraie entre deux appels de méthode (ici : `solde >= 0`). L'encapsulation sert précisément à garantir des invariants : tant que `solde` est `private` et que toute modification passe par des méthodes qui vérifient une condition, `solde < 0` devient impossible depuis l'extérieur de la classe.

## Accesseurs (*getters*) et mutateurs (*setters*)

```cpp
class Personne {
public:
    void setAge(int a) {
        if (a >= 0 && a <= 150) age = a;   // validation centralisée
    }
    int getAge() const {                    // const — voir POO C++ 01
        return age;
    }

private:
    int age = 0;
};

Personne p;
p.setAge(30);
std::cout << p.getAge();   // 30
p.setAge(-5);              // ignoré silencieusement — age reste 30
```

> [!warning] Un getter/setter pour chaque membre n'est pas automatiquement une bonne encapsulation
> ```cpp
> class Personne {
> public:
>     int getAge() const { return age; }
>     void setAge(int a) { age = a; }   // ⚠️ aucune validation — équivaut à un membre public
> private:
>     int age;
> };
> ```
> Un setter qui accepte n'importe quelle valeur sans vérification n'apporte rien par rapport à un membre `public` direct — l'intérêt de l'encapsulation est la validation et le contrôle, pas la syntaxe `get`/`set` en elle-même.

## `protected` — aperçu

```cpp
class Animal {
protected:
    std::string nom;   // accessible depuis Animal ET ses classes dérivées, pas depuis l'extérieur
};
```

Réservé à l'héritage : une classe dérivée peut accéder directement à un membre `protected` de sa classe de base, ce qu'elle ne pourrait pas faire s'il était `private`. Détaillé dans [[Héritage & Polymorphisme — Index des fiches]].

## L'accès ne change rien à la mémoire

> [!info] `public`/`private`/`protected` : une vérification à la compilation uniquement
> Ces mots-clés n'ont aucun effet sur la disposition en mémoire de l'objet (voir le padding en [[Bases 07 — Structures (struct)]], identique quel que soit le niveau d'accès) : ils sont uniquement vérifiés par le compilateur au moment de la compilation. Une fonction `friend` (voir [[POO C++ 07 — friend]]) contourne explicitement cette vérification sans rien changer à la représentation de l'objet.

## Prérequis & suite

- [[POO C++ — Index des fiches]] ← retour à l'index du module
- [[POO C++ 03 — Constructeur par copie & opérateur d'affectation]] ← précédent
- [[Bases C++ 07 — Structures (struct)]] ← prérequis (`struct` vs `class`, défaut d'accès)
- [[POO C++ 05 — Membres statiques]] ← suite logique
