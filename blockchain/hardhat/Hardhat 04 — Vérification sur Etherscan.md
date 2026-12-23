#blockchain #hardhat #etherscan

## Le bytecode déployé est illisible sans son code source

Un contrat déployé n'expose que son bytecode compilé — aucun explorateur de blocs ne peut afficher "ce que fait réellement" un contrat sans disposer de son code source Solidity et des réglages de compilation exacts utilisés. **Vérifier** un contrat consiste à soumettre ce code source à Etherscan (ou un explorateur équivalent), qui le recompile avec les mêmes réglages et compare le bytecode obtenu à celui réellement déployé à l'adresse concernée.

> [!tip] Pourquoi c'est une question de confiance, pas seulement de confort
> Sans vérification, un utilisateur qui interagit avec un contrat doit faire confiance à ce qu'on lui en dit, sans pouvoir le vérifier lui-même. Un contrat vérifié affiche son code source complet sur l'explorateur — n'importe qui peut lire exactement ce que fait `mint`, `transfer`, ou n'importe quelle fonction, avant d'y envoyer des fonds ou d'approuver une allowance (voir [[ERC-20 & OpenZeppelin 01 — Le standard ERC-20]]).

## Vérifier via Hardhat

```bash
npx hardhat verify --network sepolia 0xAdresseDuContrat 1000000 0xAdresseProprietaire
#                                     ^^^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^^^^^^^^^^^^^^^
#                                     adresse déployée   arguments du constructeur, dans l'ordre exact
```

Les arguments passés doivent correspondre **exactement** à ceux utilisés lors du déploiement réel (voir [[Hardhat 02 — Hardhat Ignition, déploiement paramétré]]) — Etherscan recompile avec ces valeurs et compare le résultat au bytecode on-chain ; tout écart, même sur un seul argument, fait échouer la vérification.

```typescript
// hardhat.config.ts
import { configVariable } from "hardhat/config";

const config: HardhatUserConfig = {
  verify: {
    etherscan: {
      apiKey: configVariable("ETHERSCAN_API_KEY"),
    },
  },
};
```

La clé d'API Etherscan suit la même logique que tout autre secret de déploiement, voir [[Hardhat 03 — Keystore chiffré & gestion des secrets]].

## Ce qu'une vérification débloque concrètement

Une fois vérifié, un contrat gagne sur l'explorateur :

- L'onglet **Read Contract** : appeler directement toute fonction `view`/`pure` depuis l'interface web, sans écrire de script.
- L'onglet **Write Contract** : signer et envoyer un appel à une fonction d'écriture directement depuis l'explorateur (via un wallet connecté).
- Le code source complet, lisible par n'importe qui, avec les commentaires d'origine.

> [!warning] Un échec de vérification vient presque toujours d'un réglage de compilation différent
> La cause la plus fréquente n'est pas une erreur dans le code source soumis, mais un décalage entre les réglages utilisés au déploiement et ceux soumis à la vérification : version exacte du compilateur, activation de l'optimiseur, nombre de "runs" d'optimisation. Deux compilations du même fichier source avec des réglages différents produisent des bytecodes différents — garder `hardhat.config.ts` comme unique source de vérité pour ces réglages évite cette classe d'échec.

## Prérequis & suite

- [[Hardhat — Index des fiches]] ← retour à l'index du module
- [[Hardhat 03 — Keystore chiffré & gestion des secrets]] ← prérequis
- [[Hardhat 02 — Hardhat Ignition, déploiement paramétré]] ← prérequis (arguments de constructeur exacts)
- [[Blockchain — Home]] → fin du parcours recommandé du domaine
