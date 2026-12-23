#blockchain #solidity #bases

## Structure minimale d'un contrat

Un fichier Solidity commence toujours par une licence et une version de compilateur, suivies de la déclaration du contrat lui-même :

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Compteur {
    uint256 private valeur;   // variable d'état — stockée dans le registre

    constructor(uint256 valeurInitiale) {
        valeur = valeurInitiale;
    }

    function lire() public view returns (uint256) {
        return valeur;
    }
}
```

- **`pragma solidity`** fixe la ou les versions de compilateur acceptées — le contrat refuse de compiler avec une version hors de cette plage.
- **`contract`** est l'équivalent d'une classe : il regroupe des variables d'état et des fonctions.
- Une **variable d'état** (déclarée au niveau du contrat, pas dans une fonction) est stockée dans le *storage* du contrat — elle persiste entre les appels, et coûte du gas à chaque écriture (voir [[Blockchain Fondamentaux 03 — Gas, native coin & frais de transaction]]).

## Le constructeur ne s'exécute qu'une fois

```solidity
constructor(uint256 valeurInitiale) {
    valeur = valeurInitiale;
}
```

Le `constructor` s'exécute une seule fois, au moment du déploiement — jamais après. Il n'existe pas de syntaxe pour le rappeler, contrairement à une fonction ordinaire.

> [!tip] Paramètres du constructeur = paramètres de déploiement
> Les arguments passés au `constructor` ne sont pas modifiables une fois le contrat déployé. Un `initialOwner` ou un nom de token fixé ici le reste pour toute la vie du contrat, à cette adresse précise.

## Figer une constante au moment de la compilation

```solidity
uint256 public constant MAX_SUPPLY = 1_000_000;   // ✅ fixé à la compilation, pas de slot de storage
uint256 public maxSupply = 1_000_000;              // ⚠️ variable d'état normale — modifiable, occupe du storage
```

`constant` (et `immutable` pour une valeur fixée au déploiement plutôt qu'à la compilation) évite d'utiliser un emplacement de storage — moins de gas à chaque lecture, et la garantie qu'aucune fonction ne peut la modifier plus tard.

## Pragma : une fourchette, pas une fixation absolue

```solidity
pragma solidity ^0.8.20;   // ⚠️ accepte 0.8.20 jusqu'à (exclu) 0.9.0
pragma solidity 0.8.20;    // ✅ une seule version exacte acceptée
```

> [!warning] Le caret (`^`) autorise des versions futures du compilateur
> `^0.8.20` compile aussi bien avec 0.8.39 qu'avec 0.8.20 — pratique en développement, mais un contrat destiné à être déployé une fois pour toutes gagne à fixer une version exacte : on sait alors précisément avec quel compilateur il a été testé et vérifié.

## Prérequis & suite

- [[Solidity — Index des fiches]] ← retour à l'index du module
- [[Solidity 02 — Fonctions, visibilité & mutabilité]] ← suite logique
- [[Blockchain Fondamentaux 02 — Smart contracts & comptes]] ← prérequis (compte contrat, storage)
- [[Blockchain Fondamentaux 03 — Gas, native coin & frais de transaction]] ← prérequis (coût du storage)
