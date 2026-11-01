#cpp #concurrence #signaux #std-signal #async-signal-safe

## `std::signal` — l'interface C++ standard, minimaliste

```cpp
#include <csignal>

void handler(int sig) {
    // corps du handler
}

std::signal(SIGINT, handler);
std::signal(SIGTERM, SIG_DFL);   // restaurer l'action par défaut
std::signal(SIGPIPE, SIG_IGN);    // ignorer
```

> [!warning] Bien plus limité que `sigaction`
> `std::signal` (hérité du C, `<csignal>`) n'offre ni masque de signaux bloqués pendant l'exécution du handler (`sa_mask`), ni options (`sa_flags`, comme `SA_RESTART`), ni handler étendu recevant `siginfo_t`. Le C++ ne standardise aucun équivalent de `sigaction` — sur un système POSIX, `sigaction` (voir [[Posix 05 — Signaux & sigaction]]) reste directement utilisable depuis du code C++ (même en-tête `<signal.h>`, interface `extern "C"`) et constitue le choix recommandé dès que le comportement doit être fiable et portable entre plateformes POSIX.

## Le piège central : RAII ne s'exécute pas sur un signal

```cpp
void f() {
    std::lock_guard<std::mutex> verrou(mtx);   // voir Concurrence C++ 02
    std::vector<int> donnees = calculerEnormementDeChoses();
    // ... un SIGSEGV survient ici ...
}   // ~lock_guard() et ~vector() ne s'exécutent JAMAIS si le signal termine le programme
```

> [!warning] Un signal ne déroule pas la pile comme une exception
> [[Exceptions C++ 03 — RAII & exceptions]] a montré que `throw` déroule la pile et détruit proprement chaque objet local traversé. Un signal ne fonctionne pas ainsi : le gestionnaire s'exécute directement, sans dérouler quoi que ce soit — si le handler termine le processus (comportement par défaut de la plupart des signaux, ou un `_exit()`/`abort()` explicite), **aucun destructeur ne s'exécute**. Le mutex reste verrouillé, le fichier reste ouvert, la mémoire n'est jamais libérée — sans conséquence si le processus entier se termine, mais fatal si le handler tente de continuer l'exécution normale ensuite en supposant un état nettoyé.

> [!warning] `longjmp` depuis un handler contourne aussi les destructeurs
> Combiner `setjmp`/`longjmp` avec un signal pour « revenir » au code principal après un `SIGSEGV` est une technique C classique — en C++, `longjmp` traversant des objets à destructeur non trivial est un comportement indéterminé, car il saute par-dessus les destructeurs exactement comme un signal qui termine le processus. Ne jamais mélanger `longjmp` et RAII.

## Ne jamais lever d'exception depuis un handler

```cpp
void handler(int sig) {
    throw std::runtime_error("signal reçu");   // ❌ comportement indéterminé
}
```

> [!warning] Un handler de signal n'est pas un contexte C++ normal
> Pour un signal synchrone déclenché par le matériel (`SIGSEGV`, `SIGFPE`), lever une exception depuis le handler est un comportement indéterminé selon le standard — l'état de la pile au moment du signal n'est pas garanti compatible avec un déroulement C++ normal. Voir [[Exceptions C++ 01 — try, catch & throw]] : un handler de signal doit être traité comme un contexte à part, avec ses propres règles, pas comme une fonction C++ ordinaire.

## `std::atomic` vs `volatile sig_atomic_t`

```cpp
#include <csignal>
#include <atomic>

volatile std::sig_atomic_t arreter1 = 0;   // le minimum garanti par le standard C++
std::atomic<bool> arreter2{false};           // alternative C++11, si lock-free

void handler(int sig) {
    arreter1 = 1;             // ✅ toujours valide dans un handler
    arreter2.store(true);      // ✅ valide SI arreter2.is_lock_free() est vrai
}
```

