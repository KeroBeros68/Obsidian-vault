#blockchain #hardhat #tests

## Hardhat, un environnement de développement complet

**Hardhat** regroupe en un seul outil ce qu'un développeur Solidity ferait autrement à la main : compiler les contrats, lancer une blockchain locale éphémère pour les tester, et exécuter une suite de tests automatisés contre cette chaîne. Rien de ce qui suit ne nécessite ETH réel, ni réseau externe, ni attente de bloc.

```bash
npx hardhat compile   # .sol → bytecode + ABI, dans artifacts/
npx hardhat test      # lance une chaîne locale éphémère, exécute les tests, la détruit ensuite
```

## Le réseau local Hardhat — une chaîne jetable, pas un testnet

Chaque `npx hardhat test` démarre un nœud Ethereum local en mémoire (le *Hardhat Network*), pré-financé avec une vingtaine de comptes disposant chacun de milliers d'ETH de test, sans faucet ni délai — à la différence d'un testnet réel comme Sepolia (voir [[Blockchain Fondamentaux 04 — Testnets & réseaux]]), cette chaîne n'existe que le temps du test et repart de zéro à chaque exécution.

```typescript
// hardhat.config.ts
import type { HardhatUserConfig } from "hardhat/config";
import hardhatToolboxViem from "@nomicfoundation/hardhat-toolbox-viem";

const config: HardhatUserConfig = {
  plugins: [hardhatToolboxViem],
  solidity: "0.8.28",
};

export default config;
```

## Écrire un test — déployer, appeler, vérifier

```typescript
// test/Token.test.ts
import { expect } from "chai";
import { network } from "hardhat";

const { viem } = await network.connect();

describe("Token", () => {
  it("crédite le déployeur du supply initial", async () => {
    const [deployer] = await viem.getWalletClients();
    const token = await viem.deployContract("Token", [1_000_000n]);

    const balance = await token.read.balanceOf([deployer.account.address]);
    expect(balance).to.equal(1_000_000n);
  });

  it("rejette un transfert au-delà du solde", async () => {
    const [, other] = await viem.getWalletClients();
    const token = await viem.deployContract("Token", [1_000n]);

    await expect(
      token.write.transfer([other.account.address, 2_000n])
    ).to.be.rejectedWith("ERC20: solde insuffisant");
  });
});
```

Chaque `it(...)` redémarre dans le même réseau local mais avec un état de contrats indépendant — `viem.deployContract` redéploie proprement à chaque test, sans effet de bord d'un test à l'autre.

> [!tip] Tester l'échec, pas seulement le succès
> Le second test ci-dessus vérifie qu'un `require` échoue avec le bon message — tout aussi important que de vérifier qu'une action réussit. Un contrat dont seuls les chemins heureux sont testés laisse ses `require`/`revert` (voir [[Solidity 05 — Erreurs, require, revert & erreurs personnalisées]]) sans garantie qu'ils déclenchent effectivement quand ils devraient.

## `loadFixture` — déployer une fois, réutiliser l'état entre tests

Redéployer un contrat complexe (avec plusieurs appels de configuration) au début de chaque `it` ralentit la suite. `loadFixture` déploie une fois puis restaure un instantané de l'état entre chaque test, sans repayer le coût du déploiement :

```typescript
import { loadFixture } from "@nomicfoundation/hardhat-network-helpers";

async function deployTokenFixture() {
  const token = await viem.deployContract("Token", [1_000_000n]);
  return { token };
}

it("...", async () => {
  const { token } = await loadFixture(deployTokenFixture);
  // ...
});
```

> [!warning] Une chaîne locale n'a pas de latence ni de coût de gas réel
> Un test qui passe sur le Hardhat Network ne garantit pas qu'une transaction équivalente passera sur un testnet ou mainnet : la chaîne locale mine chaque transaction instantanément et sans limite pratique de gas disponible côté compte. Valider le comportement fonctionnel se fait ici ; valider le coût réel en gas et le comportement sous latence réseau se fait sur un testnet, voir [[Hardhat 02 — Hardhat Ignition, déploiement paramétré]].

## Prérequis & suite

- [[Hardhat — Index des fiches]] ← retour à l'index du module
- [[Solidity 05 — Erreurs, require, revert & erreurs personnalisées]] ← prérequis
- [[Blockchain Fondamentaux 04 — Testnets & réseaux]] ← prérequis (différence chaîne locale / testnet)
- [[Hardhat 02 — Hardhat Ignition, déploiement paramétré]] ← suite
