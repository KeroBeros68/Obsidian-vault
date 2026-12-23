#blockchain #solidity #heritage

## Héritage simple

```solidity
contract Ownable {
    address private _owner;

    constructor(address initialOwner) {
        _owner = initialOwner;
    }

    function owner() public view returns (address) {
        return _owner;
    }
}

contract MonToken is Ownable {
    constructor(address initialOwner) Ownable(initialOwner) {}
}
```

`is` déclare l'héritage. Si le parent a un constructeur avec des paramètres, l'enfant doit explicitement lui passer ses arguments — ici `Ownable(initialOwner)` après la liste de paramètres du constructeur de `MonToken`.

## `virtual` et `override`

Une fonction du parent n'est redéfinissable que si elle est marquée `virtual` ; l'enfant doit alors marquer sa version `override` :

```solidity
contract ERC20 {
    function decimals() public view virtual returns (uint8) {
        return 18;                          // ✅ valeur par défaut, redéfinissable
    }
}

contract MonToken is ERC20 {
    function decimals() public view override returns (uint8) {
        return 0;                            // ✅ remplace la valeur par défaut
    }
}
```

> [!warning] Oublier `virtual` empêche toute redéfinition, même légitime
> Sans `virtual` sur la fonction du parent, le compilateur refuse la compilation de tout enfant qui tente de la redéfinir — il faut l'anticiper dès l'écriture du contrat de base, pas seulement au moment où un besoin de redéfinition apparaît.

## Héritage multiple et fonctions partagées

Quand deux parents définissent la **même** fonction, l'enfant doit la redéfinir explicitement et choisir comment combiner les deux comportements :

```solidity
contract MonToken is ERC20, ERC20Capped {
    function _update(address from, address to, uint256 amount)
        internal
        override(ERC20, ERC20Capped)        // ✅ liste explicite des parents concernés
    {
        super._update(from, to, amount);     // délègue à la chaîne d'héritage
    }
}
```

`ERC20` définit `_update` pour exécuter le transfert ; `ERC20Capped` la redéfinit pour en plus vérifier le plafond de supply. Le compilateur ne choisit jamais lui-même lequel des deux garder : dès qu'une fonction existe dans plusieurs chemins d'héritage, l'enfant doit la redéclarer avec `override(Parent1, Parent2, ...)`, même si son corps se contente d'appeler `super`.

> [!tip] `super` suit la linéarisation de l'héritage, pas l'ordre d'écriture
> Avec `contract C is A, B`, l'ordre de résolution de `super` va du plus dérivé au moins dérivé en suivant une linéarisation définie par Solidity (C3 linearization) — un appel à `super._update(...)` dans `ERC20Capped` remonte ensuite vers `ERC20`, pas l'inverse. Dans la pratique, c'est rarement un problème tant que chaque override appelle bien `super`.

## Interfaces

Une interface déclare des signatures de fonctions sans implémentation — elle sert à parler à un contrat dont on ne connaît que le comportement attendu, pas le code :

```solidity
interface IERC20 {
    function transfer(address to, uint256 amount) external returns (bool);
    function balanceOf(address account) external view returns (uint256);
}

function verifierSolde(address token, address compte) public view returns (uint256) {
    return IERC20(token).balanceOf(compte);   // appelle un contrat externe via son interface
}
```

`IERC20(token)` ne déploie rien : c'est un simple "contrat vu à travers ce type" à l'adresse `token` — si ce contrat ne respecte pas réellement l'interface, l'appel échoue à l'exécution, pas à la compilation.

## Prérequis & suite

- [[Solidity — Index des fiches]] ← retour à l'index du module
- [[Solidity 03 — Modifiers & contrôle d'accès]] ← prérequis
- [[Solidity 05 — Erreurs, require, revert & erreurs personnalisées]] ← suite logique
- [[Manques]] → module `blockchain/erc20-openzeppelin` (ERC20, ERC20Capped, ERC20Burnable en détail) — suite logique non encore couverte