> [!info] Pourquoi `std::atomic` doit être lock-free pour être utilisable
> Un `std::atomic<T>` non lock-free peut utiliser un verrou interne (mutex) pour garantir l'atomicité — or acquérir un verrou dans un handler de signal risque un interblocage si le signal interrompt justement le code qui détient déjà ce verrou (voir [[Concurrence C++ 04 — std::atomic]]). Vérifier `is_lock_free()` avant d'utiliser un `atomic` partagé avec un handler ; `sig_atomic_t` reste le seul type dont le standard C++ garantit explicitement la sécurité, indépendamment de la plateforme.

> [!tip] `std::atomic_signal_fence` — une barrière moins chère que `atomic_thread_fence`
> Une barrière mémoire classique (voir [[Concurrence C++ 04 — std::atomic]]) coûte une instruction CPU réelle, nécessaire pour synchroniser plusieurs **threads**. `std::atomic_signal_fence(order)` n'ordonne les accès mémoire que vis-à-vis d'un handler de signal sur le **même thread** — le processeur exécute déjà le handler en séquence sur ce thread, une simple barrière de compilation (empêchant le compilateur de réordonner des instructions) suffit, sans coût à l'exécution.

## Signaux et threads — même règle qu'en C

```cpp
// Aucun wrapper C++ n'existe — les fonctions POSIX s'utilisent directement
pthread_sigmask(SIG_BLOCK, &set, &old);
pthread_kill(thread.native_handle(), SIGUSR1);   // native_handle() — voir Concurrence C++ 01
```

Le pattern recommandé en [[Posix 05 — Signaux & sigaction]] (bloquer les signaux dans tous les threads workers via `pthread_sigmask`, dédier un thread à `sigwait()`) s'applique à l'identique en C++ — `std::thread` n'ajoute aucune primitive spécifique aux signaux, `native_handle()` donne accès à l'identifiant pthread sous-jacent quand une fonction POSIX comme `pthread_kill` en a besoin.

## Le pattern moderne : sortir le traitement hors du handler

> [!info] `signalfd` (Linux) — transformer un signal en événement de boucle
> Plutôt que d'écrire un handler contraint par toutes les règles ci-dessus, `signalfd()` transforme la réception d'un signal en un descripteur de fichier ordinaire, lisible via `read()` et surveillable par `epoll` — exactement comme un socket (voir [[Sockets 09 — poll & epoll]]). Le signal est d'abord bloqué normalement (`sigprocmask`), puis lu comme une donnée régulière hors de tout contexte de handler : le code qui traite l'événement peut utiliser `new`, les conteneurs de la STL, `std::cout`, voire lever une exception — aucune des restrictions ci-dessus ne s'applique plus, puisqu'on n'est techniquement plus « dans » un signal.

```c
sigset_t mask;
sigemptyset(&mask);
sigaddset(&mask, SIGINT);
sigprocmask(SIG_BLOCK, &mask, NULL);      // empêche la livraison classique du signal

int sfd = signalfd(-1, &mask, 0);          // fd lisible quand SIGINT arrive

epoll_ctl(epfd, EPOLL_CTL_ADD, sfd, &ev);   // ajouté au même epoll que les sockets

// dans la boucle d'événements, evenements[i].data.fd == sfd :
struct signalfd_siginfo info;
read(sfd, &info, sizeof(info));              // lecture normale — plus de restriction signal-safe ici
// traitement C++ complet possible : logs, conteneurs, nettoyage RAII normal...
```

> [!tip] Le choix le plus sûr pour un serveur événementiel moderne
> Un serveur déjà construit autour d'`epoll` ([[Sockets 09 — poll & epoll]]) gagne à traiter ses signaux de la même façon que ses connexions réseau — un seul point de contrôle, aucune fonction async-signal-safe à respecter, et un arrêt propre (fermeture de sockets, destruction d'objets RAII) réellement exécuté, contrairement à un handler classique qui termine le processus brutalement.

## Prérequis & suite

- [[Concurrence C++ — Index des fiches]] ← retour à l'index du module
- [[Concurrence C++ 06 — std::condition_variable]] ← précédent
- [[Posix 05 — Signaux & sigaction]] ← prérequis direct (domaine C, référence complète sur `sigaction`/masques)
- [[Concurrence C++ 04 — std::atomic]] ← prérequis (lock-free, memory fences)
- [[Sockets 09 — poll & epoll]] ← prérequis pour le pattern `signalfd`
