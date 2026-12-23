#cpp #reseau #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **`EAGAIN`** | Code `errno` signalant qu'une opération non bloquante aurait bloqué — pas une erreur à proprement parler, un signal "réessaie plus tard". |
| **`EBADF`** | Code `errno` signalant un descripteur de fichier invalide — typiquement un fd déjà fermé qu'on tente de réutiliser. |
| **Fermeture propre (connexion)** | `recv()` renvoyant `0` : le pair a fermé la connexion proprement (pas une erreur) — à distinguer d'un `recv()` renvoyant `-1`. |
| **Move-only** | Type dont la copie est désactivée (`= delete`) mais le déplacement conservé — garantit une propriété unique d'une ressource comme un fd. |
| **RAII (socket)** | Application du principe RAII à un descripteur de socket : acquisition dans le constructeur (`::socket`), libération dans le destructeur (`::close`). Voir [[Mémoire moderne C++ 01 — RAII]]. |
| **Stack unwinding (déroulement de pile)** | Destruction en chaîne des objets locaux lors de la propagation d'une exception — contexte dans lequel un destructeur ne doit jamais lever à son tour. |
| **`std::system_error`** | Exception standard portant un code d'erreur système (`errno`) et une catégorie (`std::generic_category()`) — traduction idiomatique d'une erreur POSIX en C++. |
