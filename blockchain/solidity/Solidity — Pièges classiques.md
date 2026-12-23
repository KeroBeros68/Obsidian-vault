#blockchain #solidity #pièges #erreurs #debugging

## 🪤 Piège 1 — Oublier `payable` sur une fonction censée recevoir de l'ETH

```solidity
function deposit() public {
    // ❌ sans payable, tout envoi d'ETH avec l'appel fait échouer la transaction
}

function deposit() public payable {
    // ✅ msg.value accessible, l'ETH est bien reçu
}
```

> [!warning] Symptôme
> La transaction échoue systématiquement dès qu'elle tente d'envoyer de l'ETH, sans message d'erreur explicite venant du code lui-même — le rejet vient du compilateur/de l'EVM, pas d'un `require`.

---

## 🪤 Piège 2 — Oublier `virtual` sur une fonction destinée à être redéfinie

```solidity
contract Base {
    function decimals() public view returns (uint8) { return 18; }   // ❌ pas virtual
}

contract Enfant is Base {
    function decimals() public view override returns (uint8) { return 0; }   // erreur de compilation
}
```

Sans `virtual` sur la version du parent, aucun enfant ne peut la redéfinir — l'anticiper dès l'écriture du contrat de base.

---

## 🪤 Piège 3 — Héritage multiple d'une fonction partagée, sans redéclaration explicite

```solidity
contract MonToken is ERC20, ERC20Capped {
    // ❌ _update existe dans les deux parents — erreur de compilation sans redéclaration
}

contract MonToken is ERC20, ERC20Capped {
    function _update(address from, address to, uint256 amount)
        internal override(ERC20, ERC20Capped)
    {
        super._update(from, to, amount);   // ✅
    }
}
```

Dès qu'une fonction existe dans plusieurs chemins d'héritage, l'enfant doit la redéclarer avec `override(Parent1, Parent2, ...)`, même pour simplement déléguer à `super`.

---

## 🪤 Piège 4 — Confondre `require` et `assert`

```solidity
function transfer(address to, uint256 amount) public {
    assert(to != address(0));   // ❌ assert pour une entrée utilisateur normale
}

function transfer(address to, uint256 amount) public {
    require(to != address(0), "Transfer to zero address");   // ✅
}
```

`assert` communique "ceci ne devrait jamais arriver" (bug interne) ; une adresse nulle fournie par l'appelant est une entrée invalide normale, pas un bug du contrat — c'est un cas pour `require`.

---

## 🪤 Piège 5 — Émettre un event avant la modification réelle du storage

```solidity
function transfer(address to, uint256 amount) public {
    emit Transfer(msg.sender, to, amount);   // ❌ émis avant toute modification
    _balances[msg.sender] -= amount;
    _balances[to] += amount;
}
```

Sans conséquence sur l'exécution (un event n'a aucun effet), mais trompeur pour tout outil externe qui lit l'historique : l'event est censé refléter ce qui vient de se passer, pas ce qui va se passer.

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| ETH rejeté sans `payable` | Ajouter `payable` à toute fonction censée en recevoir |
| `virtual` oublié | L'anticiper dès le contrat de base, pas seulement au moment du besoin |
| Fonction partagée en héritage multiple | Toujours redéclarer avec `override(Parent1, Parent2, ...)` |
| `assert` sur une entrée utilisateur | `require` pour l'appelant, `assert` pour un invariant interne |
| Event émis avant l'effet réel | Toujours `emit` après la modification de storage correspondante |
