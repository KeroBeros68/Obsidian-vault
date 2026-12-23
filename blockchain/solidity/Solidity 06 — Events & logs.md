#blockchain #solidity #events

## Un event, un canal vers l'extérieur du contrat

Un **event** déclare une structure de log ; `emit` l'écrit dans le reçu de la transaction. Contrairement à une variable d'état, un event n'est **pas lisible depuis un contrat** — il existe uniquement pour être consulté depuis l'extérieur (un frontend, un script d'indexation, Etherscan), à un coût en gas bien inférieur à celui d'une écriture en storage.

```solidity
event Transfer(address indexed from, address indexed to, uint256 amount);

function transfer(address to, uint256 amount) public returns (bool) {
    _balances[msg.sender] -= amount;
    _balances[to] += amount;
    emit Transfer(msg.sender, to, amount);   // écrit APRÈS les modifications de storage
    return true;
}
```

> [!tip] Pourquoi émettre après avoir modifié le storage
> Ce n'est pas une contrainte du compilateur, mais une convention : l'event est censé refléter ce qui vient de se passer. L'émettre avant la modification réelle de l'état crée un décalage trompeur entre ce que l'historique affiche et ce que le contrat a effectivement fait à ce moment-là — sans conséquence sur l'exécution elle-même, mais source de confusion pour tout outil qui se fie aux events.

## Paramètres `indexed`

Jusqu'à **3** paramètres d'un event peuvent être marqués `indexed` — ils deviennent alors filtrables efficacement (un frontend peut demander "tous les `Transfer` où `to` = telle adresse" sans parcourir tout l'historique).

```solidity
event Transfer(address indexed from, address indexed to, uint256 amount);
//              ^^^^^^^                ^^^^^^^              pas indexed — recherchable moins efficacement
```

> [!warning] `indexed` a une limite stricte à 3, event signature comprise
> Un event peut avoir plus de 3 paramètres, mais seuls 3 au maximum peuvent être `indexed` (un 4ᵉ "topic" est réservé à la signature de l'event elle-même). Au-delà, les paramètres supplémentaires restent lisibles dans les données du log, juste pas filtrables directement par le nœud.

## Un event ne remplace jamais une vérification

```solidity
function transfer(address to, uint256 amount) public returns (bool) {
    emit Transfer(msg.sender, to, amount);   // ❌ émis avant toute vérification
    _balances[msg.sender] -= amount;          // peut échouer en dessous (underflow) après coup
}
```

Un event n'a aucun effet sur la logique du contrat — l'émettre ne valide rien et ne protège de rien. S'il est émis puis que la transaction échoue plus loin (`require`, erreur arithmétique...), le rollback de la transaction (voir [[Solidity 05 — Erreurs, require, revert & erreurs personnalisées]]) annule aussi l'event : rien n'apparaît jamais dans l'historique pour une transaction qui échoue.

## Pourquoi c'est la source principale de vérité pour un frontend

Un frontend (ou un explorateur comme Etherscan) ne peut pas lire le storage interne d'un contrat sans connaître exactement sa disposition — mais il peut toujours écouter ses events, qui font partie de son interface publique documentée. Oublier d'émettre un event sur une action importante (un mint, un transfert) ne casse rien côté contrat, mais rend cette action invisible pour tout ce qui en dépend en dehors de la blockchain.

## Prérequis & suite

- [[Solidity — Index des fiches]] ← retour à l'index du module
- [[Solidity 05 — Erreurs, require, revert & erreurs personnalisées]] ← prérequis
- [[Manques]] → module `blockchain/erc20-openzeppelin` (events standard `Transfer`/`Approval` de l'ERC-20) ; module `blockchain/hardhat` (vérifier l'émission d'events dans les tests) — suites logiques non encore couvertes
