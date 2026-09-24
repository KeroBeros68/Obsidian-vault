#cpp #exceptions #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **`catch(...)`** | Bloc capturant n'importe quelle exception, quel que soit son type, sans accès à ses détails. |
| **déroulement de pile (stack unwinding)** | Destruction automatique, dans l'ordre inverse de construction, des objets locaux des portées traversées par une exception qui se propage. Voir [[Exceptions C++ 03 — RAII & exceptions]]. |
| **exception-safe** | Qualifie un code dont le comportement reste correct (au moins garantie de base) même en présence d'une exception. |
| **garantie de base (basic guarantee)** | En cas d'exception, aucune fuite ni violation d'invariant, mais l'état peut avoir changé. |
| **garantie forte (strong guarantee)** | En cas d'exception, l'état du programme reste identique à avant l'opération (tout ou rien). |
| **garantie no-throw** | Niveau de sécurité le plus fort : l'opération ne peut pas lever. Voir [[Exceptions C++ 05 — Garanties de sécurité & bonnes pratiques]]. |
| **`noexcept` (opérateur)** | Teste à la compilation si une expression est garantie sans exception, sans l'exécuter. |
| **`noexcept` (spécificateur)** | Déclare qu'une fonction ne lèvera jamais d'exception ; une violation appelle `std::terminate` immédiatement. Voir [[Exceptions C++ 04 — noexcept]]. |
| **object slicing d'une exception** | Perte de la partie dérivée d'une exception attrapée par valeur au lieu de référence constante — même mécanisme que le slicing vu en héritage. |
| **`std::exception`** | Classe de base polymorphe de toute la hiérarchie d'exceptions standard, avec `what()` virtuel. Voir [[Exceptions C++ 02 — Hiérarchie std::exception]]. |
| **`std::logic_error`** | Famille d'exceptions signalant une erreur détectable avant l'exécution (violation de précondition). |
| **`std::runtime_error`** | Famille d'exceptions signalant une erreur détectable seulement à l'exécution. |
| **`std::terminate`** | Fonction appelée quand une exception n'est attrapée par aucun `catch`, ou s'échappe d'une fonction `noexcept`/d'un destructeur — termine le programme. |
| **`throw`** | Lance une exception, interrompt le flux normal et transfère le contrôle au `catch` correspondant le plus proche. Voir [[Exceptions C++ 01 — try, catch & throw]]. |
| **`throw;`** | Relance, dans un `catch`, l'exception d'origine sans la copier ni perdre son type dynamique. |
| **`what()`** | Méthode virtuelle `noexcept` retournant un message descriptif de l'erreur. |
