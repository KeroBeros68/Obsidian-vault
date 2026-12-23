#cpp #reseau #exceptions

## Deux mondes qui se rencontrent

L'API socket POSIX (`::socket`, `::bind`, `::connect`...) signale ses erreurs à la C : valeur de retour `-1` et `errno` global (voir [[Sockets 03 — TCP — bind, listen, accept, connect]]). Un wrapper C++ doit décider comment traduire ça dans un idiome du langage — et le choix a des conséquences concrètes sur l'appelant.

## Traduire errno en exception

```cpp
int fd = ::connect(sock.get(), addr, len);
if (fd == -1)
    throw std::system_error(errno, std::generic_category(), "connect");
```

`std::system_error` porte le code d'erreur (`errno`) et un message contextuel, et s'intègre à la hiérarchie standard des exceptions (voir [[Exceptions C++ 02 — Hiérarchie std::exception]]). L'appelant peut filtrer sur `.code()` sans parser une chaîne.

> [!tip] Pourquoi une exception plutôt qu'un code de retour ici
> Une erreur de connexion réseau est rarement traitable localement — elle doit remonter plusieurs niveaux (jusqu'au code qui décide de réessayer, de changer de serveur, ou d'abandonner). Une exception traverse ces niveaux sans qu'aucun intermédiaire ait besoin de vérifier et propager un code de retour manuellement.

## Le destructeur ne doit jamais laisser passer d'exception

```cpp
~Socket() {
    if (fd_ != -1) {
        ::close(fd_);   // ✅ valeur de retour ignorée volontairement, pas de throw
    }
}
```

```cpp
~Socket() {
    if (fd_ != -1 && ::close(fd_) == -1)
        throw std::system_error(errno, std::generic_category());   // ❌ danger
}
```

Un destructeur est appelé pendant le déroulement de pile (*stack unwinding*) consécutif à une exception déjà en cours. Si le destructeur en lève une seconde pendant ce déroulement, le programme appelle `std::terminate` — il n'existe aucun moyen propre de gérer deux exceptions simultanées. Voir [[Exceptions C++ 03 — RAII & exceptions]] pour le principe général, et [[Exceptions C++ 04 — noexcept]] pour la règle `noexcept` implicite des destructeurs.

> [!warning] `close()` peut échouer, et c'est presque toujours sans conséquence exploitable
> `close()` peut renvoyer `-1` (`EINTR`, `EIO`...), mais à ce stade le fd est de toute façon libéré côté noyau dans l'immense majorité des cas. Logger l'échec est raisonnable ; lever une exception dans le destructeur ne l'est pas.

## Codes d'erreur quand l'appelant doit décider localement

Toutes les erreurs réseau ne justifient pas une exception. `recv()` qui renvoie `0` (connexion fermée proprement par le pair) est un **résultat normal**, pas une erreur — le traiter comme une exception forcerait l'appelant à écrire un `try/catch` pour un cas attendu à chaque itération de boucle.

```cpp
ssize_t n = ::recv(fd_, buf, len, 0);
if (n == 0) {
    // ✅ connexion fermée par le pair — cas normal, pas d'exception
} else if (n < 0) {
    throw std::system_error(errno, std::generic_category(), "recv");  // ✅ erreur réelle
}
```

> [!tip] Règle de partage
> Exception = situation anormale que l'appelant immédiat ne peut pas traiter. Valeur de retour / code = résultat faisant partie du protocole normal (fin de connexion, `EAGAIN` sur un socket non bloquant — voir [[Sockets 10 — Sockets non bloquantes]]).

## Prérequis & suite

- [[Réseau C++ — Index des fiches]] ← retour à l'index du module
- [[Réseau C++ 01 — RAII appliqué, wrapper de socket]] ← prérequis (destructeur fermant le fd)
- [[Exceptions C++ 03 — RAII & exceptions]] ← prérequis (exceptions et déroulement de pile)
- [[Exceptions C++ 04 — noexcept]] ← prérequis (noexcept implicite des destructeurs)
- [[Sockets 07 — Options de socket & fermeture propre]] ← complément (fermeture côté C)
