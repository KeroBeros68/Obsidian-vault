#cpp #exceptions #try #catch #throw

## Syntaxe de base

```cpp
#include <stdexcept>

double diviser(double a, double b) {
    if (b == 0) {
        throw std::runtime_error("division par zéro");   // ✅ lance une exception
    }
    return a / b;
}

try {
    double resultat = diviser(10, 0);
    std::cout << resultat << "\n";        // jamais atteint si diviser() lève
} catch (const std::runtime_error& e) {
    std::cerr << "Erreur : " << e.what() << "\n";   // "Erreur : division par zéro"
}
```

`throw` interrompt immédiatement l'exécution normale et transfère le contrôle au premier `catch` correspondant, en remontant la pile d'appels si nécessaire — déjà entrevu avec `std::bad_alloc` en [[Mémoire moderne C++ 02 — new & delete]].

## Plusieurs blocs `catch`

```cpp
try {
    diviser(10, 0);
} catch (const std::invalid_argument& e) {
    std::cerr << "argument invalide : " << e.what() << "\n";
} catch (const std::runtime_error& e) {
    std::cerr << "erreur d'exécution : " << e.what() << "\n";
} catch (const std::exception& e) {
    std::cerr << "autre erreur standard : " << e.what() << "\n";
} catch (...) {
    std::cerr << "erreur totalement inconnue\n";
}
```

> [!warning] L'ordre des `catch` compte — du plus spécifique au plus général
> Exactement comme la résolution par type dynamique en [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]] : le premier `catch` dont le type correspond (ou dont le type est une classe de base du type lancé) est choisi. Placer `catch (const std::exception&)` **avant** `catch (const std::runtime_error&)` capturerait tout via la base, empêchant jamais d'atteindre le bloc plus spécifique — un bloc de code mort, sans erreur de compilation pour le signaler.

## `catch(...)` — capture tout, sans information

```cpp
try {
    fonctionRisquee();
} catch (...) {   // capture littéralement n'importe quoi lancé, quel que soit son type
    std::cerr << "une erreur est survenue\n";   // aucun détail disponible sur l'erreur
}
```

Utile en dernier recours (empêcher qu'une exception imprévue ne fasse planter tout le programme), mais ne donne accès à aucune information sur ce qui a été lancé — `e.what()` n'est pas disponible ici.

## Exception non attrapée : `std::terminate`

```cpp
void f() {
    throw std::runtime_error("oups");
}

int main() {
    f();   // ❌ pas de try/catch — le programme appelle std::terminate() et s'arrête brutalement
}
```

> [!warning] Une exception qui remonte jusqu'en haut de la pile sans être attrapée termine le programme
> Si aucun `catch` correspondant n'est trouvé en remontant tout le long de la pile d'appels jusqu'à `main`, le runtime C++ appelle `std::terminate()`, qui met fin au programme immédiatement (généralement via `abort()`) — sans déroulement de pile garanti au-delà de ce point. Le mécanisme complet de propagation est détaillé dans [[Exceptions C++ 03 — RAII & exceptions]].

## Relancer une exception (`rethrow`)

```cpp
try {
    fonctionRisquee();
} catch (const std::exception& e) {
    std::cerr << "log : " << e.what() << "\n";
    throw;   // ✅ relance EXACTEMENT l'exception d'origine, vers l'appelant
}
```

> [!info] `throw;` sans argument, à l'intérieur d'un `catch`
> Préserve le type et le contenu exacts de l'exception d'origine — utile pour journaliser ou réagir localement à une erreur tout en laissant l'appelant décider du traitement final. `throw e;` (en réutilisant la variable capturée) relancerait une **copie** de `e`, potentiellement d'un type moins précis (voir [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]] pour l'object slicing, exactement le même risque ici).

## Prérequis & suite

- [[Exceptions C++ — Index des fiches]] ← retour à l'index du module
- [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]] ← prérequis (résolution par type, object slicing)
- [[Exceptions C++ 02 — Hiérarchie std::exception]] ← suite logique
