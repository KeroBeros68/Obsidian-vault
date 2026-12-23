#blockchain #multisig-securite #pièges #erreurs #debugging

## 🪤 Piège 1 — Envoyer les fonds avant de mettre à jour le solde

```solidity
function withdraw(uint256 amount) external {
    (bool success, ) = msg.sender.call{value: amount}("");   // ❌ interaction avant effect
    require(success, "echec");
    balances[msg.sender] -= amount;
}
```

> [!warning] Symptôme
> Le solde total du contrat chute bien au-delà de ce qu'un seul appelant devrait pouvoir retirer, sans qu'aucun `require` individuel n'échoue — une attaque par reentrancy classique.

---

## 🪤 Piège 2 — Marquer `executed` après l'appel externe plutôt qu'avant

```solidity
function execute(uint256 txId) external {
    (bool success, ) = transactions[txId].target.call(transactions[txId].data);   // ❌ appel d'abord
    require(success, "echec");
    transactions[txId].executed = true;                                           // trop tard
}
```

Même famille de bug que le piège 1, appliqué à l'exécution d'une proposition multisig plutôt qu'à un retrait — voir [[Multisig & Sécurité 02 — Reentrancy & checks-effects-interactions]].

---

## 🪤 Piège 3 — Retirer un owner sans ajuster le seuil

```solidity
// 3 owners, seuil = 3
removeOwner(ownerC);   // ❌ il ne reste que 2 owners, seuil toujours à 3 — plus aucune action possible
```

Un contrat bloqué de cette façon n'est récupérable par aucune transaction ultérieure, puisque toute action (y compris ajuster le seuil) nécessite elle-même d'atteindre ce seuil désormais inatteignable.

---

## 🪤 Piège 4 — Compter sur `nonReentrant` seul, sans checks-effects-interactions

```solidity
function withdraw(uint256 amount) external nonReentrant {
    (bool success, ) = msg.sender.call{value: amount}("");   // ❌ ordre toujours incorrect
    require(success, "echec");
    balances[msg.sender] -= amount;
}
```

`nonReentrant` bloque un rappel direct de `withdraw`, mais ne corrige pas l'incohérence d'état si une autre fonction du contrat lit `balances[msg.sender]` pendant cette même fenêtre — les deux protections sont complémentaires, pas interchangeables.

---

## 🪤 Piège 5 — Supposer qu'un `Pausable` peut être ajouté après déploiement

```solidity
contract MyToken is ERC20 {
    // ❌ déployé sans Pausable — aucune fonction `pause()` n'existe nulle part à ajouter après coup
}
```

Un mécanisme de pause doit être hérité et branché sur les fonctions sensibles dès l'écriture du contrat — le bytecode déployé ne peut pas gagner un nouveau garde-fou a posteriori, voir [[Multisig & Sécurité 04 — Limites d'un contrat immuable]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Envoi de fonds avant mise à jour du solde | Toujours respecter checks → effects → interactions |
| `executed` marqué après l'appel externe | Marquer l'état exécuté avant l'appel, pas après |
| Owner retiré sans ajuster le seuil | Vérifier `owners.length - 1 >= threshold` avant tout `removeOwner` |
| `nonReentrant` seul, sans bon ordre de code | Combiner les deux protections, l'une ne remplace pas l'autre |
| `Pausable` espéré ajoutable après déploiement | Prévoir tout mécanisme de garde-fou avant le déploiement |
