#cpp #exceptions #noexcept

## `noexcept` — une promesse de ne jamais lever

```cpp
void f() noexcept {
    // ... code garanti ne jamais lever d'exception ...
}

double diviser(double a, double b) noexcept {
    return a / b;   // pas de vérification, pas de throw — division flottante par zéro donne inf, pas une exception
}
```

`noexcept` déclare au compilateur et aux appelants qu'une fonction ne lèvera jamais d'exception — une promesse, pas seulement une intention.

## Rompre la promesse : `std::terminate` immédiat

```cpp
void f() noexcept {
    throw std::runtime_error("oups");   // ⚠️ compile, mais...
}

try {
    f();
} catch (const std::exception& e) {
    std::cerr << "attrapé\n";   // ❌ jamais atteint
}
// std::terminate() appelé directement — le catch n'a même pas l'occasion de s'exécuter
```

> [!warning] Une exception qui s'échappe d'une fonction `noexcept` termine le programme, sans déroulement de pile garanti
> Contrairement à une exception non attrapée ordinaire (voir [[Exceptions C++ 01 — try, catch & throw]]), qui remonte la pile jusqu'à trouver un `catch` avant d'appeler `std::terminate()` en dernier recours, une exception levée depuis une fonction `noexcept` déclenche `std::terminate()` **immédiatement**, potentiellement sans même dérouler la pile jusque-là. Ne marquer `noexcept` qu'une fonction dont on est réellement certain qu'elle ne peut pas lever — une promesse rompue est pire qu'une absence de promesse.

## Pourquoi c'est important pour le déplacement (rappel)

[[Mémoire moderne C++ 07 — Constructeur & affectation par déplacement]] a montré que `std::vector` n'utilise le constructeur de déplacement d'un type que s'il est `noexcept` — sinon, il retombe sur la copie pour garantir sa propre sécurité en cas d'exception pendant une réallocation.

```cpp
class Buffer {
public:
    Buffer(Buffer&& autre) noexcept : data(autre.data) { autre.data = nullptr; }   // ✅ noexcept ici
};
```

> [!info] Boucle refermée
> C'est la raison concrète pour laquelle marquer `noexcept` sur un constructeur de déplacement n'est pas qu'une formalité : `std::vector<Buffer>` vérifie littéralement `noexcept(Buffer(std::declval<Buffer>()))` (via l'opérateur `noexcept`, ci-dessous) pour décider s'il peut déplacer ses éléments en toute sécurité lors d'une réallocation, ou s'il doit se rabattre sur la copie.

## Les destructeurs sont `noexcept` par défaut

```cpp
class Exemple {
public:
    ~Exemple() { }   // implicitement noexcept, même sans l'écrire — voir Exceptions C++ 03
};
```

Depuis C++11, tout destructeur est `noexcept` par défaut, sauf déclaration contraire explicite (`~Exemple() noexcept(false)`, rarissime en pratique) — cohérent avec l'avertissement de [[Exceptions C++ 03 — RAII & exceptions]] : lever depuis un destructeur pendant un déroulement de pile déjà en cours est fatal.

## L'opérateur `noexcept` — tester à la compilation

```cpp
void f() noexcept { }
void g() { throw std::runtime_error("x"); }

static_assert(noexcept(f()), "f devrait être noexcept");    // ✅ vrai à la compilation
static_assert(!noexcept(g()), "g ne l'est pas");              // ✅ vrai également
```

> [!info] Deux significations du même mot, deux usages
> `noexcept` en spécificateur (`void f() noexcept`) déclare une garantie. `noexcept(expression)` en opérateur vérifie à la compilation si une expression est garantie sans exception, sans l'exécuter — utilisé en interne par la bibliothèque standard (comme dans le cas de `vector` évoqué plus haut) pour adapter son comportement selon les garanties du type manipulé.

## Quand marquer `noexcept`

> [!tip] Candidats naturels
> Destructeurs (déjà automatique), constructeurs/opérateurs de déplacement qui ne font que transférer des pointeurs, fonctions `swap`, et plus généralement toute fonction dont le corps ne fait qu'des opérations elles-mêmes `noexcept` (arithmétique simple, accès à des membres, appels à d'autres fonctions `noexcept`). Éviter sur toute fonction qui alloue de la mémoire (`new`, `std::vector::push_back`...), effectue des E/S, ou appelle du code dont la garantie n'est pas certaine.

## Prérequis & suite

- [[Exceptions C++ — Index des fiches]] ← retour à l'index du module
- [[Exceptions C++ 03 — RAII & exceptions]] ← précédent
- [[Mémoire moderne C++ 07 — Constructeur & affectation par déplacement]] ← prérequis direct (le "pourquoi" concret de `noexcept`)
- [[Exceptions C++ 05 — Garanties de sécurité & bonnes pratiques]] ← suite logique, dernière fiche du module
