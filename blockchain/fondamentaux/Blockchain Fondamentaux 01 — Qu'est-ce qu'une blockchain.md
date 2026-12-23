#blockchain #fondamentaux #ledger

## Blockchain

Une blockchain est un **registre** (*ledger*) répliqué sur des milliers d'ordinateurs (les *nœuds*), qui ne grossit que par ajout : une nouvelle entrée (un *bloc*) ne peut être écrite que si elle est validée par le réseau selon des règles communes, et aucune entrée déjà validée ne peut être modifiée ou supprimée.

Chaque bloc référence le précédent (d'où le nom "chaîne de blocs") — modifier un bloc ancien romprait cette chaîne et serait immédiatement détecté par tous les nœuds.

## Propriétés clés

- **Décentralisation** : aucun ordinateur unique ne fait autorité. Chaque nœud possède une copie complète du registre et vérifie les nouveaux blocs indépendamment.
- **Immutabilité** : une transaction validée ne peut être ni modifiée ni retirée — seule une nouvelle transaction peut compenser une ancienne.
- **Transparence** : le registre est public (pour une blockchain publique comme Ethereum) — n'importe qui peut lire l'historique complet, sans permission.
- **Validation sans autorité centrale** : un mécanisme de *consensus* (preuve de travail, preuve d'enjeu...) fait que le réseau s'accorde sur quel bloc est valide, sans qu'un acteur central tranche.

> [!warning] Décentralisé ne veut pas dire "sans règles"
> Personne ne possède le registre, mais tout le monde doit respecter le même protocole pour que ses transactions soient acceptées. La décentralisation porte sur *qui contrôle*, pas sur *l'absence de règles*.

## Illustration

```
Bloc N-1              Bloc N                 Bloc N+1
┌─────────────┐       ┌─────────────┐        ┌─────────────┐
│ hash(N-2)   │◀──────│ hash(N-1)   │◀───────│ hash(N)     │
│ transactions│       │ transactions│        │ transactions│
└─────────────┘       └─────────────┘        └─────────────┘
```

Chaque bloc contient l'empreinte (*hash*) du bloc précédent. Changer une seule transaction du bloc N-1 changerait son hash, donc invaliderait la référence stockée dans le bloc N, et ainsi de suite jusqu'au dernier bloc — la falsification casse visiblement toute la chaîne qui suit.

## Blockchain publique vs privée

> [!tip] Blockchain ≠ cryptomonnaie
> La blockchain est la technologie de registre ; une cryptomonnaie (comme l'ether, ETH) n'est que l'une de ses applications — le mécanisme qui récompense les nœuds qui valident les blocs. Les *smart contracts* ([[Blockchain Fondamentaux 02 — Smart contracts & comptes]]) sont une autre application construite sur la même base : des programmes qui vivent dans le registre.

- **Publique** (Ethereum, Bitcoin) : n'importe qui peut lire, soumettre des transactions, et faire tourner un nœud.
- **Privée/consortium** : lecture et écriture restreintes à un groupe connu — perd une partie de la décentralisation en échange de performance et de confidentialité.

## Prérequis & suite

- [[Blockchain — Home]] ← retour à l'accueil du domaine
- [[Blockchain Fondamentaux — Index des fiches]] ← retour à l'index du module
- [[Blockchain Fondamentaux 02 — Smart contracts & comptes]] ← suite logique
