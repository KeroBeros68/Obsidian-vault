#blockchain #hardhat #secrets

## Le problème : une clé privée en clair sur disque

Déployer sur un testnet ou mainnet nécessite une clé privée capable de signer la transaction de déploiement. L'écrire en clair dans `hardhat.config.ts` ou un `.env` non chiffré pose un risque concret et fréquent : un `.env` oublié dans `.gitignore`, ou copié par erreur dans un commit, expose la clé à quiconque lit l'historique git — y compris après suppression ultérieure du fichier, puisque l'historique conserve l'ancien contenu.

```typescript
// ❌ clé en clair dans le code versionné
const config: HardhatUserConfig = {
  networks: {
    sepolia: {
      url: "https://sepolia.infura.io/v3/...",
      accounts: ["0xabc123...clé privée en clair..."],
    },
  },
};
```

> [!warning] Ce n'est pas la même préoccupation que la gestion des clés d'owners
> [[Multisig & Sécurité 03 — Gestion des clés, perte, vol & migration de propriétaire]] traite de la clé qui *contrôle un contrat déployé*. Cette fiche traite d'une couche différente : protéger la clé qui *sert à déployer ou interagir* depuis une machine de développement ou un pipeline CI — un déployeur n'est pas nécessairement un owner du contrat final.

## Le keystore chiffré de Hardhat

Hardhat fournit un trousseau chiffré sur disque, protégé par un mot de passe, plutôt qu'un fichier en clair :

```bash
npx hardhat keystore set SEPOLIA_PRIVATE_KEY
# invite à saisir une valeur, puis un mot de passe de chiffrement du trousseau
```

La valeur ne transite jamais en clair dans un fichier versionnable — seul le trousseau chiffré existe sur disque, illisible sans le mot de passe.

```typescript
// hardhat.config.ts
import { configVariable } from "hardhat/config";

const config: HardhatUserConfig = {
  networks: {
    sepolia: {
      type: "http",
      url: configVariable("SEPOLIA_RPC_URL"),
      accounts: [configVariable("SEPOLIA_PRIVATE_KEY")],
    },
  },
};
```

`configVariable(...)` référence une entrée du trousseau par son nom — la valeur réelle n'apparaît jamais dans ce fichier, qui peut donc être commité sans risque.

```bash
npx hardhat ignition deploy ignition/modules/Token.ts --network sepolia
# invite au mot de passe du trousseau au moment de l'exécution, pas avant
```

## `.env` reste courant, mais reste en clair

Beaucoup de projets utilisent encore un `.env` lu via `process.env` — plus simple à mettre en place, mais le fichier reste en clair sur disque tant qu'il existe. Si cette approche est choisie, la discipline minimale est non négociable :

```bash
# .gitignore
.env
```

> [!tip] Vérifier `.gitignore` avant le premier commit, pas après
> Une fois une clé commitée, la retirer du fichier ne suffit pas — elle reste dans l'historique git tant qu'il n'est pas réécrit (opération destructive et peu pratique sur un dépôt déjà partagé). La seule remédiation fiable après une fuite est de considérer la clé comme compromise et de transférer les fonds/droits associés vers une nouvelle adresse, pas de "nettoyer" l'historique.

## Secrets en environnement CI

Un pipeline CI qui déploie automatiquement a besoin des mêmes secrets, injectés comme variables d'environnement chiffrées côté plateforme CI (jamais commitées), et jamais affichés dans les logs — un `echo $SEPOLIA_PRIVATE_KEY` de débogage oublié dans un script CI est un vecteur de fuite aussi réel qu'un `.env` versionné par erreur.

## Prérequis & suite

- [[Hardhat — Index des fiches]] ← retour à l'index du module
- [[Hardhat 02 — Hardhat Ignition, déploiement paramétré]] ← prérequis
- [[Multisig & Sécurité 03 — Gestion des clés, perte, vol & migration de propriétaire]] ← prérequis
- [[Hardhat 04 — Vérification sur Etherscan]] ← suite
