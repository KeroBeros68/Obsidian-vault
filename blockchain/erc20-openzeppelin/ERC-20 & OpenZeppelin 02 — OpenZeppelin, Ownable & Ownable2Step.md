#blockchain #erc20-openzeppelin #openzeppelin

## OpenZeppelin, une bibliothèque de contrats audités

**OpenZeppelin Contracts** est une bibliothèque Solidity de référence : implémentations standard (ERC-20, ERC-721...), modules de contrôle d'accès, protections courantes (reentrancy guard, pause d'urgence...). L'intérêt n'est pas la complexité du code — `Ownable` fait quelques lignes — mais l'**audit** : des milliers de projets ont tourné dessus, les bugs évidents ont été trouvés il y a longtemps. Réécrire sa propre version de ces briques, c'est réintroduire des bugs déjà résolus ailleurs.

```solidity
// npm install @openzeppelin/contracts
import "@openzeppelin/contracts/access/Ownable.sol";

contract MyToken is Ownable {
    constructor(address initialOwner) Ownable(initialOwner) {}
}
```

## `Ownable` — un propriétaire unique

`Ownable` encapsule le pattern vu en [[Solidity 03 — Modifiers & contrôle d'accès]] (un modifier comparant `msg.sender` à une adresse stockée), déjà écrit et audité :

```solidity
abstract contract Ownable {
    address private _owner;

    modifier onlyOwner() {
        require(owner() == msg.sender, "Ownable: caller is not the owner");
        _;
    }

    function owner() public view returns (address) {
        return _owner;
    }

    function transferOwnership(address newOwner) public virtual onlyOwner {
        require(newOwner != address(0), "Ownable: new owner is the zero address");
        _transferOwnership(newOwner);
    }

    function renounceOwnership() public virtual onlyOwner {
        _transferOwnership(address(0));
    }
}
```

Hériter de `Ownable` donne immédiatement le modifier `onlyOwner`, utilisable sur n'importe quelle fonction sensible (`mint`, `pause`, changement de paramètres...).

> [!warning] `renounceOwnership` est irréversible
> Appeler `renounceOwnership()` fixe `_owner` à `address(0)` — aucune adresse ne peut plus jamais passer `onlyOwner`. Toute fonction protégée devient définitivement inaccessible. C'est parfois voulu (prouver qu'un contrat ne sera plus jamais administré), mais c'est une action à sens unique.

## `Ownable2Step` — se protéger d'une faute de frappe

`transferOwnership` seul a un défaut : si `newOwner` est une adresse invalide (faute de frappe, adresse d'un contrat qui ne sait pas recevoir d'appels `onlyOwner`), la propriété est perdue immédiatement et irrémédiablement — personne, pas même l'ancien propriétaire, ne peut l'annuler.

```solidity
import "@openzeppelin/contracts/access/Ownable2Step.sol";

contract MyToken is Ownable2Step {
    constructor(address initialOwner) Ownable(initialOwner) {}
}
```

`Ownable2Step` scinde le transfert en deux étapes :

```solidity
function transferOwnership(address newOwner) public override onlyOwner {
    _pendingOwner = newOwner;          // 1. propose — ne change PAS encore _owner
    emit OwnershipTransferStarted(owner(), newOwner);
}

function acceptOwnership() public {
    require(pendingOwner() == msg.sender, "Ownable2Step: caller is not the new owner");
    _transferOwnership(msg.sender);    // 2. le nouveau propriétaire confirme lui-même
}
```

Tant que `newOwner` n'a pas appelé `acceptOwnership()` depuis sa propre adresse, l'ancien propriétaire reste en place. Une adresse inaccessible (faute de frappe, contrat incompatible) ne peut jamais accepter → le transfert reste bloqué à l'étape 1, sans dégât.

> [!tip] Pourquoi c'est le choix par défaut recommandé
> Le coût d'`Ownable2Step` est une transaction supplémentaire (l'acceptation) ; le bénéfice est l'impossibilité de perdre irréversiblement le contrôle du contrat par simple erreur de saisie. Pour un contrat qui gère des fonds ou des mints, ce compromis est presque toujours favorable.

## Une seule clé reste un point de défaillance unique

`Ownable`/`Ownable2Step` protègent contre les *erreurs de transfert*, pas contre la perte ou le vol de la clé privée du propriétaire : si cette clé unique est compromise, l'attaquant obtient tous les droits `onlyOwner` instantanément. C'est exactement le problème que le pattern multisig adresse, voir [[Multisig & Sécurité — Index des fiches]].

## Prérequis & suite

- [[ERC-20 & OpenZeppelin — Index des fiches]] ← retour à l'index du module
- [[ERC-20 & OpenZeppelin 01 — Le standard ERC-20]] ← prérequis
- [[Solidity 03 — Modifiers & contrôle d'accès]] ← prérequis (le pattern que `Ownable` encapsule)
- [[ERC-20 & OpenZeppelin 03 — Extensions ERC20Capped & ERC20Burnable]] ← suite
- [[Multisig & Sécurité — Index des fiches]] → gestion des clés et alternative à un propriétaire unique — module suivant
