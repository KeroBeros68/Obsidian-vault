#c #sockets #bases #client-serveur

## Un socket est un descripteur de fichier

Comme rappelé en [[Posix 04 — Descripteurs de fichiers]], un socket est une ressource ouverte identifiée par un entier — une fois créé, il se manipule avec les mêmes primitives que n'importe quel fd (`read`, `write`, `close`), en plus de ses propres fonctions dédiées au réseau (`send`, `recv`, `bind`, `connect`...).

```
fd 3 → fichier ouvert avec open()
fd 4 → socket ouvert avec socket()   ← même table de descripteurs, même noyau derrière
```

## Le modèle client-serveur

```
SERVEUR                              CLIENT
socket()                             socket()
bind()      ← adresse + port
listen()    ← attend des connexions
accept()    ← bloque jusqu'à un client
   │                                 connect()  → vers l'adresse du serveur
   └────────── connexion établie ──────────────┘
read()/recv() ←──── send()/write() ────→ read()/recv()
write()/send() ────→ recv()/read() ←──── write()/send()
close()                               close()
```

Le serveur se met en attente (`bind` + `listen`) et réagit aux connexions entrantes (`accept`) ; le client initie activement la connexion (`connect`) vers une adresse connue. Chaque étape est détaillée dans les fiches suivantes du module.

## Créer un socket

```c
#include <sys/socket.h>

int socket(int domain, int type, int protocol);
// Retourne un descripteur de fichier, ou -1 en cas d'erreur (voir errno)
```

## Le domaine — quel type d'adresse

| Constante | Signification |
|---|---|
| `AF_INET` | Adresses IPv4 |
| `AF_INET6` | Adresses IPv6 — voir [[Sockets 06 — IPv6 & getaddrinfo]] |
| `AF_UNIX` (ou `AF_LOCAL`) | Communication locale entre processus sur la même machine, via un chemin de fichier — pas de réseau réel |

## Le type — quelle sémantique de transport

| Constante | Protocole associé | Sémantique |
|---|---|---|
| `SOCK_STREAM` | TCP | Flux d'octets fiable, ordonné, orienté connexion — voir [[Sockets 03 — TCP — bind, listen, accept, connect]] |
| `SOCK_DGRAM` | UDP | Datagrammes indépendants, non fiable, sans connexion — voir [[Sockets 05 — UDP — sendto & recvfrom]] |

```c
int fd_tcp = socket(AF_INET, SOCK_STREAM, 0);   // socket TCP IPv4
int fd_udp = socket(AF_INET, SOCK_DGRAM, 0);     // socket UDP IPv4
```

> [!info] Le troisième paramètre à 0
> `protocol` précise le protocole exact au sein d'une combinaison domaine/type — en pratique, `0` suffit presque toujours : le noyau déduit le bon protocole (TCP pour `SOCK_STREAM`, UDP pour `SOCK_DGRAM`) à partir des deux premiers paramètres.

## TCP vs UDP — l'essentiel avant de détailler

| | TCP (`SOCK_STREAM`) | UDP (`SOCK_DGRAM`) |
|---|---|---|
| Connexion | Orientée connexion (`connect`/`accept` requis) | Sans connexion |
| Fiabilité | Livraison garantie, retransmission automatique | Aucune garantie — un datagramme peut se perdre |
| Ordre | Octets livrés dans l'ordre d'envoi | Aucun ordre garanti entre datagrammes |
| Unité | Flux continu d'octets, sans limite de message | Messages (datagrammes) individuels et délimités |
| Usage typique | HTTP, SSH, transfert de fichiers | DNS, streaming vidéo, jeux temps réel |

> [!warning] TCP n'a pas de notion de "message"
> Un `send()` de 100 octets côté émetteur ne garantit pas un `recv()` de 100 octets côté récepteur — TCP traite les données comme un flux continu, potentiellement fragmenté ou regroupé différemment. Voir [[Sockets 04 — Envoyer et recevoir (send & recv)]] pour les conséquences pratiques de cette différence.

## Prérequis & suite

- [[Sockets — Index des fiches]] ← retour à l'index du module
- [[Posix 04 — Descripteurs de fichiers]] ← prérequis direct (un socket est un fd)
- [[Sockets 02 — Adressage IPv4 (sockaddr_in)]] ← suite logique
