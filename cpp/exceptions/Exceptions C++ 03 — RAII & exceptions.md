#cpp #exceptions #raii #stack-unwinding

## Déroulement de pile — l'exemple complet

[[Mémoire moderne C++ 01 — RAII]] a introduit le principe ; voici le mécanisme complet à travers plusieurs niveaux d'appel.

```cpp
class Ressource {
public:
    Ressource(std::string nom) : nom(nom) { std::cout << "acquiert " << nom << "\n"; }
    ~Ressource() { std::cout << "libère " << nom << "\n"; }
private:
    std::string nom;
};

void niveau3() { throw std::runtime_error("échec"); }

void niveau2() {
    Ressource r2("B");
    niveau3();          // lève — le reste de niveau2() n'est jamais exécuté
}

void niveau1() {
    Ressource r1("A");
    niveau2();
}

try {
    niveau1();
} catch (const std::exception& e) {
    std::cerr << "attrapé : " << e.what() << "\n";
}

// Sortie :
// acquiert A
// acquiert B
// libère B     ← ~Ressource() de r2, à la sortie (par exception) de niveau2()
// libère A     ← ~Ressource() de r1, à la sortie (par exception) de niveau1()
// attrapé : échec
```

> [!info] Chaque portée traversée détruit ses objets locaux, dans l'ordre inverse de construction
> L'exception levée dans `niveau3()` remonte à travers `niveau2()` puis `niveau1()` jusqu'au `catch` — à chaque niveau traversé, les objets locaux déjà construits (`r2` puis `r1`) sont détruits automatiquement, exactement comme une sortie de bloc normale (voir [[Héritage & Polymorphisme 01 — Héritage simple]] pour l'ordre de destruction). Aucun code de nettoyage explicite n'a été écrit dans `niveau2()`/`niveau1()` — RAII s'en charge entièrement.

## Exception pendant la construction — objet jamais complètement né

```cpp
class Complexe {
public:
    Complexe() : a("A"), b("B") {
        throw std::runtime_error("échec en plein constructeur");
    }
private:
    Ressource a;   // déjà construite au moment du throw
    Ressource b;    // déjà construite au moment du throw
};

try {
    Complexe c;
} catch (const std::exception& e) {
    std::cerr << e.what() << "\n";
}
// acquiert A / acquiert B / libère B / libère A / échec en plein constructeur
```

> [!warning] Le destructeur de l'objet lui-même n'est jamais appelé
> Si le constructeur de `Complexe` lève une exception, `~Complexe()` n'est **jamais** invoqué — l'objet n'a jamais fini d'exister. En revanche, tous les membres **déjà construits** au moment du `throw` (`a`, puis `b`) sont automatiquement détruits, dans l'ordre inverse de leur construction. C'est ce mécanisme qui garantit qu'un échec de construction ne laisse jamais de membre partiellement initialisé sans nettoyage.

## Le piège du `new`/`delete` manuel face à une exception

```cpp
void f() {
    Ressource* a = new Ressource("A");
    Ressource* b = new Ressource("B");   // ⚠️ si CECI lève, "a" fuit — jamais libéré

    // ... utilisation ...

    delete a;
    delete b;
}
```

> [!warning] Une exception entre deux `new` non enveloppés provoque une fuite garantie
> Si le second `new` (ou tout code entre les deux) lève une exception, l'exécution saute directement aux `catch` englobants — les lignes `delete a; delete b;` ne sont **jamais atteintes**, et `a` reste alloué indéfiniment. C'est exactement le scénario que RAII élimine.

```cpp
void f() {
    auto a = std::make_unique<Ressource>("A");   // ✅ RAII — voir Mémoire moderne C++ 03
    auto b = std::make_unique<Ressource>("B");    // si ceci lève, a est automatiquement libéré

    // ... utilisation ...
}   // libération automatique, avec ou sans exception
```

> [!tip] `unique_ptr`/`shared_ptr` rendent le code exception-safe sans effort
> Remplacer `new`/`delete` manuel par un smart pointer (voir [[Mémoire moderne C++ 03 — std::unique_ptr]]) élimine ce risque par construction : que la fonction se termine normalement ou par une exception, le destructeur du smart pointer s'exécute dans tous les cas via le déroulement de pile.

## Un destructeur ne doit (presque) jamais lever d'exception

```cpp
class Mauvais {
public:
    ~Mauvais() { throw std::runtime_error("erreur dans le destructeur"); }   // ❌ dangereux
};
```

> [!warning] Deux exceptions actives en même temps = `std::terminate` immédiat
> Si un destructeur lève une exception **pendant** que la pile se déroule déjà à cause d'une première exception, deux exceptions sont actives simultanément — le C++ ne sait pas laquelle propager, et appelle `std::terminate()` sans même laisser de chance à un `catch` de s'exécuter. C'est pour cette raison que les destructeurs sont `noexcept` par défaut en C++11 (voir [[Exceptions C++ 04 — noexcept]]) : lever depuis un destructeur, s'il n'est pas explicitement marqué autrement, termine le programme au lieu de propager l'exception.

## Prérequis & suite

- [[Exceptions C++ — Index des fiches]] ← retour à l'index du module
- [[Exceptions C++ 02 — Hiérarchie std::exception]] ← précédent
- [[Mémoire moderne C++ 01 — RAII]] ← prérequis direct (principe déjà posé)
- [[Exceptions C++ 04 — noexcept]] ← suite logique
