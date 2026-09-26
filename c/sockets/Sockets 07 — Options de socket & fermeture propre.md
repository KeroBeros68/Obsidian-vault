#c #sockets #setsockopt #shutdown #time-wait

## `setsockopt()` — configurer le comportement d'un socket

```c
#include <sys/socket.h>

int setsockopt(int sockfd, int level, int optname, const void *optval, socklen_t optlen);
```

## `SO_REUSEADDR` — réutiliser immédiatement un port

```c
int fd = socket(AF_INET, SOCK_STREAM, 0);

int val = 1;
setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &val, sizeof(val));   // ✅ avant bind()

bind(fd, (struct sockaddr*)&addr, sizeof(addr));
```

> [!info] Pourquoi `bind()` échoue souvent juste après avoir arrêté un serveur
> Quand une connexion TCP se termine du côté qui a initié la fermeture, le socket reste dans l'état `TIME_WAIT` pendant un certain temps (typiquement 30 à 120 secondes selon le système) — le noyau conserve cette information pour ignorer proprement d'éventuels paquets dupliqués arrivés en retard sur le réseau. Pendant cette période, retenter un `bind()` sur le même port échoue avec `EADDRINUSE` ([[Sockets 03 — TCP — bind, listen, accept, connect]]), même si le processus précédent s'est bien terminé. `SO_REUSEADDR` autorise explicitement à rebinder sur une adresse encore en `TIME_WAIT` — un réflexe quasi systématique en développement, pour ne pas attendre entre deux relances du serveur.

## `SO_REUSEPORT` — plusieurs sockets sur le même port

```c
setsockopt(fd, SOL_SOCKET, SO_REUSEPORT, &val, sizeof(val));
```

> [!info] Répartition de charge au niveau noyau (Linux)
> Contrairement à `SO_REUSEADDR`, `SO_REUSEPORT` permet à **plusieurs sockets actifs simultanément** (souvent un par processus/thread worker) de se lier au même port — le noyau répartit alors les connexions entrantes entre eux, une alternative au multiplexage applicatif ([[Sockets 08 — Multiplexage avec select]]) pour exploiter plusieurs cœurs CPU.

## Autres options courantes

| Option | Rôle |
|---|---|
| `SO_RCVTIMEO` / `SO_SNDTIMEO` | Délai maximal pour un `recv`/`send` bloquant, au-delà duquel l'appel échoue avec `EAGAIN` |
| `SO_KEEPALIVE` | Envoie périodiquement des sondes pour détecter une connexion TCP morte silencieusement (câble débranché, crash distant sans fermeture propre) |
| `SO_RCVBUF` / `SO_SNDBUF` | Taille des buffers de réception/émission du noyau pour ce socket |

## `close()` vs `shutdown()`

```c
int close(int sockfd);                    // décrémente le compteur de références du fd
int shutdown(int sockfd, int how);          // ferme immédiatement une direction de la connexion
// how : SHUT_RD (lecture), SHUT_WR (écriture), SHUT_RDWR (les deux)
```

> [!warning] `close()` ne ferme pas toujours la connexion immédiatement
> Si le même descripteur est partagé entre plusieurs processus (après un `fork()`, voir [[Posix 01 — Processus & fork]]) ou dupliqué (`dup`, voir [[Posix 04 — Descripteurs de fichiers]]), `close()` ne fait que décrémenter un compteur de références — la connexion TCP sous-jacente ne se termine réellement que lorsque **toutes** les copies du descripteur sont fermées. `shutdown()` agit directement sur la connexion, indépendamment du nombre de descripteurs qui la référencent.

## Le *half-close* — terminer l'envoi sans fermer la réception

```c
send_all(fd, donnees, taille);
shutdown(fd, SHUT_WR);   // ✅ signale "je n'enverrai plus rien", garde la lecture ouverte

char reponse[1024];
recv(fd, reponse, sizeof(reponse), 0);   // ✅ toujours possible de recevoir après un SHUT_WR

close(fd);   // fermeture complète une fois la réponse traitée
```

> [!tip] Utile pour signaler explicitement « j'ai terminé d'envoyer »
> `shutdown(fd, SHUT_WR)` envoie un FIN TCP à l'autre extrémité, qui reçoit alors un `recv() == 0` (voir [[Sockets 04 — Envoyer et recevoir (send & recv)]]) marquant la fin des données — tout en gardant la possibilité de recevoir une réponse sur le même socket. Un simple `close()` immédiat ne permettrait pas cette distinction aussi proprement, et risquerait de couper une réponse encore en transit selon le système.

## Prérequis & suite

- [[Sockets — Index des fiches]] ← retour à l'index du module
- [[Sockets 06 — IPv6 & getaddrinfo]] ← précédent
- [[Sockets 04 — Envoyer et recevoir (send & recv)]] ← prérequis (`recv() == 0`, `send_all`)
- [[Sockets 08 — Multiplexage avec select]] ← suite logique
