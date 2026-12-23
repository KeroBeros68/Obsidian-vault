#blockchain #multisig-securite #cles

## Pas de "mot de passe oublié" sur une blockchain

Une clé privée n'est vérifiée par aucune autorité centrale — il n'existe personne à contacter pour la réinitialiser. Deux scénarios, symétriques mais aux conséquences opposées :

- **Clé perdue** (disque effacé, sauvegarde perdue) : plus personne, y compris le propriétaire légitime, ne peut signer en son nom. Toute fonction `onlyOwner` associée à cette clé devient inaccessible.
- **Clé volée** (phishing, malware, sauvegarde compromise) : l'attaquant dispose de tous les droits associés, immédiatement et sans action supplémentaire de sa part.

Un seul propriétaire combine le pire des deux mondes : une perte est irréversible, un vol est instantanément total. C'est exactement ce que le seuil d'un multisig (voir [[Multisig & Sécurité 01 — Pattern multisig, propose approve execute]]) et les deux étapes d'`Ownable2Step` (voir [[ERC-20 & OpenZeppelin 02 — OpenZeppelin, Ownable & Ownable2Step]]) atténuent, chacun à sa façon — mais aucun des deux n'élimine le besoin d'un vrai processus de gestion des clés.

## Ce qu'un seuil tolère, et ce qu'il ne tolère pas

Avec un seuil de 2 sur 3 owners :

- **Une clé perdue** : les deux autres owners suffisent toujours à atteindre le seuil — le contrat reste opérationnel.
- **Une clé volée** : l'attaquant a besoin d'une seconde clé compromise pour exécuter quoi que ce soit seul — mais il peut déjà **approuver** des propositions, ce qui réduit d'une unité le nombre de clés honnêtes encore nécessaires pour atteindre le seuil.

> [!warning] Un seuil atteint n'est pas une garantie d'honnêteté
> Le seuil garantit qu'un nombre minimal de clés a signé — pas que ces clés appartiennent à des personnes qui n'ont pas été compromises ou n'agissent pas de concert. Le choix du seuil (voir [[Multisig & Sécurité 01 — Pattern multisig, propose approve execute]]) est un arbitrage de risque, pas une élimination du risque.

## Remplacer un owner compromis

```solidity
function removeOwner(address ownerToRemove) external onlyOwner {
    require(isOwner(ownerToRemove), "Multisig: not an owner");
    require(owners.length - 1 >= threshold, "Multisig: would break threshold");
    _removeFromOwners(ownerToRemove);
}

function addOwner(address newOwner) external onlyOwner {
    require(!isOwner(newOwner), "Multisig: already an owner");
    owners.push(newOwner);
}
```

> [!tip] `removeOwner`/`addOwner` passent par le même pattern propose/approve/execute
> Dans un vrai multisig, ces deux fonctions ne sont jamais appelables directement par un seul owner — elles sont elles-mêmes la cible d'une proposition (`target = address(this)`, `data = encodeCall(removeOwner, ...)`), votée comme n'importe quelle autre action. Un owner compromis ne peut donc pas se retirer lui-même du collège sans l'accord des autres — et symétriquement, retirer un owner légitime nécessite aussi le seuil.

Le `require` sur `owners.length - 1 >= threshold` évite une erreur de configuration fréquente : retirer un owner sans ajuster le seuil peut rendre le contrat définitivement bloqué si le nombre d'owners restants devient inférieur au seuil requis.

## Migrer un propriétaire unique (`Ownable`/`Ownable2Step`)

Pour un contrat à propriétaire unique, la migration passe par les deux étapes déjà vues :

```solidity
oldOwner.transferOwnership(newOwner);   // étape 1 — propose, ne change rien encore
// ... newOwner signe depuis sa propre adresse ...
newOwner.acceptOwnership();             // étape 2 — confirme, bascule _owner
```

Migrer *vers* un multisig (remplacer un `Ownable` à clé unique par l'adresse d'un contrat multisig comme nouveau `owner`) est une pratique courante pour un contrat qui a grandi en importance après son déploiement — le contrat de token lui-même n'a pas besoin d'être redéployé, seule la propriété change de main.

## La gestion des clés est un processus, pas seulement du code

Rien de ce qui précède ne protège contre une sauvegarde de clé mal stockée ou un partage imprudent. Les pratiques qui comptent réellement sont opérationnelles :

- Répartir les clés des différents owners entre personnes et lieux distincts (éviter qu'un seul incident physique ou une seule personne compromette plusieurs clés à la fois).
- Utiliser un stockage à froid (hors ligne) pour les clés les plus critiques, jamais exposées à une machine connectée en usage courant.
- Documenter une procédure de remplacement *avant* d'en avoir besoin — décider à froid qui peut proposer/approuver un `removeOwner` d'urgence est plus fiable que de l'improviser pendant un incident.

## Prérequis & suite

- [[Multisig & Sécurité — Index des fiches]] ← retour à l'index du module
- [[Multisig & Sécurité 02 — Reentrancy & checks-effects-interactions]] ← prérequis
- [[Multisig & Sécurité 04 — Limites d'un contrat immuable]] ← suite
