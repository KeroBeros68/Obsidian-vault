#cpp #concurrence #future #promise #async

## Le problème : récupérer un résultat depuis un thread

`std::thread` (voir [[Concurrence C++ 01 — std::thread]]) n'a aucun mécanisme de retour de valeur — la fonction exécutée dans un thread ne peut pas simplement `return` un résultat à l'appelant. En pthread comme en `std::thread` brut, il faudrait une variable partagée protégée par un mutex, et potentiellement une condition variable pour signaler la disponibilité — beaucoup de mécanique pour une simple valeur de retour.

## `std::async` — la solution la plus directe

```cpp
#include <future>

int calculerCarre(int n) {
    return n * n;
}

std::future<int> resultat = std::async(std::launch::async, calculerCarre, 7);

// ... autre travail pendant que le calcul s'exécute en parallèle ...

int valeur = resultat.get();   // bloque jusqu'à ce que le résultat soit disponible — 49
```

`std::async` lance `calculerCarre` (potentiellement dans un thread séparé) et renvoie immédiatement un `std::future<int>` — une « promesse » de résultat à venir. `.get()` bloque jusqu'à ce que le résultat soit prêt, puis le renvoie.

## La politique de lancement (`std::launch`)

```cpp
std::async(std::launch::async, f);       // ✅ garantit l'exécution dans un thread séparé, immédiatement
std::async(std::launch::deferred, f);      // ⚠️ n'exécute f QUE lors de l'appel à .get() — synchrone à ce moment-là
std::async(f);                              // ⚠️ laissé au choix de l'implémentation — l'un ou l'autre
```

> [!warning] Sans `std::launch::async` explicite, aucune garantie de parallélisme réel
> La forme sans politique explicite laisse l'implémentation choisir entre exécution immédiate en parallèle ou exécution différée (au moment du `.get()`, dans le thread appelant, donc pas parallèle du tout) — un comportement silencieusement variable selon le compilateur/la charge système. Toujours préciser `std::launch::async` si un vrai parallélisme est l'objectif.

## `.get()` ne peut être appelé qu'une seule fois

```cpp
std::future<int> f = std::async(std::launch::async, calculerCarre, 7);
int a = f.get();   // ✅
int b = f.get();   // ❌ lève std::future_error — état déjà consommé
```

## Vérifier sans bloquer indéfiniment

```cpp
std::future<int> f = std::async(std::launch::async, tacheLongue);

if (f.wait_for(std::chrono::seconds(1)) == std::future_status::ready) {
    std::cout << f.get() << "\n";
} else {
    std::cout << "pas encore prêt\n";
}
```

## Les exceptions traversent le `future`

```cpp
int diviser(int a, int b) {
    if (b == 0) throw std::runtime_error("division par zéro");   // voir Exceptions C++ 01
    return a / b;
}

std::future<int> f = std::async(std::launch::async, diviser, 10, 0);

try {
    int resultat = f.get();   // ✅ relève ICI l'exception levée DANS le thread — pas de perte silencieuse
} catch (const std::runtime_error& e) {
    std::cerr << e.what() << "\n";
}
```

> [!info] Un avantage net sur un thread brut
> Une exception levée dans un `std::thread` classique et non attrapée localement termine tout le programme (`std::terminate`, voir [[Exceptions C++ 01 — try, catch & throw]]) — impossible de la récupérer depuis le thread appelant. `std::future` capture automatiquement l'exception et la relance au moment de `.get()`, dans le thread qui attend le résultat — un mécanisme entièrement absent de l'API pthread du domaine C.

## `std::promise` — le contrôle manuel

```cpp
void calculer(std::promise<int> p) {
    p.set_value(42);   // dépose le résultat — set_exception(...) pour signaler une erreur à la place
}

std::promise<int> p;
std::future<int> f = p.get_future();   // le "côté lecture", lié à ce promise précis

std::thread t(calculer, std::move(p));   // promise déplacée dans le thread — non copiable
std::cout << f.get();                       // 42, une fois calculer() terminé

t.join();
```

> [!info] `promise`/`future` sont les deux extrémités d'un même canal
> `std::async` combine implicitement une paire `promise`/`future` en coulisse. Les manipuler séparément est utile quand la tâche n'est pas une simple fonction à lancer (par exemple, un callback déclenché par un événement externe) et qu'un contrôle plus fin sur le moment où le résultat est déposé (`set_value`) est nécessaire.

## Prérequis & suite

- [[Concurrence C++ — Index des fiches]] ← retour à l'index du module
- [[Concurrence C++ 04 — std::atomic]] ← précédent
- [[Concurrence C++ 01 — std::thread]] ← prérequis (limite que future/promise comblent)
- [[Exceptions C++ 01 — try, catch & throw]] ← prérequis (propagation d'exception via `.get()`)
- [[Concurrence C++ 06 — std::condition_variable]] ← suite logique, dernière fiche du module
