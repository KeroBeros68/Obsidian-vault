#blockchain #erc20-openzeppelin #pièges #erreurs #debugging

## 🪤 Piège 1 — Croire qu'`approve` additionne l'allowance

```solidity
token.approve(spender, 100);
token.approve(spender, 50);
// ❌ l'allowance vaut 50, pas 150 — approve écrase, n'additionne jamais
```

> [!warning] Symptôme
> Un `transferFrom` échoue alors que deux `approve` ont bien été envoyés — la seconde transaction a silencieusement remplacé la première au lieu de s'y ajouter.

---

## 🪤 Piège 2 — Modifier une allowance en deux transactions non atomiques

```solidity
token.approve(spender, 0);     // transaction A
token.approve(spender, 200);   // transaction B
```

Si `spender` observe la mempool, il peut insérer un `transferFrom` entre A et B et dépenser à la fois l'ancienne et la nouvelle allowance. La parade est de passer directement à la nouvelle valeur en une seule transaction, ou d'utiliser des fonctions dédiées type `increaseAllowance`/`decreaseAllowance` quand elles sont disponibles.

---

## 🪤 Piège 3 — Oublier `override(ERC20, ERC20Capped)` sur `_update`

```solidity
contract MyToken is ERC20, ERC20Capped {
    // ❌ _update existe dans les deux parents — erreur de compilation
}
```

Même piège que pour tout héritage multiple d'une fonction partagée (voir [[Solidity — Pièges classiques]]) — `ERC20Capped` ajoute une seconde définition de `_update` à résoudre explicitement.

---

## 🪤 Piège 4 — Fonction `mint` sans `onlyOwner`

```solidity
function mint(address to, uint256 amount) public {
    _mint(to, amount);   // ❌ n'importe qui peut créer des tokens à volonté
}
```

> [!warning] Symptôme
> Le supply augmente de façon incontrôlée, observable directement via `totalSupply()` — n'importe quelle adresse externe peut appeler `mint` sans y être autorisée.

---

## 🪤 Piège 5 — Croire qu'un cap protège contre un propriétaire malveillant ou compromis

```solidity
contract MyToken is ERC20, ERC20Capped, Ownable {
    function mint(address to, uint256 amount) public onlyOwner {
        _mint(to, amount);   // le cap limite LA QUANTITÉ, pas QUI peut l'atteindre
    }
}
```

Un cap limite le supply maximal, pas la vitesse à laquelle un propriétaire (légitime ou dont la clé a été volée) peut l'atteindre en une seule transaction — ce n'est pas un substitut à une gestion saine des clés (voir [[Multisig & Sécurité — Index des fiches]]).

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `approve` cru additif | Toujours vérifier/fixer la valeur absolue voulue, jamais un delta implicite |
| Changement d'allowance en deux transactions | Passer directement à la valeur finale, ou utiliser `increase`/`decreaseAllowance` |
| `_update` en héritage multiple sans `override` | Redéclarer `override(ERC20, ERC20Capped)` et appeler `super._update` |
| `mint` public sans contrôle d'accès | Toujours protéger `mint` par `onlyOwner` ou équivalent |
| Cap confondu avec protection contre un propriétaire compromis | Combiner cap et gestion rigoureuse des clés — ce sont deux protections distinctes |
