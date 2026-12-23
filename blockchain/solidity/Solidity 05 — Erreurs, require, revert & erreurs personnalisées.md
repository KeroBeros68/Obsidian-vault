#blockchain #solidity #erreurs

## `require` : valider une précondition

```solidity
function transfer(address to, uint256 amount) public returns (bool) {
    require(to != address(0), "Transfer to zero address");
    require(_balances[msg.sender] >= amount, "Insufficient balance");
    // ... logique du transfert
}
```

Si la condition est fausse, `require` annule **toute** la transaction (tous les changements de storage faits avant dans cet appel sont défaits) et transmet un message d'erreur. C'est l'outil standard pour valider des entrées ou des préconditions avant d'exécuter la logique réelle.

## Erreurs personnalisées : moins de gas, plus d'information

```solidity
error InsufficientBalance(uint256 available, uint256 requested);

function transfer(address to, uint256 amount) public returns (bool) {
    if (_balances[msg.sender] < amount)
        revert InsufficientBalance(_balances[msg.sender], amount);
    // ...
}
```

Une erreur personnalisée (`error ...` + `revert MonErreur(...)`) coûte moins de gas qu'un `require` avec une chaîne de caractères — le message n'a pas besoin d'être stocké intégralement dans le bytecode — et peut transporter des valeurs utiles au débogage, lisibles directement sur Etherscan.

> [!tip] `require(condition, "...")` et `if (!condition) revert MonErreur(...)` font la même chose
> Le second est simplement l'écriture moderne et moins coûteuse en gas de la même idée : annuler la transaction si une précondition n'est pas remplie. Les deux syntaxes coexistent dans le langage ; les erreurs personnalisées sont recommandées depuis Solidity 0.8.4.

## `assert` : signaler un bug interne, pas une entrée invalide

```solidity
function _update(address from, address to, uint256 amount) internal {
    uint256 totalBefore = totalSupply();
    // ... logique de mise à jour ...
    assert(totalSupply() == totalBefore || /* cas mint/burn attendu */ true);
}
```

`assert` vérifie un **invariant** qui ne devrait jamais pouvoir être faux si le contrat est correct — contrairement à `require`, qui valide des entrées fournies par l'appelant. Si un `assert` échoue, c'est le signe d'un bug dans le contrat lui-même, pas d'un mauvais usage par l'appelant.

> [!warning] `require` pour l'appelant, `assert` pour le contrat
> Utiliser `assert` pour valider une entrée utilisateur (comme une adresse non nulle) est un contresens : ça laisse entendre qu'un appelant normal pourrait déclencher cette erreur, alors qu'`assert` communique "ceci ne devrait jamais arriver". Si ça peut arriver avec une entrée légitime, c'est un `require`.

## Un échec ne rembourse pas le gas déjà consommé

```
Transaction qui échoue à mi-parcours (require/revert/assert) :
  - tous les changements de storage sont annulés (rollback complet)
  - le gas consommé AVANT l'échec n'est PAS remboursé
  - seul le gas non consommé (au-delà du point d'échec) est rendu
```

Voir [[Blockchain Fondamentaux 03 — Gas, native coin & frais de transaction]] : payer des frais pour une transaction qui échoue est le comportement normal, pas un bug du contrat.

## Prérequis & suite

- [[Solidity — Index des fiches]] ← retour à l'index du module
- [[Solidity 04 — Héritage de contrats & interfaces]] ← prérequis
- [[Solidity 06 — Events & logs]] ← suite logique
- [[Blockchain Fondamentaux 03 — Gas, native coin & frais de transaction]] ← prérequis (coût d'une transaction qui échoue)
