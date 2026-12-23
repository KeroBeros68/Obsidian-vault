#blockchain #erc20-openzeppelin #conception

## Deux archétypes de token

**Offre fixe** : tout le supply est créé une fois, au déploiement, dans le constructeur — aucune fonction de mint n'existe ensuite.

```solidity
contract FixedToken is ERC20 {
    constructor(uint256 initialSupply) ERC20("FixedToken", "FXD") {
        _mint(msg.sender, initialSupply);
    }
}
```

**Offre évolutive** : une fonction `mint` reste accessible après déploiement, protégée par un contrôle d'accès.

```solidity
contract MintableToken is ERC20, Ownable {
    constructor() ERC20("MintableToken", "MTB") Ownable(msg.sender) {}

    function mint(address to, uint256 amount) public onlyOwner {
        _mint(to, amount);
    }
}
```

Le choix n'est pas technique mais économique : un token représentant une quantité fixe (un airdrop, une allocation déjà décidée) est à offre fixe ; un token récompensant une activité continue (minage, staking, récompenses de jeu) a besoin d'une offre évolutive.

## Pourquoi plafonner même un token mintable

> [!warning] `onlyOwner` protège contre qui peut mint, pas contre combien
> Sans `ERC20Capped`, un propriétaire légitime (ou une clé de propriétaire compromise, voir [[ERC-20 & OpenZeppelin 02 — OpenZeppelin, Ownable & Ownable2Step]]) peut appeler `mint` autant de fois que souhaité, diluant instantanément tous les détenteurs existants. Un cap fixé au déploiement et immuable est une garantie *lisible par n'importe qui avant d'investir*, indépendante de la confiance accordée au propriétaire.

```solidity
contract GovernedToken is ERC20, ERC20Capped, ERC20Burnable, Ownable2Step {
    constructor(uint256 cap, address initialOwner)
        ERC20("GovernedToken", "GOV")
        ERC20Capped(cap)
        Ownable(initialOwner)
    {}

    function mint(address to, uint256 amount) public onlyOwner {
        _mint(to, amount);
    }

    function _update(address from, address to, uint256 value)
        internal
        override(ERC20, ERC20Capped)
    {
        super._update(from, to, value);
    }
}
```

Ce contrat combine les trois fiches précédentes du module : le standard de base ([[ERC-20 & OpenZeppelin 01 — Le standard ERC-20]]), un contrôle d'accès à deux étapes ([[ERC-20 & OpenZeppelin 02 — OpenZeppelin, Ownable & Ownable2Step]]) et deux extensions nécessitant la même résolution d'héritage multiple sur `_update` ([[ERC-20 & OpenZeppelin 03 — Extensions ERC20Capped & ERC20Burnable]]).

## Décisions à figer avant déploiement

| Décision | Modifiable après déploiement ? |
|---|---|
| `name` / `symbol` | Non — fixés au constructeur |
| `decimals` | Non — généralement codé en dur (`pure`) |
| `cap` (si `ERC20Capped`) | Non — immuable par construction |
| Qui peut `mint` | Oui, via `transferOwnership`/`acceptOwnership` |
| `burn` activé | Non — dépend de l'héritage, fixé au code, pas au déploiement |

La colonne de droite est la vraie question de conception : tout ce qui est "non" doit être décidé et vérifié *avant* le déploiement, puisqu'un contrat déployé est immuable (voir [[Multisig & Sécurité — Index des fiches]] pour les limites que cela impose plus largement).

> [!tip] Tester le scénario "cap atteint" avant de déployer
> Un cap mal dimensionné (trop bas par rapport au besoin réel) immobilise le projet sans recours — aucune fonction ne permet de l'augmenter a posteriori. Simuler la séquence complète de mints prévue en environnement de test (voir [[Hardhat — Index des fiches]]) avant tout déploiement sur un réseau réel fait partie du même réflexe que vérifier un `require` : mieux vaut un échec de test local qu'un cap bloquant en production.

## Prérequis & suite

- [[ERC-20 & OpenZeppelin — Index des fiches]] ← retour à l'index du module
- [[ERC-20 & OpenZeppelin 03 — Extensions ERC20Capped & ERC20Burnable]] ← prérequis
- [[Multisig & Sécurité — Index des fiches]] → gestion des clés, limites d'un contrat immuable — module suivant
- [[Hardhat — Index des fiches]] → tester un scénario de mint/cap avant déploiement — suite logique
