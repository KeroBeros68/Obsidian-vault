#c #sockets #tcp #send #recv

## `send()` et `recv()`

```c
#include <sys/socket.h>

ssize_t send(int sockfd, const void *buf, size_t len, int flags);
ssize_t recv(int sockfd, void *buf, size_t len, int flags);
```

```c
char message[] = "Bonjour serveur";
send(fd, message, sizeof(message), 0);

char buffer[1024];
ssize_t n = recv(fd, buffer, sizeof(buffer), 0);
```

> [!info] `read`/`write` fonctionnent aussi, mais `send`/`recv` sont préférables
> Un socket étant un descripteur de fichier ([[Sockets 01 — Modèle client-serveur & types de sockets]]), `read(fd, buf, len)` et `write(fd, buf, len)` fonctionnent parfaitement dessus. `send`/`recv` ajoutent un paramètre `flags` spécifique aux sockets (`MSG_NOSIGNAL` pour éviter qu'un envoi sur une connexion fermée par le pair ne tue le processus avec `SIGPIPE`, `MSG_WAITALL` pour attendre la réception complète du buffer demandé) — `0` en usage courant.

## Le retour de `recv` — trois cas à distinguer

```c
ssize_t n = recv(fd, buffer, sizeof(buffer), 0);

if (n > 0) {
    // n octets reçus dans buffer
} else if (n == 0) {
    // le pair a fermé la connexion proprement (FIN reçu) — pas une erreur
} else {
    // n == -1 : erreur réelle, consulter errno
}
```

> [!warning] `recv() == 0` n'est pas une erreur
> Contrairement à une intuition naturelle, `0` signale une fermeture propre de la connexion par l'autre extrémité — exactement comme `read()` retourne `0` à la fin d'un fichier (voir [[Posix 04 — Descripteurs de fichiers]]). Confondre ce cas avec une erreur (`-1`) est un bug fréquent chez les débutants.

## Le piège central : TCP ne préserve aucune limite de message

```c
// Émetteur : deux envois distincts
send(fd, "bonjour", 7, 0);
send(fd, "monde", 5, 0);
```

```c
// Récepteur : un seul recv() peut recevoir "bonjourmonde" d'un coup...
// ... ou "bonj" puis "ourmonde" en deux appels, selon le découpage réseau réel
```

> [!warning] Un `send()` ne correspond à aucun `recv()` en particulier
> [[Sockets 01 — Modèle client-serveur & types de sockets]] l'annonçait : TCP transporte un flux d'octets continu, pas des messages délimités. Le nombre d'appels `send()` côté émetteur n'a **aucun rapport garanti** avec le nombre d'appels `recv()` nécessaires côté récepteur pour tout récupérer — les données peuvent être fusionnées, fragmentées, ou les deux. Toute application qui échange des messages structurés doit elle-même définir où un message commence et se termine (délimiteur, longueur préfixée) : TCP ne le fait pas à sa place.

## Lire ou écrire une quantité exacte — le pattern robuste

```c
ssize_t send_all(int fd, const void *buf, size_t len) {
    size_t envoyes = 0;
    while (envoyes < len) {
        ssize_t n = send(fd, (const char*)buf + envoyes, len - envoyes, 0);
        if (n <= 0) return n;      // erreur ou connexion fermée
        envoyes += n;
    }
    return envoyes;
}

ssize_t recv_all(int fd, void *buf, size_t len) {
    size_t recus = 0;
    while (recus < len) {
        ssize_t n = recv(fd, (char*)buf + recus, len - recus, 0);
        if (n <= 0) return n;
        recus += n;
    }
    return recus;
}
```

Même logique que `read_all` en [[Posix 04 — Descripteurs de fichiers]] : boucler jusqu'à obtenir exactement la quantité voulue, puisque ni `send` ni `recv` ne le garantissent en un seul appel.

## Délimiter les messages applicatifs — longueur préfixée

```c
// Émetteur : préfixer chaque message par sa taille (4 octets, ordre réseau)
uint32_t taille = htonl(strlen(message));
send_all(fd, &taille, sizeof(taille));
send_all(fd, message, strlen(message));

// Récepteur : lire la taille d'abord, puis exactement ce nombre d'octets
uint32_t taille_recue;
recv_all(fd, &taille_recue, sizeof(taille_recue));
taille_recue = ntohl(taille_recue);

char *message = malloc(taille_recue + 1);
recv_all(fd, message, taille_recue);
message[taille_recue] = '\0';
```

> [!tip] Deux stratégies courantes de délimitation
> **Longueur préfixée** (ci-dessus) : robuste, fonctionne avec des données binaires quelconques. **Délimiteur** (ex. `\n` pour un protocole ligne par ligne, comme HTTP ou SMTP) : plus lisible pour du texte, mais exige de scanner le buffer reçu à la recherche du délimiteur, en gérant le cas où il arrive coupé entre deux `recv()`.

## Prérequis & suite

- [[Sockets — Index des fiches]] ← retour à l'index du module
- [[Sockets 03 — TCP — bind, listen, accept, connect]] ← précédent
- [[Posix 04 — Descripteurs de fichiers]] ← prérequis (lecture/écriture partielle, `read_all`)
- [[Sockets 05 — UDP — sendto & recvfrom]] ← suite logique
