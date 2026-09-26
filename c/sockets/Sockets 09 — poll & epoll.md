#c #sockets #poll #epoll #c10k

## `poll()` — la même idée, sans la limite `FD_SETSIZE`

```c
#include <poll.h>

struct pollfd {
    int   fd;       // descripteur à surveiller
    short events;    // ce qu'on demande de surveiller (POLLIN, POLLOUT...)
    short revents;    // ce que le noyau rapporte après l'appel
};

int poll(struct pollfd *fds, nfds_t nfds, int timeout);
```

```c
struct pollfd fds[100];
fds[0].fd = fd_listen;
fds[0].events = POLLIN;   // "prévenir quand il y a des données à lire / une connexion à accepter"

int n = poll(fds, 1, -1);   // -1 = attendre indéfiniment

if (fds[0].revents & POLLIN) {
    int fd_client = accept(fd_listen, NULL, NULL);
}
```

> [!info] Un tableau plutôt qu'un bitmask de taille fixe
> `poll()` remplace le `fd_set` de taille fixe de [[Sockets 08 — Multiplexage avec select]] par un tableau `struct pollfd` dimensionné dynamiquement — plus de plafond `FD_SETSIZE`. Mais le principe reste identique : reconstruire la liste à surveiller (ici, pas besoin de la reconstruire entièrement puisque `revents` est distinct d'`events`, mais le noyau doit toujours **parcourir tout le tableau** à chaque appel pour déterminer quels fd sont prêts.

## Le problème qui persiste : le C10K

> [!warning] `select`/`poll` restent en O(n) par appel
> Avec 10 000 connexions simultanées, chaque appel à `select()`/`poll()` transmet la liste complète des 10 000 descripteurs au noyau et la parcourt intégralement — même si une seule connexion a réellement une donnée à traiter. Ce coût, connu sous le nom de **problème du C10K** (dix mille connexions concurrentes), rend `select`/`poll` inadaptés aux serveurs à très grande échelle (serveurs web, proxys). `epoll` (spécifique à Linux) résout ce problème structurellement.

## `epoll` — le noyau garde l'état entre les appels

```c
#include <sys/epoll.h>

int epoll_create1(int flags);
int epoll_ctl(int epfd, int op, int fd, struct epoll_event *event);
int epoll_wait(int epfd, struct epoll_event *events, int maxevents, int timeout);
```

```c
int epfd = epoll_create1(0);

struct epoll_event ev;
ev.events = EPOLLIN;
ev.data.fd = fd_listen;
epoll_ctl(epfd, EPOLL_CTL_ADD, fd_listen, &ev);   // ✅ enregistré UNE FOIS, pas à chaque itération

struct epoll_event evenements[64];
while (1) {
    int n = epoll_wait(epfd, evenements, 64, -1);   // ne renvoie QUE les fd prêts

    for (int i = 0; i < n; i++) {
        if (evenements[i].data.fd == fd_listen) {
            int fd_client = accept(fd_listen, NULL, NULL);
            struct epoll_event ev_client = { .events = EPOLLIN, .data.fd = fd_client };
            epoll_ctl(epfd, EPOLL_CTL_ADD, fd_client, &ev_client);   // enregistrer ce nouveau client
        } else {
            char buffer[1024];
            ssize_t r = recv(evenements[i].data.fd, buffer, sizeof(buffer), 0);
            if (r <= 0) {
                epoll_ctl(epfd, EPOLL_CTL_DEL, evenements[i].data.fd, NULL);
                close(evenements[i].data.fd);
            }
            // sinon traiter buffer
        }
    }
}
```

> [!info] La différence structurelle avec select/poll
> `epoll_ctl` enregistre une **liste d'intérêt** conservée par le noyau entre les appels — il n'est plus nécessaire de retransmettre tous les descripteurs à chaque itération. `epoll_wait` renvoie directement et uniquement les descripteurs effectivement prêts (`n` peut être très inférieur au nombre total de connexions ouvertes) : le coût devient proportionnel au nombre d'événements réels, pas au nombre total de descripteurs surveillés — c'est ce qui permet à `epoll` de gérer des dizaines de milliers de connexions sans dégradation.

## Niveau vs front (level-triggered vs edge-triggered)

> [!info] `EPOLLET` — un mode plus exigeant
> Par défaut (*level-triggered*), `epoll_wait` continue de signaler un fd tant que des données restent disponibles, même sur plusieurs appels successifs — comportement proche de `select`/`poll`. Le mode *edge-triggered* (`EPOLLET`) ne signale un fd qu'**une seule fois** au moment où de nouvelles données arrivent : l'application doit alors lire en boucle jusqu'à épuisement (`recv()` renvoie `EAGAIN`), ce qui exige des sockets non bloquantes — voir [[Sockets 10 — Sockets non bloquantes]]. Plus performant à grande échelle, mais plus délicat à utiliser correctement.

## Prérequis & suite

- [[Sockets — Index des fiches]] ← retour à l'index du module
- [[Sockets 08 — Multiplexage avec select]] ← précédent, prérequis direct
- [[Sockets 10 — Sockets non bloquantes]] ← suite logique, requise pour `epoll` en mode edge-triggered
