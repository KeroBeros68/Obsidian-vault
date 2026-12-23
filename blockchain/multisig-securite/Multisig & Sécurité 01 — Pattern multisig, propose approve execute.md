#blockchain #multisig-securite #pattern

## Le problème qu'un multisig résout

`Ownable` (voir [[ERC-20 & OpenZeppelin 02 — OpenZeppelin, Ownable & Ownable2Step]]) protège contre un *transfert accidentel* de propriété, mais une seule clé privée reste nécessaire et suffisante pour exécuter n'importe quelle action `onlyOwner`. Si cette clé est volée, perdue, ou si son détenteur agit seul de mauvaise foi, rien ne l'arrête. Un **multisig** remplace ce point de défaillance unique par un collège de propriétaires : une action n'est exécutée que si un nombre minimal d'entre eux (un *seuil*) l'approuve.

## Trois actions, trois fonctions

Le pattern se découpe systématiquement en trois étapes, chacune une transaction séparée :

1. **`propose`** — un owner soumet une action (par exemple : appeler telle fonction, avec tels paramètres).
2. **`approve`** — chaque owner, y compris le proposant, approuve explicitement cette proposition précise.
3. **`execute`** — une fois le seuil d'approbations atteint, n'importe qui (ou l'un des owners) déclenche l'exécution réelle.

```solidity
contract Multisig {
    address[] public owners;
    uint256 public threshold;

    struct Transaction {
        address target;
        bytes data;
        bool executed;
        uint256 approvalCount;
    }

    Transaction[] public transactions;
    mapping(uint256 => mapping(address => bool)) public approvals;

    modifier onlyOwner() {
        require(isOwner(msg.sender), "Multisig: not an owner");
        _;
    }

    function isOwner(address account) public view returns (bool) {
        for (uint256 i = 0; i < owners.length; i++) {
            if (owners[i] == account) return true;
        }
        return false;
    }
}
```

## `propose` — enregistrer l'intention

```solidity
function propose(address target, bytes calldata data) external onlyOwner returns (uint256) {
    transactions.push(Transaction({
        target: target,
        data: data,
        executed: false,
        approvalCount: 0
    }));
    return transactions.length - 1;
}
```

`data` est l'appel encodé (nom de fonction + arguments) que l'exécution effectuera plus tard sur `target` — proposer, c'est figer *quoi* exécuter, pas encore l'exécuter.

## `approve` — chaque owner vote une fois par proposition

```solidity
function approve(uint256 txId) external onlyOwner {
    require(!transactions[txId].executed, "Multisig: already executed");
    require(!approvals[txId][msg.sender], "Multisig: already approved");

    approvals[txId][msg.sender] = true;
    transactions[txId].approvalCount++;
}
```

> [!warning] Une approbation ne peut pas être retirée dans cette version minimale
> Rien n'empêche un owner d'approuver une proposition qu'il regrette ensuite — ici, il n'existe pas de fonction `revoke`. Un multisig de production ajoute systématiquement cette possibilité ; l'omettre est volontaire dans cette fiche pour isoler le mécanisme de base.

## `execute` — déclencher l'action une fois le seuil atteint

```solidity
function execute(uint256 txId) external {
    Transaction storage txn = transactions[txId];
    require(!txn.executed, "Multisig: already executed");
    require(txn.approvalCount >= threshold, "Multisig: threshold not reached");

    txn.executed = true;   // ✅ marqué AVANT l'appel externe
    (bool success, ) = txn.target.call(txn.data);
    require(success, "Multisig: execution failed");
}
```

> [!tip] Pourquoi `txn.executed = true` avant l'appel externe, pas après
> `target.call(...)` cède le contrôle à un contrat externe pendant son exécution. Marquer `executed` avant cet appel plutôt qu'après empêche une seconde exécution de la même proposition pendant que la première est encore en cours — le détail complet de cette classe de problème (reentrancy) fait l'objet de [[Multisig & Sécurité 02 — Reentrancy & checks-effects-interactions]].

## Seuil et nombre d'owners : un compromis, pas une formule

Un seuil de 2 sur 3 owners tolère la perte d'une clé sans bloquer le contrat, mais nécessite la collusion ou la compromission de 2 clés pour un abus. Un seuil de 3 sur 3 est plus résistant à la collusion mais s'arrête totalement si une seule clé devient inaccessible. Il n'y a pas de seuil universellement correct — c'est un arbitrage entre tolérance à la perte d'une clé et résistance à la collusion, à décider selon le contexte (voir [[Multisig & Sécurité 03 — Gestion des clés, perte, vol & migration de propriétaire]]).

## Prérequis & suite

- [[Multisig & Sécurité — Index des fiches]] ← retour à l'index du module
- [[ERC-20 & OpenZeppelin 02 — OpenZeppelin, Ownable & Ownable2Step]] ← prérequis (le point de défaillance unique qu'un multisig corrige)
- [[Solidity 03 — Modifiers & contrôle d'accès]] ← prérequis
- [[Multisig & Sécurité 02 — Reentrancy & checks-effects-interactions]] ← suite
