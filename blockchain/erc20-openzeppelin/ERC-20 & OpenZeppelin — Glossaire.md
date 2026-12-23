#blockchain #erc20-openzeppelin #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **`_update`** | Point de passage interne unique d'`ERC20` pour tout mouvement de solde (mint, burn, transfert) — surchargé par les extensions (`ERC20Capped`, etc.). |
| **Allowance** | Montant qu'un `owner` autorise un `spender` à dépenser en son nom, via `approve` — stocké dans `_allowances[owner][spender]`. |
| **`approve`** | Fonction ERC-20 fixant (et non additionnant) l'allowance d'un spender pour l'appelant. |
| **Cap (`ERC20Capped`)** | Plafond immuable sur `totalSupply`, vérifié à chaque mint via un `_update` surchargé. |
| **Décimales (`decimals`)** | Nombre de chiffres simulant une partie fractionnaire — la valeur réelle en storage reste un entier ; l'affichage avec virgule est géré côté wallet/frontend. |
| **ERC-20** | Standard (interface) définissant les fonctions et events qu'un token fongible doit exposer. |
| **`ERC20Burnable`** | Extension OpenZeppelin ajoutant `burn`/`burnFrom`, détruisant des tokens via `_update(account, address(0), amount)`. |
| **`ERC20Capped`** | Extension OpenZeppelin plafonnant `totalSupply` en surchargeant `_update` lors des mints. |
| **Offre évolutive** | Token dont une fonction de mint reste accessible après déploiement, typiquement protégée par un contrôle d'accès. |
| **Offre fixe** | Token dont tout le supply est créé une fois au déploiement, sans fonction de mint ultérieure. |
| **OpenZeppelin** | Bibliothèque Solidity de contrats standard et audités (ERC-20, contrôle d'accès, protections courantes). |
| **`Ownable`** | Module OpenZeppelin encapsulant un propriétaire unique et le modifier `onlyOwner`. |
| **`Ownable2Step`** | Variante d'`Ownable` scindant `transferOwnership` en proposition puis `acceptOwnership`, pour éviter un transfert irréversible vers une adresse invalide. |
| **`renounceOwnership`** | Fixe le propriétaire à `address(0)` — action irréversible, désactive définitivement tout accès `onlyOwner`. |
| **`transferFrom`** | Fonction ERC-20 déplaçant des tokens au nom d'un `owner`, appelée par le `spender` autorisé, décrémente l'allowance. |
