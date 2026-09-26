#c #sockets #ipv6 #getaddrinfo

## `struct sockaddr_in6` — l'équivalent IPv6

```c
#include <netinet/in.h>

struct sockaddr_in6 {
    sa_family_t     sin6_family;    // AF_INET6
    in_port_t       sin6_port;      // port, ordre réseau — identique à IPv4
    uint32_t        sin6_flowinfo;  // rarement utilisé
    struct in6_addr sin6_addr;      // adresse IPv6, 128 bits
    uint32_t        sin6_scope_id;  // interface, pour les adresses locales au lien
};
```

```c
struct sockaddr_in6 addr;
memset(&addr, 0, sizeof(addr));
addr.sin6_family = AF_INET6;
addr.sin6_port = htons(8080);
inet_pton(AF_INET6, "::1", &addr.sin6_addr);   // "::1" = loopback IPv6, équivalent de 127.0.0.1
```

`inet_pton`/`inet_ntop` fonctionnent identiquement avec `AF_INET6` (voir [[Sockets 02 — Adressage IPv4 (sockaddr_in)]]) — seule la structure et sa taille changent.

## Le problème : dupliquer tout le code pour IPv4 et IPv6

Écrire un client ou un serveur qui gère IPv4 **et** IPv6 en remplissant manuellement `sockaddr_in` ou `sockaddr_in6` selon le cas oblige à dupliquer chaque appel (`socket`, `bind`/`connect`) derrière un `if`. `getaddrinfo()` résout ce problème en une seule interface, indépendante de la famille d'adresse.

## `getaddrinfo()` — résolution portable et indépendante du protocole

```c
#include <netdb.h>

int getaddrinfo(const char *node, const char *service,
                 const struct addrinfo *hints, struct addrinfo **res);
void freeaddrinfo(struct addrinfo *res);
```

```c
struct addrinfo {
    int              ai_family;    // AF_INET, AF_INET6, ou AF_UNSPEC (les deux)
    int              ai_socktype;  // SOCK_STREAM, SOCK_DGRAM
    int              ai_flags;     // AI_PASSIVE pour un serveur (bind), 0 pour un client
    struct sockaddr *ai_addr;      // résultat rempli — sockaddr_in OU sockaddr_in6
    socklen_t        ai_addrlen;
    struct addrinfo *ai_next;      // liste chaînée — plusieurs résultats possibles
};
```

`getaddrinfo()` accepte un nom d'hôte (`"example.com"`, ou une adresse numérique) et un service (`"8080"`, ou un nom comme `"http"`), et renvoie une **liste** de résultats prêts à l'emploi — y compris la résolution DNS, que `inet_pton` ne fait pas (il n'accepte que des adresses déjà numériques).

## Client portable — essayer chaque résultat jusqu'à connexion réussie

```c
struct addrinfo hints = {0}, *res, *rp;
hints.ai_family = AF_UNSPEC;      // ✅ accepte IPv4 ET IPv6
hints.ai_socktype = SOCK_STREAM;

if (getaddrinfo("example.com", "8080", &hints, &res) != 0) {
    // échec de résolution — gérer l'erreur
}

int fd = -1;
for (rp = res; rp != NULL; rp = rp->ai_next) {
    fd = socket(rp->ai_family, rp->ai_socktype, rp->ai_protocol);
    if (fd == -1) continue;
    if (connect(fd, rp->ai_addr, rp->ai_addrlen) == 0) break;   // ✅ connexion réussie
    close(fd);
    fd = -1;
}
freeaddrinfo(res);   // ✅ toujours libérer la liste chaînée

if (fd == -1) {
    // aucune adresse n'a fonctionné
}
```

> [!tip] Essayer chaque résultat, pas seulement le premier
> Un nom de domaine peut résoudre vers plusieurs adresses (IPv4 et IPv6 mélangées, plusieurs serveurs en répartition de charge) — certaines peuvent être injoignables. Boucler sur `ai_next` jusqu'à une connexion réussie est le pattern robuste recommandé, plutôt que de se limiter au premier résultat.

## Serveur portable — `AI_PASSIVE`

```c
struct addrinfo hints = {0}, *res;
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;   // ✅ adapte l'adresse pour bind() — équivalent de INADDR_ANY/in6addr_any

getaddrinfo(NULL, "8080", &hints, &res);   // node = NULL avec AI_PASSIVE → écoute sur toutes les interfaces

int fd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
bind(fd, res->ai_addr, res->ai_addrlen);
freeaddrinfo(res);

listen(fd, 10);   // suite normale — voir Sockets 03
```

> [!info] `AI_PASSIVE` remplace `INADDR_ANY`/`in6addr_any` manuel
> Avec `node = NULL` et `AI_PASSIVE` dans `hints.ai_flags`, `getaddrinfo()` renvoie directement une adresse « toutes interfaces » adaptée à la famille choisie — plus besoin de choisir soi-même entre `INADDR_ANY` (IPv4) et `in6addr_any` (IPv6, voir [[Sockets 02 — Adressage IPv4 (sockaddr_in)]] pour l'équivalent IPv4).

## Cas particuliers

> [!tip] `getnameinfo()` — l'opération inverse
> Pour retrouver un nom d'hôte/service lisible à partir d'une `struct sockaddr` (l'inverse de `getaddrinfo`), `getnameinfo()` existe avec une interface symétrique — mentionné ici pour mémoire, non détaillé davantage.

## Prérequis & suite

- [[Sockets — Index des fiches]] ← retour à l'index du module
- [[Sockets 05 — UDP — sendto & recvfrom]] ← précédent
- [[Sockets 02 — Adressage IPv4 (sockaddr_in)]] ← prérequis (structures d'adresse de base)
- [[Sockets 07 — Options de socket & fermeture propre]] ← suite logique
