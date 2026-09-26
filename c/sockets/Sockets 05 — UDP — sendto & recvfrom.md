#c #sockets #udp #sendto #recvfrom

## Pas de connexion — l'adresse à chaque envoi

Contrairement à TCP ([[Sockets 03 — TCP — bind, listen, accept, connect]]), UDP n'a ni `listen()` ni `accept()` ni `connect()` obligatoire : chaque envoi précise sa destination, chaque réception révèle son expéditeur.

```c
#include <sys/socket.h>

ssize_t sendto(int sockfd, const void *buf, size_t len, int flags,
                const struct sockaddr *dest_addr, socklen_t addrlen);

ssize_t recvfrom(int sockfd, void *buf, size_t len, int flags,
                  struct sockaddr *src_addr, socklen_t *addrlen);
```

## Un serveur UDP minimal

```c
int fd = socket(AF_INET, SOCK_DGRAM, 0);   // SOCK_DGRAM — voir Sockets 01

struct sockaddr_in serveur = {0};
serveur.sin_family = AF_INET;
serveur.sin_port = htons(9000);
serveur.sin_addr.s_addr = INADDR_ANY;
bind(fd, (struct sockaddr*)&serveur, sizeof(serveur));   // bind() reste nécessaire côté serveur

char buffer[1024];
struct sockaddr_in client;
socklen_t len = sizeof(client);

ssize_t n = recvfrom(fd, buffer, sizeof(buffer), 0, (struct sockaddr*)&client, &len);
// buffer contient le datagramme, client contient l'adresse de l'expéditeur

sendto(fd, "reçu", 4, 0, (struct sockaddr*)&client, len);   // répondre à CET expéditeur précis
```

## Un client UDP minimal

```c
int fd = socket(AF_INET, SOCK_DGRAM, 0);   // pas de bind() nécessaire — port éphémère attribué automatiquement

struct sockaddr_in serveur = {0};
serveur.sin_family = AF_INET;
serveur.sin_port = htons(9000);
inet_pton(AF_INET, "127.0.0.1", &serveur.sin_addr);

sendto(fd, "ping", 4, 0, (struct sockaddr*)&serveur, sizeof(serveur));   // pas de connect() requis

char buffer[1024];
recvfrom(fd, buffer, sizeof(buffer), 0, NULL, NULL);   // NULL : source déjà connue (le serveur)
```

## Le contraire exact du piège TCP : un datagramme = un `recvfrom()`

> [!info] UDP préserve les limites de message
> [[Sockets 04 — Envoyer et recevoir (send & recv)]] a montré que TCP peut fusionner ou fragmenter les données entre plusieurs appels. UDP fait l'inverse : chaque `sendto()` correspond à **exactement un** datagramme, livré en entier ou pas du tout à un `recvfrom()` — jamais fusionné avec un autre datagramme, jamais tronqué silencieusement en plusieurs réceptions. Si le buffer de réception est trop petit, l'excédent est simplement perdu (pas mis de côté pour le prochain appel).

## Ce qu'UDP ne garantit PAS

> [!warning] Aucune fiabilité, aucun ordre
> Un datagramme envoyé peut ne **jamais arriver** (perdu silencieusement, sans notification), et deux datagrammes envoyés dans un ordre donné peuvent arriver dans un ordre différent — UDP ne fait aucun effort pour corriger cela, contrairement à TCP. Une application qui a besoin de fiabilité ou d'ordre sur UDP doit l'implémenter elle-même (numéros de séquence, accusés de réception, retransmission) — ou simplement utiliser TCP si ces garanties sont indispensables.

## Taille d'un datagramme

> [!info] Une limite pratique bien plus basse que la limite théorique
> Un datagramme UDP peut théoriquement atteindre 65 507 octets, mais au-delà d'environ 1472 octets (MTU Ethernet typique de 1500 octets, moins les en-têtes IP/UDP), le datagramme est fragmenté au niveau IP — chaque fragment perdu invalide tout le datagramme. En pratique, garder les datagrammes UDP sous ~1400 octets évite ce risque de fragmentation silencieuse.

## `connect()` sur un socket UDP — un raccourci, pas une vraie connexion

```c
int fd = socket(AF_INET, SOCK_DGRAM, 0);
connect(fd, (struct sockaddr*)&serveur, sizeof(serveur));   // ✅ valide sur UDP aussi

send(fd, "ping", 4, 0);        // ✅ plus besoin de préciser l'adresse à chaque envoi
recv(fd, buffer, sizeof(buffer), 0);   // ✅ ne reçoit que de cette adresse fixée
```

> [!tip] Fixer un pair par défaut sans poignée de main
> Appeler `connect()` sur un socket UDP ne déclenche **aucun** échange réseau (pas de handshake comme TCP) — il enregistre juste localement une adresse par défaut, permettant d'utiliser `send()`/`recv()` au lieu de `sendto()`/`recvfrom()`, et de filtrer les datagrammes reçus pour ne garder que ceux de cette adresse. Pratique quand un socket UDP ne dialogue qu'avec un seul pair pendant toute sa durée de vie.

## Prérequis & suite

- [[Sockets — Index des fiches]] ← retour à l'index du module
- [[Sockets 04 — Envoyer et recevoir (send & recv)]] ← précédent, prérequis direct (contraste TCP/UDP)
- [[Sockets 06 — IPv6 & getaddrinfo]] ← suite logique
