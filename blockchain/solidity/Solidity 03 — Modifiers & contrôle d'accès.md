#blockchain #solidity #modifiers

## Un modifier factorise une précondition

Un **modifier** enveloppe le corps d'une fonction avec du code exécuté avant (et éventuellement après) elle — typiquement une vérification répétée sur plusieurs fonctions, pour éviter de la dupliquer partout.

```solidity
address private _owner;

modifier onlyOwner() {
    require(msg.sender == _owner, "Caller is not the owner");
    _;                                   // le corps de la fonction s'exécute ici
}

function mint(address to, uint256 amount) public onlyOwner {
    // n'est atteint que si require() ci-dessus n'a pas échoué
}
```

Le symbole `_;` marque l'endroit où le corps de la fonction appelante s'insère — tout ce qui précède s'exécute avant le corps, tout ce qui suit s'exécute après.

## `msg.sender` : qui a envoyé l'appel

`msg.sender` est l'adresse qui a directement initié l'appel courant — un EOA si l'appel vient d'une transaction externe, ou un autre contrat s'il appelle celui-ci (voir [[Blockchain Fondamentaux 02 — Smart contracts & comptes]]). C'est la base de tout contrôle d'accès en Solidity : il n'existe pas d'autre mécanisme natif d'authentification.

> [!warning] `msg.sender` change à chaque niveau d'appel
> Si A appelle B, qui appelle C, alors dans C, `msg.sender` vaut **l'adresse de B**, pas celle de A. Pour retrouver l'auteur initial d'une chaîne d'appels, il faut que chaque contrat intermédiaire transmette explicitement cette information — Solidity ne le fait jamais implicitement.

## Empiler plusieurs modifiers

```solidity
function transferOwnership(address newOwner)
    public
    onlyOwner
    validAddress(newOwner)
{
    _owner = newOwner;
}
```

Les modifiers s'exécutent dans l'ordre où ils sont listés, chacun imbriquant le suivant — `onlyOwner` s'exécute, puis `validAddress`, puis enfin le corps de `transferOwnership`.

## Modifier avec paramètre

```solidity
modifier validAddress(address addr) {
    require(addr != address(0), "Zero address not allowed");
    _;
}
```

Un modifier peut recevoir des paramètres comme une fonction ordinaire — ici réutilisé par n'importe quelle fonction qui reçoit une adresse à valider.

## Prérequis & suite

- [[Solidity — Index des fiches]] ← retour à l'index du module
- [[Solidity 02 — Fonctions, visibilité & mutabilité]] ← prérequis
- [[Solidity 04 — Héritage de contrats & interfaces]] ← suite logique
- [[Blockchain Fondamentaux 02 — Smart contracts & comptes]] ← prérequis (EOA vs compte contrat, qui peut appeler quoi)
- [[Manques]] → module `blockchain/erc20-openzeppelin` (Ownable/Ownable2Step comme implémentation standard de ce pattern) — suite logique non encore couverte
