#cpp #concurrence #mutex #raii

## Le problème — race condition

Identique au C (voir [[Pthread 03 — Mutex]]) : `compteur++` n'est pas une opération atomique (lecture, incrémentation, écriture en trois étapes distinctes) — deux threads qui l'exécutent simultanément peuvent s'entrelacer et produire un résultat incohérent.

```cpp
int compteur = 0;

void incrementer() {
    for (int i = 0; i < 1'000'000; i++) {
        compteur++;   // ❌ race condition
    }
}
```

## `std::mutex` — verrouillage manuel

```cpp
#include <mutex>

std::mutex mtx;
int compteur = 0;

void incrementer() {
    for (int i = 0; i < 1'000'000; i++) {
        mtx.lock();
        compteur++;      // section critique
        mtx.unlock();
    }
}
```

Même principe que [[Pthread 03 — Mutex]] (`pthread_mutex_lock`/`unlock`), sans `PTHREAD_MUTEX_INITIALIZER` ni `pthread_mutex_init`/`destroy` — `std::mutex` se construit et se détruit normalement, comme n'importe quel objet.

> [!warning] Un `unlock()` manqué (exception, `return` anticipé) laisse le mutex verrouillé pour toujours
> Exactement le même risque que RAII résout ailleurs (voir [[Exceptions C++ 03 — RAII & exceptions]]) : si une exception est levée entre `lock()` et `unlock()`, ou si un `return` intervient avant, le mutex reste verrouillé indéfiniment — tout autre thread qui tente de le verrouiller bloque pour toujours (deadlock de fait).

## `std::lock_guard` — RAII appliqué au verrouillage

```cpp
void incrementer() {
    for (int i = 0; i < 1'000'000; i++) {
        std::lock_guard<std::mutex> verrou(mtx);   // verrouille à la construction
        compteur++;
    }   // ✅ déverrouille automatiquement ici — fin de portée, avec ou sans exception
}
```

> [!info] Le mutex comme ressource RAII
> `std::lock_guard` applique exactement le principe de [[Mémoire moderne C++ 01 — RAII]] : acquisition du verrou dans le constructeur, libération garantie dans le destructeur — via le déroulement de pile (voir [[Exceptions C++ 03 — RAII & exceptions]]), le mutex est déverrouillé même si une exception traverse la section critique. C'est la façon idiomatique d'utiliser un `std::mutex` en C++ — un appel manuel à `lock()`/`unlock()` reste possible mais quasiment jamais justifié.

## `try_lock`

```cpp
if (mtx.try_lock()) {           // ✅ équivalent de pthread_mutex_trylock
    compteur++;
    mtx.unlock();
} else {
    // mutex déjà pris ailleurs — ne pas bloquer
}
```

| Méthode | Comportement si déjà verrouillé |
|---|---|
| `lock()` | Bloque jusqu'à disponibilité |
| `try_lock()` | Retourne `false` immédiatement |

## Deadlock — même risque qu'en C

```cpp
// Thread 1                    // Thread 2
mtxA.lock();                    mtxB.lock();
mtxB.lock();  // ⚠️ bloque       mtxA.lock();  // ⚠️ bloque → deadlock
```

Identique à [[Pthread 03 — Mutex]] : acquérir les mutex dans un ordre incohérent entre threads crée un blocage mutuel définitif. La prévention manuelle (toujours le même ordre) fonctionne, mais [[Concurrence C++ 03 — std::unique_lock & std::scoped_lock]] montre une solution intégrée au langage (`std::lock`/`std::scoped_lock`) qui élimine ce risque par construction plutôt que par discipline.

## Prérequis & suite

- [[Concurrence C++ — Index des fiches]] ← retour à l'index du module
- [[Concurrence C++ 01 — std::thread]] ← précédent
- [[Pthread 03 — Mutex]] ← contraste direct (domaine C)
- [[Mémoire moderne C++ 01 — RAII]] ← prérequis direct (principe appliqué ici)
- [[Concurrence C++ 03 — std::unique_lock & std::scoped_lock]] ← suite logique
