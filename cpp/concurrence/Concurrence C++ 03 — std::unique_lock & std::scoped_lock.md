#cpp #concurrence #unique_lock #scoped_lock #deadlock

## Les limites de `std::lock_guard`

[[Concurrence C++ 02 — std::mutex & std::lock_guard]] a montré `lock_guard` : verrouille à la construction, déverrouille à la destruction, sans rien d'autre — impossible de déverrouiller temporairement au milieu de la portée, de le construire sans verrouiller immédiatement, ou de le transférer à quelqu'un d'autre.

## `std::unique_lock` — plus flexible, même principe RAII

```cpp
#include <mutex>

std::mutex mtx;

void f() {
    std::unique_lock<std::mutex> verrou(mtx);   // verrouille à la construction, comme lock_guard

    verrou.unlock();                              // ✅ déverrouillage MANUEL possible en cours de route
    // ... section non protégée ...
    verrou.lock();                                 // ✅ reverrouillage manuel

}   // déverrouille automatiquement ici SI encore verrouillé — RAII toujours garanti
```

```cpp
std::unique_lock<std::mutex> verrou(mtx, std::defer_lock);   // ✅ construit SANS verrouiller
// ... préparation ...
verrou.lock();                                                  // verrouille seulement ici
```

> [!info] `unique_lock` vs `lock_guard`
> `unique_lock` conserve la garantie RAII de `lock_guard` (déverrouillage automatique au pire, via le destructeur) tout en autorisant un contrôle manuel intermédiaire — au prix d'une légère surcharge (un booléen interne suit l'état verrouillé/déverrouillé). `lock_guard` reste préférable quand ce contrôle fin n'est pas nécessaire : plus simple, marginalement plus rapide.

`unique_lock` est aussi **déplaçable** (comme [[Mémoire moderne C++ 03 — std::unique_ptr]]) — nécessaire pour transférer la responsabilité d'un verrou, et **obligatoire** pour l'utiliser avec `std::condition_variable` (voir [[Concurrence C++ 06 — std::condition_variable]]), qui a besoin de déverrouiller/reverrouiller en interne pendant l'attente.

## Verrouiller plusieurs mutex — le risque de deadlock

[[Concurrence C++ 02 — std::mutex & std::lock_guard]] a montré le deadlock classique : deux threads verrouillant deux mutex dans un ordre différent. Verrouiller manuellement dans le même ordre partout fonctionne, mais reste une discipline à maintenir, pas une garantie du langage.

## `std::scoped_lock` (C++17) — plusieurs mutex, sans risque de deadlock

```cpp
std::mutex mtxA, mtxB;

void transferer() {
    std::scoped_lock verrou(mtxA, mtxB);   // ✅ verrouille les DEUX, dans un ordre sûr, en une fois
    // section critique protégée par les deux mutex
}   // déverrouille les deux automatiquement
```

> [!tip] `scoped_lock` élimine le deadlock AB/BA par construction
> `std::scoped_lock` verrouille tous les mutex fournis via un algorithme interne qui évite l'ordre incohérent responsable du deadlock classique (essentiellement ce que fait la fonction libre `std::lock(mtxA, mtxB)`, historiquement utilisée avant C++17 pour le même besoin) — peu importe l'ordre dans lequel deux threads différents appellent `scoped_lock(mtxA, mtxB)` et `scoped_lock(mtxB, mtxA)`, aucun deadlock ne peut se produire. Préférable à verrouiller manuellement plusieurs `lock_guard`/`unique_lock` séparés dès que plus d'un mutex est concerné.

## Récapitulatif

| | Un seul mutex | Plusieurs mutex | Déverrouillage manuel | Déplaçable |
|---|---|---|---|---|
| `std::lock_guard` | ✅ | ❌ | ❌ | ❌ |
| `std::unique_lock` | ✅ | ❌ | ✅ | ✅ |
| `std::scoped_lock` | ✅ | ✅ | ❌ | ❌ |

## Prérequis & suite

- [[Concurrence C++ — Index des fiches]] ← retour à l'index du module
- [[Concurrence C++ 02 — std::mutex & std::lock_guard]] ← précédent
- [[Mémoire moderne C++ 03 — std::unique_ptr]] ← prérequis (sémantique déplaçable de `unique_lock`)
- [[Concurrence C++ 04 — std::atomic]] ← suite logique
