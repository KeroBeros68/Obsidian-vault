#blockchain #multisig-securite #reentrancy

## L'attaque : rappeler le contrat avant qu'il ait fini de se mettre à jour

```solidity
// ❌ vulnérable
contract Vault {
    mapping(address => uint256) public balances;

    function withdraw(uint256 amount) external {
        require(balances[msg.sender] >= amount, "Vault: solde insuffisant");

        (bool success, ) = msg.sender.call{value: amount}("");   // 1. envoi d'abord
        require(success, "Vault: envoi echoue");

        balances[msg.sender] -= amount;                           // 2. mise a jour ensuite
    }
}
```

`msg.sender.call{value: amount}("")` transfère de l'ETH à une adresse qui peut être un **contrat** — et un contrat qui reçoit de l'ETH exécute automatiquement sa fonction `receive()`. Si cette fonction rappelle `withdraw` avant que l'étape 2 ait eu lieu, `balances[msg.sender]` est encore à son ancienne valeur : le retrait est accepté à nouveau, et à nouveau, jusqu'à vider le contrat.

```solidity
// contrat attaquant
contract Attacker {
    Vault public vault;
    constructor(Vault _vault) { vault = _vault; }

    receive() external payable {
        if (address(vault).balance >= 1 ether) {
            vault.withdraw(1 ether);   // rappelle AVANT que balances[] soit décrémenté
        }
    }

    function attack() external payable {
        vault.withdraw(1 ether);   // déclenche la première chute de dominos
    }
}
```

> [!warning] Symptôme
> Le solde du contrat `Vault` s'effondre en une seule transaction externe, bien au-delà de ce que `balances[attaquant]` devrait permettre — aucune erreur n'est levée, chaque appel individuel de `withdraw` est parfaitement valide pris isolément.

## Le correctif : checks-effects-interactions

La règle : dans une fonction qui change l'état **et** appelle l'extérieur, toujours ordonner le code en trois blocs, dans cet ordre strict.

```solidity
// ✅ corrigé
function withdraw(uint256 amount) external {
    require(balances[msg.sender] >= amount, "Vault: solde insuffisant");   // 1. checks

    balances[msg.sender] -= amount;                                        // 2. effects

    (bool success, ) = msg.sender.call{value: amount}("");                 // 3. interactions
    require(success, "Vault: envoi echoue");
}
```

Quand l'appel externe (étape 3) rend la main à un éventuel contrat malveillant, `balances[msg.sender]` a déjà été décrémenté — un rappel à `withdraw` échoue immédiatement au `require` de l'étape 1, comme n'importe quel retrait en trop.

> [!tip] C'est exactement ce que fait déjà `execute` dans le pattern multisig
> [[Multisig & Sécurité 01 — Pattern multisig, propose approve execute]] marque `txn.executed = true` (effect) **avant** `target.call(txn.data)` (interaction) — c'est la même règle appliquée à l'exécution d'une proposition plutôt qu'à un retrait de fonds.

## `ReentrancyGuard` — une deuxième ligne de défense

OpenZeppelin fournit un modifier qui verrouille explicitement une fonction pendant son exécution, indépendamment de l'ordre du code à l'intérieur :

```solidity
import "@openzeppelin/contracts/utils/ReentrancyGuard.sol";

contract Vault is ReentrancyGuard {
    function withdraw(uint256 amount) external nonReentrant {
        // ...
    }
}
```

```solidity
// simplifié — implémentation réelle dans ReentrancyGuard.sol
uint256 private _status;

modifier nonReentrant() {
    require(_status != 2, "ReentrancyGuard: reentrant call");
    _status = 2;
    _;
    _status = 1;
}
```

Un appel rentrant pendant qu'`_status` vaut déjà 2 échoue immédiatement, quel que soit l'ordre interne de la fonction.

> [!warning] `nonReentrant` ne dispense pas d'appliquer checks-effects-interactions
> Les deux protections ne se recouvrent pas entièrement : `nonReentrant` bloque un rappel *de la même fonction*, mais pas un rappel vers une *autre* fonction du même contrat qui lirait un état encore incohérent. Checks-effects-interactions protège la cohérence de l'état lui-même ; `nonReentrant` est une protection complémentaire, pas un remplacement.

## Prérequis & suite

- [[Multisig & Sécurité — Index des fiches]] ← retour à l'index du module
- [[Multisig & Sécurité 01 — Pattern multisig, propose approve execute]] ← prérequis
- [[Multisig & Sécurité 03 — Gestion des clés, perte, vol & migration de propriétaire]] ← suite
