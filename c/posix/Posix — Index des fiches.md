#c #posix #index

## Fiches disponibles

### Fondamentaux

- [[Posix 01 — Processus & fork]]
- [[Posix 02 — exec & remplacement de processus]]
- [[Posix 03 — wait & zombies]]
- [[Posix 04 — Descripteurs de fichiers]]

### Intermédiaire

- [[Posix 05 — Signaux & sigaction]]
- [[Posix 06 — Pipes & FIFOs]]
- [[Posix 07 — Mémoire partagée & mmap]]

### Avancé

- [[Posix 08 — Sémaphores POSIX]]
- [[Posix 09 — Timers & horloge]]

### Référence

- [[Posix — Glossaire]]
- [[Posix — Pièges classiques]]

## Prérequis & suite

- [[Pointeurs — Index des fiches]] ← prérequis : adresses, déréférencement, arithmétique
- [[Mémoire — Index des fiches]] ← prérequis : malloc/free, pile vs heap
- [[Pthread — Index des fiches]] ← suite directe : threads dans un processus POSIX
- [[Sockets — Index des fiches]] ← suite directe : un socket est un descripteur de fichier, voir [[Posix 04 — Descripteurs de fichiers]]
- [[Concurrence C++ 07 — Signaux & std::signal]] ← équivalent C++ : `std::signal`, RAII et signaux, pattern `signalfd`
- [[stdatomic — Index des fiches]] ← suite : opérations atomiques C11 — non couvert, voir [[Manques]]
- [[Kernel Linux — Synchronisation]] ← suite avancée : `futex`, `clone(2)`, appels système bas niveau — non couvert, voir [[Manques]]
- [[C — Home]] ← retour module C
