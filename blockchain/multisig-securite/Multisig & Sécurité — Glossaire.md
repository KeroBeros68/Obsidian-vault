#blockchain #multisig-securite #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **Checks-effects-interactions** | Ordre de code à respecter dans toute fonction qui modifie l'état et appelle l'extérieur : vérifications, puis modifications d'état, puis appel externe — empêche un rappel reentrant de lire un état incohérent. |
| **Clé compromise (volée)** | Clé privée dérobée — l'attaquant obtient instantanément tous les droits associés, sans action supplémentaire. |
| **Clé perdue** | Clé privée inaccessible (sauvegarde perdue) — aucun recours, les droits associés deviennent inaccessibles à tous, y compris au propriétaire légitime. |
| **Contrat immuable** | Contrat dont le bytecode déployé ne peut plus être modifié — tout correctif doit avoir été anticipé avant déploiement, ou passer par une migration. |
| **Migration (contrat)** | Déploiement d'un nouveau contrat corrigé, avec incitation des utilisateurs à y transférer leur activité — alternative à un mécanisme d'upgrade. |
| **Multisig** | Pattern remplaçant un propriétaire unique par un collège d'owners, où une action requiert l'approbation d'un seuil minimal d'entre eux. |
| **`Pausable`** | Module OpenZeppelin ajoutant un interrupteur d'urgence (`pause`/`unpause`) bloquant les fonctions marquées `whenNotPaused` — à prévoir avant déploiement. |
| **`propose` / `approve` / `execute`** | Les trois étapes du pattern multisig : soumettre une action, la faire approuver par les owners, puis l'exécuter une fois le seuil atteint. |
| **Proxy (upgradeable)** | Pattern séparant l'adresse publique d'un contrat de son implémentation, permettant de changer le code sans migrer les utilisateurs — hors périmètre de ce module. |
| **Reentrancy** | Classe d'attaque où un contrat rappelé pendant un appel externe exploite un état pas encore mis à jour pour répéter une action au-delà de ce qu'elle devrait permettre. |
| **`ReentrancyGuard`** | Module OpenZeppelin fournissant le modifier `nonReentrant`, verrouillant une fonction pendant son exécution — complément, pas remplacement, de checks-effects-interactions. |
| **Seuil (threshold)** | Nombre minimal d'approbations requis, parmi les owners d'un multisig, pour qu'une proposition soit exécutable. |
