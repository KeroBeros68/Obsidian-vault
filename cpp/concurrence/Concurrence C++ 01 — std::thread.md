#cpp #concurrence #thread

## Créer un thread

```cpp
#include <thread>

void worker(int n) {
    std::cout << "thread reçoit : " << n << "\n";
}

std::thread t(worker, 42);   // ✅ démarre immédiatement — pas de void* à caster
t.join();                      // attend la fin du thread
```

Comparé à [[Pthread 01 — Threads & pthread_create]] : pas de signature imposée (`void* (*)(void*)`), pas de cast manuel de l'argument, et un nombre arbitraire d'arguments peut être transmis directement — `std::thread` utilise le perfect forwarding en interne (voir [[Templates C++ 06 — Perfect forwarding]]) pour les transmettre à la fonction cible.

```cpp
std::thread t2([](int a, int b) {          // ✅ une lambda fonctionne directement
    std::cout << a + b << "\n";
}, 10, 20);
t2.join();
```

## `join()` vs `detach()`

```cpp
std::thread t(worker, 1);
t.join();      // bloque l'appelant jusqu'à ce que t se termine

std::thread t2(worker, 2);
t2.detach();    // t2 continue en arrière-plan, indépendamment — plus jamais accessible depuis ce thread
```

> [!warning] Un `std::thread` joignable non traité fait planter le programme
> Si un objet `std::thread` encore *joignable* (ni `join()` ni `detach()` n'a été appelé) est détruit — sortie de portée, exception — son destructeur appelle `std::terminate()` immédiatement. Contrairement à [[Pthread 02 — pthread_join & pthread_detach]] où un thread pthread non rejoint continue simplement d'exister sans crasher le programme appelant, `std::thread` exige explicitement une décision (`join` ou `detach`) avant sa destruction.

```cpp
std::thread t(worker, 1);
if (t.joinable()) {   // ✅ vérifier avant d'appeler join()/detach() — évite un appel double
    t.join();
}
```

## Passer un argument par référence : `std::ref`

```cpp
void incrementer(int& n) { n++; }

int x = 0;
std::thread t(incrementer, x);      // ⚠️ x est COPIÉ — le thread modifie une copie, pas l'original
t.join();
std::cout << x;                       // 0 — inchangé, malgré la signature int& de incrementer

std::thread t2(incrementer, std::ref(x));   // ✅ std::ref force le passage par référence réelle
t2.join();
std::cout << x;                                // 1 ✅
```

> [!warning] `std::thread` copie ses arguments par défaut, même pour un paramètre référence
> Chaque argument passé à `std::thread` est copié (ou déplacé) dans son stockage interne avant d'être transmis à la fonction — sans `std::ref`, un paramètre `int&` reçoit une référence vers cette copie interne, pas vers la variable d'origine. `std::ref`/`std::cref` (voir `<functional>`) enveloppe explicitement une référence pour qu'elle traverse ce mécanisme sans être copiée.

## `std::thread` est déplaçable, pas copiable

```cpp
std::thread t1(worker, 1);
std::thread t2 = t1;              // ❌ erreur de compilation — pas de constructeur de copie
std::thread t3 = std::move(t1);    // ✅ transfère la propriété du thread — voir Mémoire moderne C++ 06
t3.join();
```

> [!info] Même sémantique que `std::unique_ptr`
> `std::thread` interdit la copie exactement comme [[Mémoire moderne C++ 03 — std::unique_ptr]] : un thread en cours d'exécution ne peut avoir qu'un seul objet `std::thread` le représentant. Permet de stocker des threads dans un `std::vector<std::thread>` via déplacement.

## Danger — capturer une référence vers une variable qui ne survit pas au thread

```cpp
void lancer() {
    int local = 42;
    std::thread t([&local]() {     // ⚠️ capture par référence — voir STL Algorithmes 01
        std::cout << local << "\n";
    });
    t.detach();                       // le thread peut s'exécuter APRÈS la destruction de local
}   // local détruit ici — le thread détaché lit potentiellement une variable qui n'existe plus
```

Même avertissement que [[Pthread 01 — Threads & pthread_create]] pour une variable locale passée en argument, appliqué à la capture de lambda.

## Prérequis & suite

- [[Concurrence C++ — Index des fiches]] ← retour à l'index du module
- [[Pthread 01 — Threads & pthread_create]] ← contraste direct (domaine C)
- [[Mémoire moderne C++ 03 — std::unique_ptr]] ← prérequis (sémantique move-only)
- [[Concurrence C++ 02 — std::mutex & std::lock_guard]] ← suite logique
