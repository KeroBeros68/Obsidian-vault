#cpp #concurrence #pièges #erreurs #debugging

## 🪤 Piège 1 — `std::thread` détruit sans `join()`/`detach()`

```cpp
void f() {
    std::thread t(worker);
}   // ❌ t détruit encore joignable — std::terminate() immédiat
```

Toujours `join()` ou `detach()` avant la fin de portée — voir [[Concurrence C++ 01 — std::thread]].

---

## 🪤 Piège 2 — Passer une référence sans `std::ref`

```cpp
void incrementer(int& n) { n++; }
int x = 0;
std::thread t(incrementer, x);   // ⚠️ x copié — l'original n'est jamais modifié
```

`std::thread t(incrementer, std::ref(x));` — voir [[Concurrence C++ 01 — std::thread]].

---

## 🪤 Piège 3 — Capturer par référence dans un thread détaché

```cpp
void lancer() {
    int local = 42;
    std::thread([&local]() { std::cout << local; }).detach();
}   // ❌ local détruit avant (ou pendant) l'exécution du thread détaché
```

Capturer par valeur pour un thread détaché — voir [[Concurrence C++ 01 — std::thread]].

---

## 🪤 Piège 4 — Oublier `unlock()` (mutex manuel)

```cpp
mtx.lock();
if (erreur) return;   // ❌ mutex jamais déverrouillé
mtx.unlock();
```

`std::lock_guard`/`std::unique_lock` plutôt qu'un `lock()`/`unlock()` manuel — voir [[Concurrence C++ 02 — std::mutex & std::lock_guard]].

---

## 🪤 Piège 5 — Deadlock par ordre de verrouillage incohérent

```cpp
// Thread 1: mtxA.lock(); mtxB.lock();
// Thread 2: mtxB.lock(); mtxA.lock();   // ❌ deadlock possible
```

`std::scoped_lock(mtxA, mtxB)` élimine ce risque par construction — voir [[Concurrence C++ 03 — std::unique_lock & std::scoped_lock]].

---

## 🪤 Piège 6 — `std::lock_guard` là où `condition_variable` a besoin de `unique_lock`

```cpp
std::lock_guard<std::mutex> verrou(mtx);
cv.wait(verrou, predicat);   // ❌ erreur de compilation — wait() exige un unique_lock
```

Voir [[Concurrence C++ 06 — std::condition_variable]].

---

## 🪤 Piège 7 — `std::atomic` pour protéger un invariant entre plusieurs variables

```cpp
std::atomic<int> solde{100};
std::atomic<int> historique{0};
// solde et historique modifiés séparément — pas de garantie de cohérence entre les deux
```

Un `std::mutex` protégeant l'ensemble — voir [[Concurrence C++ 04 — std::atomic]].

---

## 🪤 Piège 8 — Appeler `.get()` deux fois sur un `std::future`

```cpp
int a = f.get();
int b = f.get();   // ❌ lève std::future_error
```

Voir [[Concurrence C++ 05 — std::future, std::promise & std::async]].

---

## 🪤 Piège 9 — `std::async` sans `std::launch::async` explicite

```cpp
auto f = std::async(tacheLongue);   // ⚠️ peut s'exécuter en différé, au moment de .get() — pas de parallélisme garanti
```

Toujours préciser `std::launch::async` si le parallélisme est l'objectif — voir [[Concurrence C++ 05 — std::future, std::promise & std::async]].

---

## 🪤 Piège 10 — `wait()` sans prédicat, sans boucle `while`

```cpp
cv.wait(verrou);   // ⚠️ un seul réveil supposé suffisant
if (pret) { /* ... */ }   // ❌ peut s'exécuter après un réveil intempestif, pret encore false
```

`cv.wait(verrou, [] { return pret; })` gère les réveils intempestifs automatiquement — voir [[Concurrence C++ 06 — std::condition_variable]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `std::thread` détruit joignable | `join()`/`detach()` systématique |
| Référence copiée au lieu d'être partagée | `std::ref` |
| Capture par référence + thread détaché | Capturer par valeur |
| `unlock()` manqué | `lock_guard`/`unique_lock` |
| Deadlock par ordre de verrouillage | `std::scoped_lock` |
| `lock_guard` avec `condition_variable` | `unique_lock` |
| `atomic` pour un invariant multi-variables | `std::mutex` sur l'ensemble |
| `.get()` appelé deux fois | Le stocker après le premier appel |
| `std::async` sans politique explicite | `std::launch::async` |
| `wait()` sans prédicat/boucle | `wait(verrou, predicat)` |
