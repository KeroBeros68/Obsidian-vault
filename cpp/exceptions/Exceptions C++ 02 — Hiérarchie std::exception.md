#cpp #exceptions #std-exception #hiérarchie

## `std::exception` — la classe de base

```cpp
#include <exception>

class std::exception {
public:
    virtual const char* what() const noexcept;   // message descriptif de l'erreur
    virtual ~exception();                          // destructeur virtuel — voir Héritage & Polymorphisme 06
};
```

Toutes les exceptions de la bibliothèque standard dérivent de `std::exception` — une hiérarchie polymorphe classique (voir [[Héritage & Polymorphisme 04 — Classes abstraites & interfaces]]), avec destructeur virtuel puisque conçue pour être manipulée via `const std::exception&` sans connaître le type précis de l'exception réellement lancée.

## La hiérarchie standard

```
std::exception
├── std::logic_error          — erreurs détectables AVANT l'exécution (bug de logique)
│   ├── std::invalid_argument
│   ├── std::out_of_range       — déjà croisé via vector::at() (STL Conteneurs 01)
│   ├── std::length_error
│   └── std::domain_error
├── std::runtime_error         — erreurs détectables SEULEMENT à l'exécution
│   ├── std::range_error
│   ├── std::overflow_error
│   └── std::underflow_error
├── std::bad_alloc              — échec de new (Mémoire moderne C++ 02)
├── std::bad_cast                — dynamic_cast<T&> invalide (Héritage & Polymorphisme 08)
└── std::bad_function_call        — std::function vide appelée (STL Algorithmes 03)
```

> [!info] `logic_error` vs `runtime_error` — la distinction qui compte
> Un `logic_error` signale une violation qu'un test ou une relecture attentive du code aurait pu détecter avant même d'exécuter le programme (un argument hors plage passé volontairement, par exemple). Un `runtime_error` signale une condition qui ne pouvait être connue qu'à l'exécution (fichier absent, réseau indisponible, mémoire épuisée) — la même distinction que « bug à corriger dans le code » vs « situation externe à gérer ».

## Utiliser `what()`

```cpp
try {
    std::vector<int> v = {1, 2, 3};
    v.at(10);
} catch (const std::out_of_range& e) {
    std::cerr << e.what() << "\n";   // message fourni par la bibliothèque standard
}
```

## Définir une exception personnalisée

```cpp
class FichierIntrouvable : public std::runtime_error {
public:
    explicit FichierIntrouvable(const std::string& chemin)
        : std::runtime_error("fichier introuvable : " + chemin) {}   // voir POO C++ 02 — liste d'initialisation vers la base
};

void ouvrir(const std::string& chemin) {
    throw FichierIntrouvable(chemin);
}

try {
    ouvrir("/tmp/absent.txt");
} catch (const std::exception& e) {   // attrapée via la base — polymorphisme classique
    std::cerr << e.what() << "\n";     // "fichier introuvable : /tmp/absent.txt"
}
```

> [!tip] Hériter de `std::runtime_error`/`std::logic_error` plutôt que de `std::exception` directement
> Hériter d'une classe existante de la hiérarchie standard donne gratuitement un constructeur qui stocke le message et une implémentation de `what()` déjà correcte — écrire `explicit` (voir [[POO C++ 02 — Constructeurs & Destructeurs]]) sur le constructeur évite en plus toute conversion implicite accidentelle depuis une `std::string`.

## Pourquoi `what()` est `noexcept`

> [!warning] `what()` ne doit jamais lever d'exception
> `what()` est appelée pendant la gestion d'une exception déjà en cours (souvent au milieu d'un déroulement de pile, voir [[Exceptions C++ 03 — RAII & exceptions]]) — si `what()` levait elle-même une exception à ce moment précis, le programme appellerait immédiatement `std::terminate()` (deux exceptions actives simultanément sont fatales). La signature `virtual const char* what() const noexcept` (voir [[Exceptions C++ 04 — noexcept]]) documente et garantit cette contrainte — toute exception personnalisée qui redéfinit `what()` doit conserver `noexcept`.

## Prérequis & suite

- [[Exceptions C++ — Index des fiches]] ← retour à l'index du module
- [[Exceptions C++ 01 — try, catch & throw]] ← précédent
- [[Héritage & Polymorphisme 04 — Classes abstraites & interfaces]] ← prérequis (hiérarchie polymorphe)
- [[Exceptions C++ 03 — RAII & exceptions]] ← suite logique
