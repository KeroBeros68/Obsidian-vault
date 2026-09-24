#cpp #mémoire #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **bloc de contrôle** | Structure interne d'un `shared_ptr` contenant le compteur de références et d'autres métadonnées. |
| **compteur de références (use_count)** | Nombre de `shared_ptr` possédant actuellement le même objet. |
| **constructeur de déplacement** | `NomClasse(NomClasse&&)` — vole les ressources de l'objet source au lieu de les copier. Voir [[Mémoire moderne C++ 07 — Constructeur & affectation par déplacement]]. |
| **cycle de références** | Deux (ou plus) `shared_ptr` se possédant mutuellement, empêchant leur compteur de descendre à zéro — fuite mémoire. |
| **déroulement de pile (stack unwinding)** | Destruction automatique des objets locaux, dans l'ordre inverse de construction, lorsqu'une exception traverse leur portée — mécanisme qui rend RAII fiable. |
| **double free / double delete** | Libérer deux fois la même mémoire — comportement indéterminé. |
| **état moved-from** | État valide mais non spécifié d'un objet après qu'il a été déplacé — utilisable seulement pour être réassigné ou détruit. |
| **`expired()`** | Méthode de `weak_ptr` indiquant si l'objet observé a déjà été détruit. |
| **`lock()`** | Méthode de `weak_ptr` renvoyant un `shared_ptr` valide (ou vide) pour un accès sûr et temporaire. |
| **lvalue** | Expression désignant un emplacement mémoire persistant et nommé (une variable). |
| **`make_unique` / `make_shared`** | Fonctions recommandées pour créer un smart pointer, préférables à `new` direct. |
| **move semantics** | Ensemble des mécanismes permettant de transférer les ressources d'un objet temporaire (ou explicitement "déplacé") plutôt que de les copier. |
| **opérateur d'affectation par déplacement** | `operator=(NomClasse&&)` — équivalent du constructeur de déplacement pour un objet déjà existant. |
| **pointeur pendouillant (dangling pointer)** | Pointeur qui référence une mémoire déjà libérée. |
| **RAII** | *Resource Acquisition Is Initialization* — lier la durée de vie d'une ressource à celle d'un objet (acquise au constructeur, libérée au destructeur). Voir [[Mémoire moderne C++ 01 — RAII]]. |
| **référence rvalue (`T&&`)** | Type de référence introduit en C++11, se liant spécifiquement aux rvalues — base du move semantics. Voir [[Mémoire moderne C++ 06 — Références rvalue & std::move]]. |
| **Rule of Five** | Extension de la Rule of Three (voir [[POO C++ — Glossaire]]) avec le constructeur et l'opérateur d'affectation par déplacement. |
| **Rule of Zero** | Principe consistant à ne définir aucun des cinq membres spéciaux, en composant uniquement avec des membres déjà RAII (`std::string`, `std::vector`, smart pointers), qui génèrent une copie/un déplacement corrects implicitement. |
| **rvalue** | Expression temporaire, sans nom, qui disparaît à la fin de l'instruction. |
| **`std::bad_alloc`** | Exception levée par `new` quand l'allocation échoue, contrairement à `malloc` qui renvoie `NULL`. |
| **`std::move`** | Cast convertissant une lvalue en référence rvalue, pour rendre éligible une surcharge de déplacement — ne déplace rien lui-même. |
| **`std::shared_ptr`** | Smart pointer à propriété partagée par comptage de références ; l'objet est libéré quand le dernier `shared_ptr` le possédant est détruit. Voir [[Mémoire moderne C++ 04 — std::shared_ptr]]. |
| **`std::unique_ptr`** | Smart pointer à propriété exclusive, non copiable, transférable uniquement par déplacement. Voir [[Mémoire moderne C++ 03 — std::unique_ptr]]. |
| **`std::weak_ptr`** | Référence non possessive vers un objet géré par `shared_ptr`, n'incrémentant pas le compteur ; sert à casser les cycles. Voir [[Mémoire moderne C++ 05 — std::weak_ptr]]. |
