#blockchain #fondamentaux #comptes

## Smart contract

Un **smart contract** est un programme qui vit dans le registre de la blockchain : son code et ses données sont stockés comme n'importe quelle autre entrée, répliqués sur tous les nœuds, et exécutés par chacun d'eux de façon identique. Il n'y a rien de "intelligent" ni de juridiquement "contractuel" dans le nom — c'est simplement du code auto-exécutable, public, et impossible à arrêter unilatéralement une fois déployé.

## Deux types de comptes

Ethereum (et les blockchains compatibles) distinguent deux sortes de comptes, qui ont chacun une adresse mais fonctionnent très différemment :

| | Compte externe (EOA) | Compte contrat |
|---|---|---|
| Contrôlé par | Une clé privée | Du code (un smart contract) |
| Peut initier une transaction | Oui | Non — seulement réagir à un appel |
| Contient | Un solde | Un solde **et** du code + un espace de stockage |
| Exemple | Un wallet (MetaMask) | Un token ERC-20, un multisig |

> [!warning] Un contrat ne peut jamais agir de lui-même
> Un compte contrat n'a pas de clé privée — il ne peut rien signer ni initier spontanément. Toute son exécution part forcément d'une transaction envoyée par un EOA (ou relayée par un autre contrat, lui-même déclenché in fine par un EOA). "Le contrat fait X tout seul" est toujours, en réalité, "un EOA a appelé une fonction qui fait X".

## Le wallet ne contient pas les fonds

Un wallet (MetaMask, par exemple) ne stocke ni argent ni tokens : il stocke la **clé privée** qui permet de signer des transactions au nom d'une adresse. Les soldes eux-mêmes vivent dans le registre, associés à l'adresse — pas dans le wallet.

> [!tip] Qui a la clé contrôle le compte, point final
> Perdre sa clé privée, c'est perdre l'accès à son compte — personne ne peut la "réinitialiser", il n'existe aucune autorité centrale qui la détienne en copie. Inversement, quiconque obtient la clé privée d'un tiers peut signer en son nom sans aucune autre vérification.

## Illustration

```
EOA (clé privée) ──signe──▶ Transaction ──appelle──▶ Compte contrat (code)
                                                            │
                                                            ▼
                                                   exécute sa logique,
                                                   modifie son storage,
                                                   peut appeler d'autres contrats
```

## Un contrat peut posséder un autre contrat

Rien n'empêche l'**adresse propriétaire** d'un contrat (son `owner`) d'être elle-même un compte contrat plutôt qu'un EOA — c'est le principe d'un **multisig** : un contrat qui n'exécute une action que si plusieurs signataires (des EOA) sont d'accord, et qui devient lui-même le `owner` d'un autre contrat. La propriété se délègue à du code, pas forcément à une personne.

## Prérequis & suite

- [[Blockchain — Home]] ← retour à l'accueil du domaine
- [[Blockchain Fondamentaux — Index des fiches]] ← retour à l'index du module
- [[Blockchain Fondamentaux 01 — Qu'est-ce qu'une blockchain]] ← prérequis
- [[Blockchain Fondamentaux 03 — Gas, native coin & frais de transaction]] ← suite logique
- [[Manques]] → pattern multisig détaillé (propose/approve/execute) — couvert dans un futur module `blockchain/multisig-securite`
