#c #sockets #non-bloquant #epoll #event-loop

## Rappel : tout ce module a supposé des sockets bloquantes

Jusqu'ici, `accept()`, `recv()`, `connect()` bloquent l'exécution jusqu'à ce qu'une connexion arrive, des données soient disponibles, ou la connexion aboutisse. C'est ce comportement par défaut qui a motivé [[Sockets 08 — Multiplexage avec select]] et [[Sockets 09 — poll & epoll]] : surveiller plusieurs sockets bloquantes à la fois sans qu'aucune ne bloque les autres.

## Rendre un socket non bloquant

```c
#include <fcntl.h>

int flags = fcntl(fd, F_GETFL, 0);
fcntl(fd, F_SETFL, flags | O_NONBLOCK);   // ✅ ajoute le flag sans écraser les autres
```

> [!info] Même flag que pour un fichier ordinaire
> `O_NONBLOCK` est le même flag rencontré en [[Posix 04 — Descripteurs de fichiers]] pour `open()` — cohérent avec le principe qu'un socket est un descripteur de fichier ([[Sockets 01 — Modèle client-serveur & types de sockets]]).

## Le comportement change : retour immédiat au lieu de bloquer

```c
ssize_t n = recv(fd, buffer, sizeof(buffer), 0);

if (n == -1 && (errno == EWOULDBLOCK || errno == EAGAIN)) {
    // ✅ pas une erreur — signifie juste "rien à lire pour l'instant"
} else if (n == -1) {
    // véritable erreur
} else if (n == 0) {
    // connexion fermée par le pair — voir Sockets 04
} else {
    // n octets reçus normalement
}
```

> [!info] `EWOULDBLOCK` et `EAGAIN` sont identiques sur Linux
> Les deux constantes ont la même valeur numérique sur Linux (POSIX les autorise à différer sur d'autres systèmes) — vérifier les deux dans la condition reste la pratique portable recommandée.

## `connect()` sur un socket non bloquant

```c
fcntl(fd, F_SETFL, O_NONBLOCK);
int r = connect(fd, (struct sockaddr*)&addr, sizeof(addr));

if (r == -1 && errno == EINPROGRESS) {
    // ✅ la connexion est en cours — pas encore établie ni échouée
    // attendre que fd devienne inscriptible (POLLOUT / EPOLLOUT), puis vérifier :
    int erreur;
    socklen_t len = sizeof(erreur);
    getsockopt(fd, SOL_SOCKET, SO_ERROR, &erreur, &len);
    if (erreur == 0) { /* connexion réussie */ }
    else { /* connexion échouée, erreur dans "erreur" */ }
}
```

> [!warning] `connect()` non bloquant ne dit pas immédiatement si ça a marché
> `EINPROGRESS` signifie « en cours », pas « réussi ». Il faut surveiller le fd en écriture (`POLLOUT`/`EPOLLOUT`, voir [[Sockets 09 — poll & epoll]]) puis lire `SO_ERROR` via `getsockopt` pour connaître le résultat réel — une erreur de connexion (serveur injoignable, refusé) n'apparaît qu'à cette étape, jamais comme valeur de retour directe de `connect()`.

## Vider un socket en mode *edge-triggered* — boucler jusqu'à `EAGAIN`

```c
while (1) {
    ssize_t n = recv(fd, buffer, sizeof(buffer), 0);
    if (n > 0) {
        // traiter buffer
    } else if (n == -1 && (errno == EWOULDBLOCK || errno == EAGAIN)) {
        break;   // ✅ plus rien à lire pour l'instant — sortir de la boucle
    } else {
        // n == 0 (déconnexion) ou erreur réelle
        break;
    }
}
```

> [!warning] Obligatoire en mode `EPOLLET`
> [[Sockets 09 — poll & epoll]] a signalé qu'`epoll` en mode *edge-triggered* ne signale un fd prêt qu'**une seule fois** par arrivée de données — si plus d'un tampon de données est disponible, ne lire qu'une fois laisserait le reste non lu et non re-signalé. Boucler sur `recv()` jusqu'à obtenir `EWOULDBLOCK`/`EAGAIN` garantit que tout ce qui est disponible a bien été consommé avant de rendre la main à la boucle d'événements.

## La boucle d'événements — l'assemblage final du module

```
Sockets non bloquantes + epoll (ou select/poll)
        = une boucle d'événements (event loop)
        = le principe derrière les serveurs à haute performance (nginx),
          et derrière l'implémentation de asyncio en Python
```

> [!info] Un principe qui dépasse le C
> Ce module s'est concentré sur l'API POSIX/C, mais le mécanisme — sockets non bloquantes surveillées par un multiplexeur, dans une boucle qui ne bloque jamais sur un seul client — est exactement ce qui se cache derrière `asyncio` en Python (voir [[asyncio — Index des fiches]]) ou les frameworks événementiels dans d'autres langages. Comprendre ce module, c'est comprendre ce qu'il y a réellement sous une fonction `async`/`await`.

## Prérequis & suite

- [[Sockets — Index des fiches]] ← retour à l'index du module
- [[Sockets 09 — poll & epoll]] ← précédent, prérequis direct (mode edge-triggered)
- [[Posix 04 — Descripteurs de fichiers]] ← prérequis (`O_NONBLOCK`, déjà rencontré sur un fichier)
- [[asyncio — Index des fiches]] ← suite naturelle côté Python, même principe appliqué au-dessus d'un langage de haut niveau
