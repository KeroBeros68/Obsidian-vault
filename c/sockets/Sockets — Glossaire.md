#c #sockets #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **`AF_INET` / `AF_INET6` / `AF_UNIX`** | Familles d'adresses : IPv4, IPv6, ou communication locale entre processus. |
| **`AI_PASSIVE`** | Flag de `getaddrinfo()` adaptant l'adresse résultante pour `bind()` côté serveur (équivalent de `INADDR_ANY`). |
| **backlog** | Taille de la file d'attente des connexions TCP établies mais pas encore récupérées par `accept()`. |
| **boucle d'événements (event loop)** | Combinaison de sockets non bloquantes et d'un multiplexeur (`select`/`poll`/`epoll`) dans une boucle qui ne bloque jamais sur un seul client — principe sous-jacent d'`asyncio` et des serveurs événementiels. |
| **datagramme** | Unité de données UDP, envoyée et reçue en un seul bloc atomique via `sendto`/`recvfrom`. Voir [[Sockets 05 — UDP — sendto & recvfrom]]. |
| **délimitation de message** | Mécanisme applicatif (longueur préfixée ou délimiteur) nécessaire car TCP ne préserve aucune limite de message. Voir [[Sockets 04 — Envoyer et recevoir (send & recv)]]. |
| **`EINPROGRESS`** | Code retourné par `connect()` non bloquant indiquant que la connexion est en cours, ni réussie ni échouée. |
| **`epoll`** | Mécanisme de multiplexage spécifique à Linux, conservant une liste d'intérêt dans le noyau entre les appels — coût proportionnel aux événements réels, pas au nombre total de descripteurs. |
| **`EWOULDBLOCK` / `EAGAIN`** | Code d'erreur signalant « rien à faire pour l'instant » sur un descripteur non bloquant — pas une véritable erreur. |
| **`getaddrinfo()`** | Fonction de résolution de nom/service portable et indépendante du protocole (IPv4/IPv6), incluant la résolution DNS. Voir [[Sockets 06 — IPv6 & getaddrinfo]]. |
| **`INADDR_ANY`** | Adresse spéciale signifiant « toutes les interfaces réseau de la machine », utilisée côté serveur avec `bind()`. |
| **level-triggered / edge-triggered** | Deux modes de notification d'`epoll` : signalement répété tant que des données restent disponibles, ou signalement unique à l'arrivée de nouvelles données. |
| **multiplexage** | Surveillance de plusieurs descripteurs à la fois depuis un seul thread, pour éviter qu'un appel bloquant sur l'un ne bloque les autres. Voir [[Sockets 08 — Multiplexage avec select]]. |
| **`O_NONBLOCK`** | Flag rendant un socket non bloquant : les appels retournent immédiatement plutôt que d'attendre. Voir [[Sockets 10 — Sockets non bloquantes]]. |
| **ordre réseau (network byte order)** | Ordre des octets fixe (big-endian) utilisé pour les entiers transmis sur le réseau, indépendant de l'architecture — voir `htons`/`htonl`. |
| **poignée de main à trois voies (three-way handshake)** | Séquence d'établissement d'une connexion TCP déclenchée par `connect()`. |
| **problème du C10K** | Difficulté à gérer efficacement des dizaines de milliers de connexions simultanées avec `select`/`poll`. Voir [[Sockets 09 — poll & epoll]]. |
| **`select()` / `fd_set`** | Mécanisme de multiplexage historique, limité par `FD_SETSIZE` et un coût de parcours en O(n) par appel. |
| **`shutdown()` / half-close** | Fermeture explicite d'une seule direction (lecture ou écriture) d'une connexion TCP, sans fermer l'autre. |
| **`SO_REUSEADDR`** | Option autorisant à rebinder immédiatement un port encore en `TIME_WAIT`. Voir [[Sockets 07 — Options de socket & fermeture propre]]. |
| **`SOCK_STREAM` / `SOCK_DGRAM`** | Types de socket : flux TCP fiable, ou datagramme UDP sans connexion. |
| **`sockaddr` / `sockaddr_in` / `sockaddr_in6`** | Structures d'adresse génériques (`sockaddr`) et concrètes (IPv4/IPv6). Voir [[Sockets 02 — Adressage IPv4 (sockaddr_in)]]. |
| **socket** | Descripteur de fichier représentant un point de communication réseau, créé par `socket()`. Voir [[Sockets 01 — Modèle client-serveur & types de sockets]]. |
| **socket d'écoute vs socket de connexion** | Le socket créé une fois et passé à `listen()`/`accept()` (jamais utilisé pour échanger des données) vs le socket retourné par chaque `accept()` (dédié à un client précis). Voir [[Sockets 03 — TCP — bind, listen, accept, connect]]. |
| **`TIME_WAIT`** | État transitoire d'un socket TCP après fermeture, pendant lequel le port reste réservé pour ignorer d'éventuels paquets dupliqués tardifs. |
