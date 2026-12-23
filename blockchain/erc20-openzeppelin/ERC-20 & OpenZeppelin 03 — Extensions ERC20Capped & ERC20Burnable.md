#blockchain #erc20-openzeppelin #extensions

## Le contrat `ERC20` de base, et le point d'entrée commun `_update`

L'implémentation `ERC20` d'OpenZeppelin centralise tout mouvement de solde (mint, burn, transfert) dans une seule fonction interne, `_update` :

```solidity
function _update(address from, address to, uint256 value) internal virtual {
    if (from == address(0)) {
        _totalSupply += value;          // mint : pas d'expéditeur
    } else {
        _balances[from] -= value;
    }
    if (to == address(0)) {
        _totalSupply -= value;          // burn : pas de destinataire
    } else {
        _balances[to] += value;
    }
    emit Transfer(from, to, value);
}
```

`mint` et `burn` ne sont que des appels à `_update` avec `from` ou `to` à `address(0)`. C'est précisément ce point de passage unique que les extensions ci-dessous interceptent en le surchargeant — le même mécanisme `virtual`/`override` vu en [[Solidity 04 — Héritage de contrats & interfaces]].

## `ERC20Capped` — plafonner l'offre totale

```solidity
import "@openzeppelin/contracts/token/ERC20/extensions/ERC20Capped.sol";

contract MyToken is ERC20, ERC20Capped {
    constructor(uint256 cap) ERC20("MyToken", "MTK") ERC20Capped(cap) {}

    function _update(address from, address to, uint256 value)
        internal
        override(ERC20, ERC20Capped)
    {
        super._update(from, to, value);
    }
}
```

`ERC20Capped` surcharge `_update` pour vérifier, uniquement lors d'un mint (`from == address(0)`), que `totalSupply() + value` ne dépasse pas le `cap` fixé au déploiement :

```solidity
function _update(address from, address to, uint256 value) internal virtual override {
    super._update(from, to, value);
    if (from == address(0)) {
        uint256 maxSupply = cap();
        uint256 supply = totalSupply();
        require(supply <= maxSupply, "ERC20Capped: cap exceeded");
    }
}
```

> [!tip] Pourquoi `override(ERC20, ERC20Capped)` et un seul `_update` dans `MyToken`
> `MyToken` hérite de deux contrats qui définissent chacun `_update`. Comme en [[Solidity 04 — Héritage de contrats & interfaces]], il faut une fonction unique qui déclare explicitement résoudre les deux, et `super._update(...)` qui remonte la chaîne C3 (ici `ERC20Capped._update` → `ERC20._update`) plutôt qu'un seul des deux parents directement.

## `ERC20Burnable` — détruire des tokens

```solidity
import "@openzeppelin/contracts/token/ERC20/extensions/ERC20Burnable.sol";

contract MyToken is ERC20, ERC20Burnable {
    function burn(uint256 amount) public virtual {
        _burn(msg.sender, amount);                    // détruit ses propres tokens
    }

    function burnFrom(address account, uint256 amount) public virtual {
        _spendAllowance(account, msg.sender, amount);  // consomme l'allowance...
        _burn(account, amount);                        // ...puis détruit
    }
}
```

`burn` ne concerne que l'appelant lui-même. `burnFrom` permet à un tiers autorisé (via `approve`, voir [[ERC-20 & OpenZeppelin 01 — Le standard ERC-20]]) de détruire des tokens au nom d'un autre compte — l'allowance est décrémentée exactement comme dans `transferFrom`, pour qu'un burn ne contourne pas la limite déjà consentie.

> [!warning] Un burn est un mint inversé, pas une simple suppression de ligne
> `_burn` appelle `_update(account, address(0), amount)` : il passe par le même chemin que `_update`, donc par la vérification de cap si `ERC20Capped` est aussi hérité. Un cap ne limite que l'offre en circulation à un instant donné — brûler des tokens libère de la marge sous le cap pour de futurs mints, le cap n'est pas un plafond cumulatif sur toute l'histoire du supply.

## Prérequis & suite

- [[ERC-20 & OpenZeppelin — Index des fiches]] ← retour à l'index du module
- [[ERC-20 & OpenZeppelin 02 — OpenZeppelin, Ownable & Ownable2Step]] ← prérequis
- [[Solidity 04 — Héritage de contrats & interfaces]] ← prérequis (`virtual`/`override`, héritage multiple)
- [[ERC-20 & OpenZeppelin 04 — Mint, burn & cap, concevoir un token]] ← suite
