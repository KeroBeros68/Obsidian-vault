#blockchain #multisig-securite #immuabilite

## Une fois déployé, le code ne change plus

Le bytecode d'un contrat déployé est fixé à l'adresse où il réside — il n'existe pas de mécanisme natif pour corriger une fonction buggée après coup. Un bug découvert après déploiement ne se "patche" pas : soit il était anticipé par un mécanisme construit *avant* le déploiement (voir plus bas), soit il ne reste que des options lourdes (migration complète, ou perte si le bug est exploité avant toute réaction possible).

> [!warning] Cette fiche ferme la boucle ouverte par les fiches précédentes
> [[ERC-20 & OpenZeppelin 04 — Mint, burn & cap, concevoir un token]] listait déjà `cap`, `decimals`, `burn` activé ou non comme des décisions figées au déploiement. Le pattern multisig ([[Multisig & Sécurité 01 — Pattern multisig, propose approve execute]]) peut changer *qui* contrôle un contrat, mais ne peut pas changer *ce que le code fait* — l'immuabilité du bytecode s'applique même à un contrat parfaitement administré.

## Le seul levier construit avant déploiement : un mécanisme de pause

Impossible de modifier la logique après coup, mais possible d'anticiper un interrupteur d'urgence qui, lui, est prévu dès le code initial :

```solidity
import "@openzeppelin/contracts/utils/Pausable.sol";

contract MyToken is ERC20, Pausable, Ownable {
    function pause() external onlyOwner {
        _pause();
    }

    function unpause() external onlyOwner {
        _unpause();
    }

    function transfer(address to, uint256 amount)
        public
        override
        whenNotPaused
        returns (bool)
    {
        return super.transfer(to, amount);
    }
}
```

`whenNotPaused` fait échouer tout appel tant que `pause()` a été activé — cela ne corrige rien, mais arrête la casse (un exploit en cours, un comportement inattendu détecté) le temps de décider d'une suite. C'est une protection "tout ou rien" : elle immobilise aussi les utilisateurs légitimes, à utiliser uniquement pour un incident avéré.

> [!tip] Encore une décision à figer avant déploiement
> `Pausable` doit être hérité et branché sur les bonnes fonctions *avant* le déploiement — on ne peut pas ajouter cette protection à un contrat déjà en production. C'est un corollaire direct du constat de cette fiche : les mécanismes de defense anticipée sont les seuls qui comptent.

## La migration : l'alternative à "corriger sur place"

Sans mécanisme d'upgrade, la réponse à un bug critique découvert en production est en général de déployer un nouveau contrat corrigé et d'inciter les utilisateurs à y migrer (reconstituer leurs soldes via une fonction de migration dédiée, ou simplement cesser d'utiliser l'ancien). C'est coûteux (nouvelle adresse, nouvelle confiance à regagner, parfois une fonction de "burn sur l'ancien / mint sur le nouveau" à faire approuver) mais explicite : chaque utilisateur sait sur quel contrat il interagit, sans ambiguïté sur la version du code exécutée.

## Les proxies existent, mais restent hors périmètre ici

Il existe des patterns (proxies upgradeables, type UUPS ou Transparent Proxy) qui séparent l'adresse publique d'un contrat de son implémentation réelle, permettant de faire pointer cette adresse vers un nouveau code sans migration des utilisateurs. Ces patterns déplacent le problème plutôt qu'ils ne le suppriment : qui peut déclencher une mise à niveau devient lui-même une question de contrôle d'accès aussi sensible que tout ce qui précède dans ce module — et ils introduisent leur propre classe de pièges (collision de slots de storage entre versions, notamment). Volontairement non couverts dans ce module ; voir [[Manques]].

## Prérequis & suite

- [[Multisig & Sécurité — Index des fiches]] ← retour à l'index du module
- [[Multisig & Sécurité 03 — Gestion des clés, perte, vol & migration de propriétaire]] ← prérequis
- [[ERC-20 & OpenZeppelin 04 — Mint, burn & cap, concevoir un token]] ← prérequis (décisions figées au déploiement)
- [[Hardhat — Index des fiches]] → tester exhaustivement avant un déploiement qu'on ne pourra plus corriger — module suivant
