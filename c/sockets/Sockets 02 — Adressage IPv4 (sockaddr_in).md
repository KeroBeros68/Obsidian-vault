#c #sockets #ipv4 #sockaddr

## `struct sockaddr` — une interface générique

Les fonctions comme `bind()` ou `connect()` acceptent un pointeur `struct sockaddr*` générique, quelle que soit la famille d'adresse réelle (IPv4, IPv6, Unix) — chaque famille définit sa propre structure concrète, castée vers ce type générique au moment de l'appel.

```c
struct sockaddr {
    sa_family_t sa_family;   // famille d'adresse (AF_INET, AF_INET6...)
    char        sa_data[14]; // contenu spécifique à la famille — jamais rempli directement
};
```

> [!info] Un ancêtre du polymorphisme, en C pur
> Personne ne remplit directement `sockaddr` — on remplit la structure concrète correspondante (`sockaddr_in` pour IPv4), puis on la cast en `sockaddr*` pour l'appel de fonction. Le noyau lit `sa_family` en tête de la structure pour savoir comment interpréter le reste des octets. Voir [[Pointeurs 06 — void* & const]] pour l'idée générale de manipuler une donnée via un pointeur générique.

## `struct sockaddr_in` — l'adresse IPv4 concrète

```c
#include <netinet/in.h>

struct sockaddr_in {
    sa_family_t    sin_family;   // toujours AF_INET
    in_port_t      sin_port;     // port, en ORDRE RÉSEAU (voir plus bas)
    struct in_addr sin_addr;     // adresse IPv4
};

struct in_addr {
    uint32_t s_addr;   // adresse IPv4 sur 32 bits, en ordre réseau
};
```

## Le problème de l'ordre des octets (endianness)

Les architectures ne stockent pas les entiers multi-octets dans le même ordre (little-endian sur x86, big-endian possible ailleurs) — le réseau impose un ordre fixe (« ordre réseau », big-endian), indépendant de la machine.

```c
#include <arpa/inet.h>

uint16_t htons(uint16_t hostshort);   // host to network short — pour sin_port
uint32_t htonl(uint32_t hostlong);     // host to network long — pour une adresse brute
uint16_t ntohs(uint16_t netshort);      // network to host short — sens inverse
uint32_t ntohl(uint32_t netlong);        // network to host long
```

```c
struct sockaddr_in addr;
addr.sin_port = htons(8080);   // ✅ conversion systématique, quelle que soit l'architecture
```

> [!warning] Oublier `htons`/`htonl` casse le code sur certaines architectures
> Assigner directement `addr.sin_port = 8080;` sans `htons` peut sembler fonctionner sur une machine little-endian par coïncidence partielle, mais produit un port totalement différent une fois interprété par le réseau ou une machine d'architecture différente. Toujours convertir port et adresse, sans exception.

## Convertir une adresse texte ↔ binaire : `inet_pton`/`inet_ntop`

```c
#include <arpa/inet.h>

int inet_pton(int af, const char *src, void *dst);       // texte → binaire ("presentation to network")
const char *inet_ntop(int af, const void *src, char *dst, socklen_t size);  // binaire → texte
```

```c
struct sockaddr_in addr;
addr.sin_family = AF_INET;
addr.sin_port = htons(8080);
inet_pton(AF_INET, "192.168.1.10", &addr.sin_addr);   // remplit sin_addr depuis une chaîne

char buf[INET_ADDRSTRLEN];
inet_ntop(AF_INET, &addr.sin_addr, buf, sizeof(buf));   // "192.168.1.10"
```

## `INADDR_ANY` — écouter sur toutes les interfaces

```c
struct sockaddr_in addr;
addr.sin_family = AF_INET;
addr.sin_port = htons(8080);
addr.sin_addr.s_addr = INADDR_ANY;   // ✅ équivalent à inet_pton(AF_INET, "0.0.0.0", ...)
```

> [!tip] `INADDR_ANY` côté serveur, une adresse précise côté client
> Un serveur qui écoute veut généralement accepter les connexions sur toutes les interfaces réseau de la machine (`INADDR_ANY`), pas seulement une adresse IP précise. Un client, à l'inverse, a besoin de l'adresse exacte du serveur cible pour `connect()` — voir [[Sockets 03 — TCP — bind, listen, accept, connect]].

## Exemple complet — remplir une adresse serveur

```c
struct sockaddr_in serveur;
memset(&serveur, 0, sizeof(serveur));   // ✅ mettre à zéro d'abord — évite des champs indéterminés
serveur.sin_family = AF_INET;
serveur.sin_port = htons(8080);
serveur.sin_addr.s_addr = INADDR_ANY;

// Utilisation avec bind() — nécessite le cast vers sockaddr*
bind(fd, (struct sockaddr*)&serveur, sizeof(serveur));
```

> [!warning] Toujours initialiser la structure avec `memset`
> `sockaddr_in` contient parfois des champs de padding non utilisés (`sin_zero`) — les laisser indéterminés (mémoire non initialisée, voir [[Bases 02 — Variables, types & constantes]]) est un comportement risqué. `memset(&addr, 0, sizeof(addr));` avant de remplir les champs utiles élimine le problème systématiquement.

## Prérequis & suite

- [[Sockets — Index des fiches]] ← retour à l'index du module
- [[Sockets 01 — Modèle client-serveur & types de sockets]] ← précédent
- [[Pointeurs 06 — void* & const]] ← prérequis (cast générique `sockaddr*`)
- [[Sockets 03 — TCP — bind, listen, accept, connect]] ← suite logique
