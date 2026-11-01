#cpp #concurrence #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **compare-and-swap (CAS)** | Opération atomique de base (`compare_exchange`) : remplace une valeur seulement si elle correspond encore à une valeur attendue. |
| **deadlock** | Blocage mutuel définitif, typiquement causé par deux threads verrouillant les mêmes mutex dans un ordre incohérent. |
| **`detach()`** | Détache le thread, qui continue indépendamment ; devient inaccessible depuis l'objet `std::thread`. |
| **`join()`** | Bloque l'appelant jusqu'à la fin du thread. |
| **`notify_one()`/`notify_all()`** | Réveille un seul thread en attente, ou tous, sur une `condition_variable`. |
| **race condition** | Résultat imprévisible dû à l'accès concurrent non synchronisé à une donnée partagée. |
| **`sig_atomic_t`** | Seul type dont le standard C++ garantit explicitement la sécurité d'accès dans un handler de signal. |
| **`signalfd`** | Mécanisme Linux transformant la réception d'un signal en descripteur de fichier lisible, surveillable par `epoll` — sort le traitement du signal des contraintes async-signal-safe. |
| **spurious wakeup (réveil intempestif)** | Réveil d'un thread en attente sans qu'aucun `notify` n'ait été émis ; nécessite de revérifier la condition (géré automatiquement par la forme `wait()` avec prédicat). |
| **`std::async`** | Lance une fonction de façon potentiellement asynchrone et renvoie un `std::future` pour son résultat. |
| **`std::atomic<T>`** | Type dont les opérations (lecture, écriture, incrémentation...) sont garanties indivisibles, sans mutex. Voir [[Concurrence C++ 04 — std::atomic]]. |
| **`std::atomic_signal_fence`** | Barrière mémoire ordonnant les accès vis-à-vis d'un handler de signal sur le même thread — sans coût d'instruction CPU, contrairement à `atomic_thread_fence`. |
| **`std::condition_variable`** | Permet à un thread d'attendre, sans consommer de CPU, qu'une condition devienne vraie et soit signalée par un autre thread. Voir [[Concurrence C++ 06 — std::condition_variable]]. |
| **`std::future`** | Représente un résultat à venir, produit par `std::async` ou un `std::promise`. Voir [[Concurrence C++ 05 — std::future, std::promise & std::async]]. |
| **`std::launch::async`/`deferred`** | Politique de lancement de `std::async` : exécution immédiate en parallèle, ou différée jusqu'à `.get()`. |
| **`std::lock_guard`** | Verrouillage RAII simple : verrouille à la construction, déverrouille à la destruction, sans contrôle manuel intermédiaire. |
| **`std::mutex`** | Verrou garantissant l'accès exclusif à une section critique. Voir [[Concurrence C++ 02 — std::mutex & std::lock_guard]]. |
| **`std::promise`** | Le « côté écriture » d'un canal résultat/exception, dont `std::future` est le « côté lecture ». |
| **`std::ref`/`std::cref`** | Enveloppe une référence pour qu'elle traverse la copie implicite des arguments de `std::thread` sans être copiée. |
| **`std::scoped_lock`** | Verrouille plusieurs mutex simultanément sans risque de deadlock (C++17). |
| **`std::signal`** | Interface C++ standard (`<csignal>`) pour installer un handler de signal — bien plus limitée que `sigaction` (pas de masque, pas de flags). Voir [[Concurrence C++ 07 — Signaux & std::signal]]. |
| **`std::thread`** | Objet représentant un thread d'exécution ; move-only, doit être `join()` ou `detach()` avant destruction. Voir [[Concurrence C++ 01 — std::thread]]. |
| **`std::unique_lock`** | Verrouillage RAII flexible : déverrouillage/reverrouillage manuel possible, déplaçable, requis par `condition_variable`. Voir [[Concurrence C++ 03 — std::unique_lock & std::scoped_lock]]. |
