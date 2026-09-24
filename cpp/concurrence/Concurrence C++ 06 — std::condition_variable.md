#cpp #concurrence #condition_variable #producteur-consommateur

## Le problème — attendre sans consommer du CPU

Identique au C (voir [[Pthread 04 — Variables de condition]]) : une boucle d'attente active (`while (!pret);`) gaspille du CPU. Une condition variable permet à un thread de dormir jusqu'à ce qu'il soit explicitement réveillé.

## `std::condition_variable` avec `std::unique_lock`

```cpp
#include <condition_variable>
#include <mutex>

std::mutex mtx;
std::condition_variable cv;
bool pret = false;

void consommateur() {
    std::unique_lock<std::mutex> verrou(mtx);   // ⚠️ unique_lock obligatoire, pas lock_guard
    cv.wait(verrou, [] { return pret; });          // attend que pret devienne true
    std::cout << "réveillé, pret = true\n";
}

void producteur() {
    {
        std::lock_guard<std::mutex> verrou(mtx);
        pret = true;
    }
    cv.notify_one();   // réveille un thread en attente
}
```

> [!info] Pourquoi `unique_lock` et pas `lock_guard`
> `cv.wait()` doit pouvoir déverrouiller le mutex en interne pendant que le thread dort, puis le reverrouiller automatiquement à son réveil (voir [[Concurrence C++ 03 — std::unique_lock & std::scoped_lock]]) — `lock_guard` ne permet aucun déverrouillage manuel, seul `unique_lock` expose l'interface dont `wait()` a besoin.

## `wait()` avec prédicat — le confort par rapport au C

```cpp
cv.wait(verrou, [] { return pret; });

// strictement équivalent à la forme manuelle, identique à Pthread 04 :
while (!pret) {
    cv.wait(verrou);
}
```

> [!tip] Le prédicat gère lui-même les réveils intempestifs (spurious wakeups)
> [[Pthread 04 — Variables de condition]] insiste sur l'obligation d'utiliser `while`, jamais `if`, car `pthread_cond_wait` peut se réveiller sans qu'aucun `signal` n'ait été émis. La surcharge de `cv.wait()` acceptant un prédicat (lambda, voir [[STL Algorithmes 01 — Lambdas]]) réintroduit cette boucle automatiquement en interne — écrire `cv.wait(verrou, predicat)` est toujours correct et élimine le risque d'oublier le `while` par erreur.

## `notify_one()` vs `notify_all()`

```cpp
cv.notify_one();   // réveille UN thread en attente — équivalent à pthread_cond_signal
cv.notify_all();    // réveille TOUS les threads en attente — équivalent à pthread_cond_broadcast
```

| | `notify_one()` | `notify_all()` |
|---|---|---|
| Threads réveillés | 1 | Tous |
| Usage typique | Une ressource devient disponible | Changement d'état global, arrêt demandé |

## Exemple complet — producteur/consommateur

```cpp
int donnee = 0;
bool pret = false;
std::mutex mtx;
std::condition_variable cv;

void producteur() {
    {
        std::lock_guard<std::mutex> verrou(mtx);
        donnee = 42;
        pret = true;
    }   // verrou relâché avant notify — évite de réveiller un thread qui rebloquerait aussitôt
    cv.notify_one();
}

void consommateur() {
    std::unique_lock<std::mutex> verrou(mtx);
    cv.wait(verrou, [] { return pret; });
    std::cout << "reçu : " << donnee << "\n";   // ✅ donnee protégée par le mutex
}
```

Même structure que l'exemple de [[Pthread 04 — Variables de condition]], avec le prédicat qui remplace la boucle `while` explicite.

## Attente avec délai

```cpp
if (cv.wait_for(verrou, std::chrono::seconds(2), [] { return pret; })) {
    std::cout << "réveillé à temps\n";
} else {
    std::cout << "délai expiré, pret toujours false\n";
}
```

## Prérequis & suite

- [[Concurrence C++ — Index des fiches]] ← retour à l'index du module
- [[Concurrence C++ 05 — std::future, std::promise & std::async]] ← précédent
- [[Pthread 04 — Variables de condition]] ← contraste direct (domaine C)
- [[Concurrence C++ 03 — std::unique_lock & std::scoped_lock]] ← prérequis (pourquoi `unique_lock` est requis ici)
