#blockchain #fondamentaux #reseaux

## Réseau (network)

Un **réseau** blockchain est un ensemble de nœuds qui exécutent le même protocole et se mettent d'accord sur le même registre. "Ethereum" n'est pas un réseau unique : il en existe plusieurs, chacun avec son propre historique, son propre ETH, et un identifiant unique — le **chain ID**.

> [!tip] Le chain ID empêche de rejouer une transaction sur un autre réseau
> Une transaction signée est valide pour un chain ID donné. Sans cette protection, une transaction signée sur un testnet (sans valeur) pourrait être rejouée telle quelle sur le mainnet (avec de vrais fonds) — le chain ID fait partie de ce qui est signé, donc la transaction est automatiquement invalide ailleurs.

## Mainnet, testnet, réseau local

| | Mainnet | Testnet (ex. Sepolia) | Réseau local (Hardhat, Ganache) |
|---|---|---|---|
| Valeur de l'ETH | Réelle | Nulle | Nulle |
| Obtention de l'ETH | Achat | Faucet (gratuit) | Comptes pré-financés automatiquement |
| Persistance | Permanente | Permanente (mais parfois réinitialisée) | Généralement effacée à chaque lancement |
| Vitesse | Celle du réseau réel | Celle du réseau réel | Quasi instantanée |
| Usage typique | Production | Validation avant mise en production | Développement et tests unitaires |

> [!warning] Une même adresse de contrat n'a rien à voir d'un réseau à l'autre
> Déployer exactement le même code sur le mainnet et sur un testnet produit deux contrats à des adresses différentes, totalement indépendants — même bytecode, même ABI, mais deux registres distincts qui ne se parlent jamais. "Le contrat" n'existe que relativement à un chain ID précis.

## Parler à un réseau : le RPC

Un nœud expose une interface **RPC** (Remote Procedure Call) : une URL à laquelle on envoie des requêtes ("quel est le solde de cette adresse ?", "voici une transaction signée, diffuse-la"). Faire tourner son propre nœud est lourd — en pratique, on passe par un fournisseur de nœuds (Alchemy, Infura) qui expose une URL RPC prête à l'emploi pour le réseau choisi.

## Le cycle de développement typique

```
Réseau local (dev rapide, gratuit, instantané)
        ↓
Testnet (validation proche des conditions réelles, toujours gratuit)
        ↓
Mainnet (déploiement final, coût réel)
```

Un contrat se teste d'abord en local (des centaines d'itérations rapides), puis sur un testnet (pour valider dans des conditions réseau réalistes — latence, vrais frais de gas bien que sans valeur), avant un déploiement définitif sur le mainnet.

## Prérequis & suite

- [[Blockchain — Home]] ← retour à l'accueil du domaine
- [[Blockchain Fondamentaux — Index des fiches]] ← retour à l'index du module
- [[Blockchain Fondamentaux 03 — Gas, native coin & frais de transaction]] ← prérequis
- [[Manques]] → module `blockchain/hardhat` (compiler/tester en local, déploiement multi-réseaux avec Ignition, vérification Etherscan) — suite logique non encore couverte
