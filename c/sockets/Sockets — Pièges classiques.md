#c #sockets #pièges #erreurs #debugging

## 🪤 Piège 1 — Oublier `htons`/`htonl`

```c
addr.sin_port = 8080;   // ❌ pas de conversion — port faux une fois interprété sur le réseau
addr.sin_port = htons(8080);   // ✅
```

Voir [[Sockets 02 — Adressage IPv4 (sockaddr_in)]].

---

## 🪤 Piège 2 — Structure d'adresse non initialisée

```c
struct sockaddr_in addr;
addr.sin_family = AF_INET;
addr.sin_port = htons(8080);
// sin_zero et champs de padding laissés indéterminés
```

`memset(&addr, 0, sizeof(addr));` avant de remplir les champs — voir [[Sockets 02 — Adressage IPv4 (sockaddr_in)]].

---

## 🪤 Piège 3 — Confondre le socket d'écoute et le socket de connexion

```c
recv(fd_listen, buffer, sizeof(buffer), 0);   // ❌ fd_listen ne sert jamais à échanger des données
```

Utiliser le fd retourné par `accept()` pour communiquer — voir [[Sockets 03 — TCP — bind, listen, accept, connect]].

---

## 🪤 Piège 4 — Traiter `recv() == 0` comme une erreur

```c
if (n < 0) { /* fermer la connexion */ }   // ⚠️ ignore le cas n == 0
```

`n == 0` signifie une fermeture propre par le pair, pas une erreur — voir [[Sockets 04 — Envoyer et recevoir (send & recv)]].

---

## 🪤 Piège 5 — Supposer qu'un `send()` correspond à un `recv()`

```c
send(fd, "bonjour", 7, 0);
send(fd, "monde", 5, 0);
// côté récepteur : un seul recv() peut tout recevoir d'un coup, ou en plusieurs morceaux
```

Délimiter les messages applicativement (longueur préfixée ou délimiteur) — voir [[Sockets 04 — Envoyer et recevoir (send & recv)]].

---

## 🪤 Piège 6 — `bind()` qui échoue juste après avoir arrêté le serveur précédent

```c
bind(fd, (struct sockaddr*)&addr, sizeof(addr));   // ❌ EADDRINUSE, le port est en TIME_WAIT
```

`SO_REUSEADDR` avant `bind()` — voir [[Sockets 07 — Options de socket & fermeture propre]].

---

## 🪤 Piège 7 — `select()` avec un `nfds` incorrect

```c
select(fd_listen, &readfds, NULL, NULL, NULL);   // ❌ devrait être max_fd + 1, pas juste fd_listen
```

Recalculer `nfds` = plus grand descripteur surveillé + 1, à chaque itération — voir [[Sockets 08 — Multiplexage avec select]].

---

## 🪤 Piège 8 — Réutiliser un `fd_set` d'un appel précédent

```c
fd_set readfds;
FD_ZERO(&readfds);
FD_SET(fd, &readfds);
select(...);
select(...);   // ❌ readfds a été modifié par le premier select() — ne contient plus l'ensemble original
```

Reconstruire `fd_set` avant chaque appel — voir [[Sockets 08 — Multiplexage avec select]].

---

## 🪤 Piège 9 — Ne pas boucler jusqu'à `EAGAIN` en mode edge-triggered

```c
// EPOLLET actif, mais un seul recv() par notification
recv(fd, buffer, sizeof(buffer), 0);   // ❌ peut laisser des données non lues, jamais re-signalées
```

Boucler jusqu'à `EWOULDBLOCK`/`EAGAIN` — voir [[Sockets 10 — Sockets non bloquantes]].

---

## 🪤 Piège 10 — Croire que `connect()` non bloquant renvoie le résultat final

```c
int r = connect(fd, (struct sockaddr*)&addr, sizeof(addr));
if (r == 0) { /* connecté */ }   // ⚠️ ignore EINPROGRESS — la vraie réponse arrive plus tard
```

Attendre la disponibilité en écriture puis vérifier `SO_ERROR` via `getsockopt` — voir [[Sockets 10 — Sockets non bloquantes]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `htons`/`htonl` oubliés | Toujours convertir port et adresse |
| Structure d'adresse non initialisée | `memset` avant de remplir les champs |
| Socket d'écoute utilisé pour échanger des données | Utiliser le fd retourné par `accept()` |
| `recv() == 0` traité comme une erreur | Distinguer 0 (fermeture), -1 (erreur), >0 (données) |
| `send()`/`recv()` supposés symétriques | Délimiter les messages applicativement |
| `EADDRINUSE` après redémarrage du serveur | `SO_REUSEADDR` |
| `nfds` incorrect dans `select()` | Recalculer `max_fd + 1` à chaque itération |
| `fd_set` réutilisé sans reconstruction | Reconstruire avant chaque appel |
| Lecture unique en mode edge-triggered | Boucler jusqu'à `EAGAIN` |
| Résultat de `connect()` non bloquant mal interprété | Vérifier `SO_ERROR` après disponibilité en écriture |
