#blockchain #fondamentaux #pièges #erreurs

## 🪤 Piège 1 — Croire qu'un token peut payer son propre gas

```
Compte avec 10 000 FORGE, 0 ETH
❌  "j'ai des tokens, je peux les transférer"
✅  toute transaction (même sur un token ERC-20) se paie en ETH — sans ETH, rien n'est possible
```

Voir [[Blockchain Fondamentaux 03 — Gas, native coin & frais de transaction]].

---

## 🪤 Piège 2 — Confondre "décentralisé" et "sans règles"

```
❌  "personne ne contrôle le réseau, donc tout est permis"
✅  personne ne contrôle le réseau, mais tous les nœuds appliquent le même protocole
```

Une transaction qui viole les règles du protocole (signature invalide, solde insuffisant...) est rejetée par tous les nœuds, sans qu'aucune autorité centrale n'ait eu à intervenir.

---

## 🪤 Piège 3 — Croire qu'une adresse de contrat est la même sur tous les réseaux

```
Contrat déployé à l'adresse 0xABC... sur Sepolia
❌  "je peux appeler cette même adresse sur le mainnet"
✅  le même code redéployé sur un autre réseau produit une adresse différente, un contrat totalement indépendant
```

Voir [[Blockchain Fondamentaux 04 — Testnets & réseaux]].

---

## 🪤 Piège 4 — Croire qu'un contrat peut agir spontanément

```
❌  "le contrat a décidé de mint des tokens"
✅  un EOA a envoyé une transaction qui a appelé une fonction du contrat, qui a exécuté la logique de mint
```

Un compte contrat n'a pas de clé privée — toute son exécution part forcément d'un appel initié, en bout de chaîne, par un EOA. Voir [[Blockchain Fondamentaux 02 — Smart contracts & comptes]].

---

## Récapitulatif rapide

| Piège | À retenir |
|-------|-----------|
| Tokens sans ETH | Le gas se paie toujours en devise native, jamais en token |
| Décentralisé = sans règles | Décentralisé porte sur le contrôle, pas sur l'absence de protocole |
| Même adresse, réseaux différents | Chaque chain ID a son propre registre, indépendant des autres |
| Contrat agissant seul | Toute exécution part d'une transaction signée par un EOA |
