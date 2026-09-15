#cpp #héritage #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **héritage** | Mécanisme par lequel une classe (dérivée) réutilise et étend les membres `public`/`protected` d'une autre (base). Voir [[Héritage & Polymorphisme 01 — Héritage simple]]. |
| **relation « est-un » (is-a)** | Relation exprimée par l'héritage public : une classe dérivée est un cas particulier de sa base. |
| **type statique** | Type déclaré d'une variable, pointeur ou référence — fixé à la compilation. |
| **type dynamique** | Type réel de l'objet effectivement pointé/référencé à l'exécution. |
| **liaison statique** | Résolution d'un appel de méthode à la compilation, d'après le type statique — comportement par défaut sans `virtual`. |
| **liaison dynamique** | Résolution d'un appel de méthode à l'exécution, d'après le type dynamique — obtenue avec `virtual`. |
| **masquage de nom (name hiding)** | Une méthode redéfinie dans une classe dérivée cache toutes les surcharges du même nom héritées de la base. Voir [[Héritage & Polymorphisme 02 — Redéfinition & masquage]]. |
| **`virtual`** | Qualifie une méthode pour qu'elle soit résolue par liaison dynamique (polymorphisme). Voir [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]]. |
| **vtable (table virtuelle)** | Tableau de pointeurs vers les implémentations réelles des méthodes virtuelles d'un objet, consulté à l'exécution. |
| **object slicing** | Perte de la partie dérivée d'un objet lors d'une copie par valeur vers un type de base. |
| **fonction virtuelle pure** | Méthode `virtual` déclarée `= 0`, sans implémentation dans la classe qui la déclare. Voir [[Héritage & Polymorphisme 04 — Classes abstraites & interfaces]]. |
| **classe abstraite** | Classe contenant au moins une fonction virtuelle pure ; ne peut pas être instanciée directement. |
| **interface (convention C++)** | Classe abstraite composée uniquement de fonctions virtuelles pures, sans donnée membre — pas un mot-clé du langage, une discipline volontaire. |
| **`override`** | Marque explicite d'intention de redéfinir une méthode virtuelle héritée ; le compilateur vérifie la correspondance de signature. Voir [[Héritage & Polymorphisme 05 — override & final]]. |
| **`final`** | Interdit qu'une méthode soit redéfinie plus loin dans la hiérarchie, ou qu'une classe soit héritée. |
| **destructeur virtuel** | Destructeur `virtual` nécessaire dans toute classe de base destinée au polymorphisme, pour garantir l'appel du bon destructeur dérivé via `delete`. Voir [[Héritage & Polymorphisme 06 — Destructeur virtuel]]. |
| **héritage multiple** | Une classe hérite directement de plusieurs classes de base. Voir [[Héritage & Polymorphisme 07 — Héritage multiple & problème du diamant]]. |
| **problème du diamant** | Duplication ambiguë d'une base commune quand deux bases intermédiaires en héritent séparément. |
| **héritage virtuel** | `public virtual Base` — garantit un unique sous-objet partagé de `Base`, résolvant le problème du diamant. |
| **mixin** | Classe de base conçue pour être combinée par héritage multiple avec d'autres, sans hiérarchie ni base commune. |
| **upcasting** | Conversion implicite d'un pointeur/référence de type dérivé vers son type de base — toujours sûre. |
| **downcasting** | Conversion d'un pointeur/référence de type base vers un type dérivé — jamais implicite, nécessite un cast explicite. Voir [[Héritage & Polymorphisme 08 — Downcasting & dynamic_cast]]. |
| **`dynamic_cast`** | Downcasting vérifié à l'exécution via RTTI ; renvoie `nullptr` (pointeur) ou lève `std::bad_cast` (référence) si invalide. |
| **RTTI (Run-Time Type Information)** | Informations sur le type dynamique d'un objet, conservées à l'exécution pour les types polymorphes ; support de `dynamic_cast` et `typeid`. |
| **`typeid`** | Opérateur retournant des informations sur le type (statique ou dynamique selon le contexte) d'une expression. |
