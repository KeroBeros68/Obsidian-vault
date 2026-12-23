#blockchain #hardhat #ignition

## Pourquoi pas un simple script de déploiement

Un script impératif (`deployer.deployContract(...)`, puis `.transferOwnership(...)`, puis...) a un défaut sur un réseau réel : s'il échoue à la moitié (le troisième appel sur dix), rien ne garantit qu'un nouveau lancement ne redéploie pas inutilement les deux premiers contrats déjà en place — chaque déploiement coûte du gas réel. **Hardhat Ignition** décrit un déploiement de façon déclarative plutôt qu'impérative, et sait reprendre là où il s'est arrêté.

## Un module Ignition — déclarer, pas exécuter

```typescript
// ignition/modules/Token.ts
import { buildModule } from "@nomicfoundation/hardhat-ignition/modules";

export default buildModule("TokenModule", (m) => {
  const cap = m.getParameter("cap", 1_000_000n);
  const initialOwner = m.getParameter("initialOwner");

  const token = m.contract("GovernedToken", [cap, initialOwner]);

  return { token };
});
```

`m.contract(...)` ne déploie rien immédiatement : il déclare un *future* — une étape du graphe de déploiement qu'Ignition résout dans le bon ordre, en déduisant les dépendances entre étapes.

```bash
npx hardhat ignition deploy ignition/modules/Token.ts --network sepolia
```

## Paramètres — un module, plusieurs environnements

```json
// ignition/parameters.json
{
  "TokenModule": {
    "cap": "5000000000000000000000000",
    "initialOwner": "0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48"
  }
}
```

```bash
npx hardhat ignition deploy ignition/modules/Token.ts --network sepolia --parameters ignition/parameters.json
```

Le même module sert pour un déploiement local, un testnet, ou mainnet — seuls les paramètres changent, pas le code de déploiement lui-même.

## Enchaîner des contrats qui dépendent les uns des autres

```typescript
export default buildModule("MultisigTokenModule", (m) => {
  const owners = m.getParameter<string[]>("owners");
  const threshold = m.getParameter("threshold", 2n);

  const multisig = m.contract("Multisig", [owners, threshold]);
  const token = m.contract("GovernedToken", [1_000_000n, multisig]);
  //                                                       ^^^^^^^^ future utilisé comme argument

  return { multisig, token };
});
```

Passer `multisig` (un future, pas encore une adresse concrète à ce stade de l'écriture du module) comme argument du constructeur de `token` indique explicitement à Ignition que `multisig` doit être déployé avant `token` — l'ordre de résolution n'est pas écrit à la main, il est déduit de ce graphe de dépendances.

> [!tip] Reprise après échec, sans redéploiement inutile
> Si `token` échoue au déploiement (gas insuffisant, réseau temporairement indisponible), relancer la même commande ne redéploie pas `multisig`, déjà confirmé on-chain — Ignition garde une trace de l'état du déploiement (dossier `ignition/deployments/`) et reprend uniquement les futures non encore résolus.

> [!warning] Les paramètres ne sont pas un substitut à la relecture avant mainnet
> Changer `--network sepolia` en `--network mainnet` avec les mêmes paramètres déploie avec de l'ETH réel et sans recours en cas d'erreur de paramétrage (un `cap` erroné, par exemple — voir [[ERC-20 & OpenZeppelin 04 — Mint, burn & cap, concevoir un token]]). Toujours valider d'abord sur un testnet avec les paramètres réels prévus pour mainnet, jamais seulement avec des valeurs de test arbitraires.

## Prérequis & suite

- [[Hardhat — Index des fiches]] ← retour à l'index du module
- [[Hardhat 01 — Compiler & tester sur chaîne locale]] ← prérequis
- [[Multisig & Sécurité 01 — Pattern multisig, propose approve execute]] ← prérequis (exemple de dépendance entre contrats)
- [[Hardhat 03 — Keystore chiffré & gestion des secrets]] ← suite
