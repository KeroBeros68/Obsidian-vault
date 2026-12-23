#blockchain #erc20-openzeppelin #standard

## Un standard, pas une implémentation

**ERC-20** (Ethereum Request for Comments 20) est une interface : un ensemble de fonctions et d'events qu'un contrat de token doit exposer pour être reconnu comme un token fongible par les wallets, les exchanges et les autres contrats. Rien n'empêche d'écrire ces fonctions à la main — c'est ce que fait tout token ERC-20, y compris ceux construits sur OpenZeppelin (voir [[ERC-20 & OpenZeppelin 02 — OpenZeppelin, Ownable & Ownable2Step]]).

```solidity
interface IERC20 {
    function totalSupply() external view returns (uint256);
    function balanceOf(address account) external view returns (uint256);
    function transfer(address to, uint256 amount) external returns (bool);
    function allowance(address owner, address spender) external view returns (uint256);
    function approve(address spender, uint256 amount) external returns (bool);
    function transferFrom(address from, address to, uint256 amount) external returns (bool);

    event Transfer(address indexed from, address indexed to, uint256 value);
    event Approval(address indexed owner, address indexed spender, uint256 value);
}
```

## Les deux mappings qui portent tout l'état

```solidity
mapping(address => uint256) private _balances;
mapping(address => mapping(address => uint256)) private _allowances;
```

- `_balances` : combien chaque adresse détient.
- `_allowances[owner][spender]` : combien `spender` est autorisé à dépenser **au nom de** `owner`.

Tout le reste du standard n'est que de la logique construite autour de ces deux structures.

## `transfer` — déplacer ses propres tokens

```solidity
function transfer(address to, uint256 amount) public returns (bool) {
    require(_balances[msg.sender] >= amount, "ERC20: solde insuffisant");
    _balances[msg.sender] -= amount;
    _balances[to] += amount;
    emit Transfer(msg.sender, to, amount);
    return true;
}
```

`msg.sender` ne peut déplacer que ses propres tokens — c'est la fonction qu'un utilisateur appelle directement depuis son wallet.

## `approve` / `allowance` / `transferFrom` — déléguer la dépense

Le problème que ce trio résout : comment un contrat tiers (un exchange, un contrat de staking) peut-il dépenser *vos* tokens sans en détenir les clés ? Réponse : vous lui **autorisez** une dépense plafonnée, qu'il exécute lui-même ensuite.

```solidity
function approve(address spender, uint256 amount) public returns (bool) {
    _allowances[msg.sender][spender] = amount;
    emit Approval(msg.sender, spender, amount);
    return true;
}

function allowance(address owner, address spender) public view returns (uint256) {
    return _allowances[owner][spender];
}

function transferFrom(address from, address to, uint256 amount) public returns (bool) {
    require(_allowances[from][msg.sender] >= amount, "ERC20: allowance insuffisante");
    require(_balances[from] >= amount, "ERC20: solde insuffisant");
    _allowances[from][msg.sender] -= amount;
    _balances[from] -= amount;
    _balances[to] += amount;
    emit Transfer(from, to, amount);
    return true;
}
```

> [!tip] Qui appelle quoi
> `approve` est appelé par le **propriétaire** des tokens (`owner` = `msg.sender`). `transferFrom` est appelé par le **spender** autorisé (`msg.sender` dans `transferFrom` = le `spender` de l'allowance) — pas par le propriétaire. C'est ce renversement de `msg.sender` entre les deux appels qui permet la délégation.

> [!warning] `approve` écrase l'allowance, il ne l'additionne pas
> Appeler `approve(spender, 100)` puis `approve(spender, 50)` fixe l'allowance à 50, pas à 150. Modifier une allowance existante en deux transactions non atomiques (par exemple pour la remettre à 0 avant de la changer) ouvre une fenêtre de course classique, détaillée dans [[ERC-20 & OpenZeppelin — Pièges classiques]].

## `decimals` — un entier qui simule des fractions

Solidity n'a pas de nombres flottants. Un token avec `decimals() == 18` (la convention héritée d'Ether) représente "1 token" par la valeur entière `10**18` en storage ; l'affichage avec virgule n'existe que côté wallet/frontend, jamais dans le contrat.

```solidity
function decimals() public pure returns (uint8) {
    return 18;
}
```

## Prérequis & suite

- [[ERC-20 & OpenZeppelin — Index des fiches]] ← retour à l'index du module
- [[Solidity 04 — Héritage de contrats & interfaces]] ← prérequis (interfaces)
- [[Solidity 06 — Events & logs]] ← prérequis (`Transfer`/`Approval` sont des events standard)
- [[ERC-20 & OpenZeppelin 02 — OpenZeppelin, Ownable & Ownable2Step]] ← suite
