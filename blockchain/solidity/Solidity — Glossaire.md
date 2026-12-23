#blockchain #solidity #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **`assert`** | Vérifie un invariant qui ne devrait jamais être faux si le contrat est correct — signale un bug du contrat, pas une entrée invalide. |
| **Calldata** | Zone de données en lecture seule contenant les arguments d'un appel — plus économe que la mémoire pour les paramètres de fonctions `external`. |
| **`constant` / `immutable`** | Qualificatifs d'une variable fixée respectivement à la compilation ou au déploiement — n'occupe pas de slot de storage, économise du gas à chaque lecture. |
| **Erreur personnalisée (`error`)** | Type d'erreur déclaré (`error Nom(params)`), levé par `revert` — moins coûteux en gas qu'un `require` avec message, et peut transporter des valeurs. |
| **Event** | Structure de log déclarée dans un contrat, écrite via `emit` — lisible depuis l'extérieur (frontend, explorateur), jamais depuis un contrat. |
| **`external`** | Visibilité : la fonction n'est appelable que depuis l'extérieur du contrat (hors appel interne direct). |
| **`indexed`** | Qualificatif (jusqu'à 3 par event) rendant un paramètre d'event filtrable efficacement depuis l'extérieur. |
| **Interface** | Déclaration de signatures de fonctions sans implémentation, utilisée pour appeler un contrat dont seul le comportement attendu est connu. |
| **`internal`** | Visibilité : accessible depuis le contrat courant et ses contrats dérivés, jamais depuis l'extérieur. |
| **`msg.sender`** | Adresse ayant directement initié l'appel courant — change à chaque niveau de la chaîne d'appels. |
| **`pragma solidity`** | Directive fixant la ou les versions de compilateur acceptées pour le fichier. |
| **`private`** | Visibilité : accessible uniquement depuis le contrat où la fonction/variable est déclarée, pas même par un contrat dérivé. |
| **`public`** | Visibilité : accessible de partout — de l'extérieur, du contrat lui-même, et de ses contrats dérivés. |
| **`pure`** | Mutabilité : ne lit ni ne modifie le storage. |
| **`require`** | Valide une précondition fournie par l'appelant ; annule toute la transaction si elle est fausse. |
| **`revert`** | Annule la transaction en cours, avec un message ou une erreur personnalisée. |
| **`super`** | Référence à l'implémentation du parent dans la chaîne d'héritage, suivant la linéarisation de Solidity. |
| **Variable d'état** | Variable déclarée au niveau du contrat (hors fonction) — stockée dans le storage, persiste entre les appels. |
| **`view`** | Mutabilité : lit le storage mais ne le modifie pas. |
| **`virtual` / `override`** | Qualificatifs autorisant respectivement la redéfinition d'une fonction par un contrat dérivé, et la redéfinition elle-même. |
