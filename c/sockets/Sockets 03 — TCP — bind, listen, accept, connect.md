#c #sockets #tcp #bind #listen #accept #connect

## `bind()` — associer le socket à une adresse

```c
#include <sys/socket.h>

int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
// Retourne 0 si succès, -1 sinon
```

```c
int fd = socket(AF_INET, SOCK_STREAM, 0);

struct sockaddr_in serveur;
memset(&serveur, 0, sizeof(serveur));
serveur.sin_family = AF_INET;
serveur.sin_port = htons(8080);
serveur.sin_addr.s_addr = INADDR_ANY;

bind(fd, (struct sockaddr*)&serveur, sizeof(serveur));   // réserve le port 8080 pour ce socket
```

`bind()` associe le socket créé à une adresse et un port locaux — indispensable côté serveur pour que les clients sachent où se connecter. Voir [[Sockets 02 — Adressage IPv4 (sockaddr_in)]] pour remplir `sockaddr_in`.

> [!warning] `EADDRINUSE` si le port est déjà occupé
> `bind()` échoue si un autre socket écoute déjà sur la même combinaison adresse/port — fréquent en développement quand un serveur précédent n'a pas complètement libéré le port (voir `TIME_WAIT` et `SO_REUSEADDR` en [[Sockets 07 — Options de socket & fermeture propre]]).

## `listen()` — passer en mode écoute

```c
int listen(int sockfd, int backlog);
```

```c
listen(fd, 10);   // accepte jusqu'à 10 connexions en attente non encore traitées par accept()
```

`listen()` transforme le socket en socket **passif**, prêt à recevoir des connexions entrantes. `backlog` fixe la taille de la file d'attente des connexions déjà établies au niveau TCP mais pas encore récupérées par un appel à `accept()` — au-delà, de nouvelles tentatives de connexion sont rejetées ou retardées.

## `accept()` — récupérer une connexion entrante

```c
int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
// Retourne un NOUVEAU descripteur de fichier pour cette connexion précise
```

```c
struct sockaddr_in client_addr;
socklen_t len = sizeof(client_addr);

int fd_client = accept(fd, (struct sockaddr*)&client_addr, &len);   // bloque jusqu'à une connexion
// fd_client sert à communiquer AVEC CE CLIENT — fd reste disponible pour d'autres accept()
```

> [!info] Deux sockets bien distincts côté serveur
> `fd` (le socket d'écoute, créé une fois) et `fd_client` (créé à chaque `accept()` réussi) ont des rôles différents : `fd` ne sert **jamais** à échanger des données, seulement à accepter de nouvelles connexions ; `fd_client` sert exclusivement à parler avec ce client précis, et doit être fermé indépendamment une fois la conversation terminée. Un serveur qui gère plusieurs clients garde `fd` ouvert en permanence et accumule des `fd_client` (un par client actif) — le sujet des fiches [[Sockets 08 — Multiplexage avec select]] et suivantes.

## `connect()` — côté client, initier la connexion

```c
int connect(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```

```c
int fd = socket(AF_INET, SOCK_STREAM, 0);

struct sockaddr_in serveur;
memset(&serveur, 0, sizeof(serveur));
serveur.sin_family = AF_INET;
serveur.sin_port = htons(8080);
inet_pton(AF_INET, "192.168.1.10", &serveur.sin_addr);   // adresse EXACTE du serveur, pas INADDR_ANY

connect(fd, (struct sockaddr*)&serveur, sizeof(serveur));   // déclenche la poignée de main TCP
```

`connect()` déclenche la poignée de main à trois voies (*three-way handshake*) de TCP et bloque jusqu'à son aboutissement (ou son échec) — une fois réussi, le même `fd` sert à `send()`/`recv()` avec le serveur.

## Exemple complet minimal

```c
// --- Serveur ---
int fd = socket(AF_INET, SOCK_STREAM, 0);
struct sockaddr_in addr = {0};
addr.sin_family = AF_INET;
addr.sin_port = htons(8080);
addr.sin_addr.s_addr = INADDR_ANY;

bind(fd, (struct sockaddr*)&addr, sizeof(addr));
listen(fd, 10);

while (1) {
    int fd_client = accept(fd, NULL, NULL);   // NULL, NULL : adresse du client non récupérée ici
    // ... communiquer via fd_client (voir Sockets 04) ...
    close(fd_client);
}
```

```c
// --- Client ---
int fd = socket(AF_INET, SOCK_STREAM, 0);
struct sockaddr_in addr = {0};
addr.sin_family = AF_INET;
addr.sin_port = htons(8080);
inet_pton(AF_INET, "127.0.0.1", &addr.sin_addr);

connect(fd, (struct sockaddr*)&addr, sizeof(addr));
// ... communiquer via fd (voir Sockets 04) ...
close(fd);
```

> [!tip] `accept(fd, NULL, NULL)` est parfaitement valide
> Passer `NULL` pour les deux derniers paramètres de `accept()` ignore simplement l'adresse du client connecté — utile quand seule la communication compte, sans avoir besoin de savoir qui s'est connecté.

## Prérequis & suite

- [[Sockets — Index des fiches]] ← retour à l'index du module
- [[Sockets 02 — Adressage IPv4 (sockaddr_in)]] ← précédent, prérequis direct
- [[Sockets 04 — Envoyer et recevoir (send & recv)]] ← suite logique
