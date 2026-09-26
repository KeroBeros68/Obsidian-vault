#c #sockets #select #multiplexage

## Le problème : un serveur bloquant ne gère qu'un client à la fois

```c
int fd_listen = /* ... socket, bind, listen ... */;

while (1) {
    int fd_client = accept(fd_listen, NULL, NULL);   // bloque jusqu'à un client
    recv(fd_client, buffer, sizeof(buffer), 0);        // ⚠️ bloque tant que CE client n'envoie rien
    close(fd_client);
}
```

> [!warning] Un second client attend que le premier ait fini
> Tant que le serveur est bloqué dans `recv()` pour un client, aucun autre client ne peut être accepté ni servi — même si `accept()` a une connexion en attente. Deux solutions classiques : un processus/thread par client ([[Pthread 01 — Threads & pthread_create]]), ou surveiller plusieurs sockets à la fois depuis un seul thread — c'est le rôle de `select()`.

## `select()` — surveiller plusieurs descripteurs à la fois

```c
#include <sys/select.h>

int select(int nfds, fd_set *readfds, fd_set *writefds, fd_set *exceptfds,
           struct timeval *timeout);
```

`select()` bloque jusqu'à ce qu'au moins un des descripteurs surveillés soit « prêt » (des données à lire, de la place pour écrire, ou une erreur), ou jusqu'à expiration d'un délai optionnel — un seul appel remplace une boucle `accept`/`recv` par client.

## Les macros `fd_set`

```c
fd_set readfds;

FD_ZERO(&readfds);           // vide l'ensemble
FD_SET(fd, &readfds);         // ajoute fd à l'ensemble
FD_CLR(fd, &readfds);          // retire fd de l'ensemble
if (FD_ISSET(fd, &readfds)) { } // teste si fd fait partie du résultat après select()
```

> [!warning] `select()` modifie `readfds` en place
> Après l'appel, `readfds` ne contient plus l'ensemble original mais uniquement les descripteurs effectivement prêts — il faut reconstruire l'ensemble complet (`FD_ZERO` + `FD_SET` pour chaque fd surveillé) avant **chaque** appel à `select()`, jamais réutiliser l'ensemble d'un appel précédent tel quel.

## Exemple complet — serveur multi-clients avec select

```c
int fd_listen = /* ... socket, bind, listen ... */;
int clients[FD_SETSIZE] = {0};   // 0 = emplacement libre

while (1) {
    fd_set readfds;
    FD_ZERO(&readfds);
    FD_SET(fd_listen, &readfds);
    int max_fd = fd_listen;

    for (int i = 0; i < FD_SETSIZE; i++) {
        if (clients[i] > 0) {
            FD_SET(clients[i], &readfds);
            if (clients[i] > max_fd) max_fd = clients[i];
        }
    }

    select(max_fd + 1, &readfds, NULL, NULL, NULL);   // nfds = plus grand fd + 1

    if (FD_ISSET(fd_listen, &readfds)) {
        int fd_client = accept(fd_listen, NULL, NULL);
        for (int i = 0; i < FD_SETSIZE; i++) {
            if (clients[i] == 0) { clients[i] = fd_client; break; }   // enregistrer le nouveau client
        }
    }

    for (int i = 0; i < FD_SETSIZE; i++) {
        if (clients[i] > 0 && FD_ISSET(clients[i], &readfds)) {
            char buffer[1024];
            ssize_t n = recv(clients[i], buffer, sizeof(buffer), 0);
            if (n <= 0) { close(clients[i]); clients[i] = 0; }   // déconnexion — voir Sockets 04
            else { /* traiter buffer */ }
        }
    }
}
```

> [!warning] `nfds` doit être le plus grand descripteur surveillé, plus un
> Un piège classique et silencieux : oublier de recalculer `max_fd` à chaque itération, ou passer une valeur trop petite — `select()` ignore alors sans erreur les descripteurs au-delà de `nfds`, comme s'ils n'étaient jamais prêts.

## Les limites de `select()`

> [!warning] `FD_SETSIZE` plafonne le nombre de descripteurs surveillables
> `fd_set` a une taille fixe (souvent 1024 descripteurs) définie à la compilation de la libc — impossible de surveiller davantage sans recompiler avec une valeur différente. De plus, chaque appel exige de reconstruire l'ensemble puis de le parcourir entièrement en O(n) pour trouver les fd prêts, même si un seul l'est réellement — un coût qui devient significatif avec des milliers de connexions simultanées. C'est exactement le problème que résolvent `poll()` et surtout `epoll()`, détaillés dans [[Sockets 09 — poll & epoll]].

## Prérequis & suite

- [[Sockets — Index des fiches]] ← retour à l'index du module
- [[Sockets 07 — Options de socket & fermeture propre]] ← précédent
- [[Sockets 04 — Envoyer et recevoir (send & recv)]] ← prérequis (`recv() == 0` pour détecter une déconnexion)
- [[Pthread — Index des fiches]] ← alternative : un thread par client plutôt que le multiplexage
- [[Sockets 09 — poll & epoll]] ← suite logique
