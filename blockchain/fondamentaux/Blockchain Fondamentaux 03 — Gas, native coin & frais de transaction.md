#blockchain #fondamentaux #gas

## Gas

Exécuter une transaction fait travailler tous les nœuds du réseau qui la valident — ce travail a un coût réel (calcul, stockage), payé par l'émetteur de la transaction. Ce coût se mesure en **gas** : une unité qui quantifie la quantité de calcul consommée, indépendamment du prix de la devise.

Chaque opération élémentaire (écrire en mémoire de stockage, additionner, appeler un autre contrat...) a un coût en gas fixé par le protocole. Une transaction complexe (qui modifie beaucoup de storage, par exemple) consomme donc plus de gas qu'un simple transfert.

## Le native coin paie le gas

Le gas se paie dans la **devise native** du réseau — ETH sur Ethereum (ETH de test sur un testnet comme Sepolia), et jamais dans un token créé par un contrat (comme un ERC-20).

```
Frais totaux = gas consommé × prix du gas (en native coin)
```

> [!warning] Posséder des tokens ne suffit pas pour transiger
> Un compte qui détient 10 000 FORGE (un token ERC-20) mais 0 ETH ne peut **rien** faire avec — ni les transférer, ni les brûler : toute transaction, y compris sur un token, nécessite de payer du gas en ETH. C'est l'erreur la plus fréquente d'un utilisateur débutant qui vient de recevoir un token.

## Gas limit vs gas price

- **Gas limit** : le plafond de gas que l'émetteur accepte de consommer pour cette transaction — une protection contre une boucle infinie ou un bug qui consommerait du gas indéfiniment.
- **Gas price** : combien l'émetteur est prêt à payer par unité de gas (en gwei, 10⁻⁹ ETH) — plus il est élevé, plus la transaction est priorisée par les validateurs.

> [!tip] Un échec consomme quand même du gas
> Si une transaction échoue en cours d'exécution (ex. un `require` qui échoue), le gas déjà consommé jusqu'à ce point n'est **pas remboursé** — seul le gas non utilisé au-delà de l'échec est rendu. Payer des frais pour une transaction qui échoue est normal, pas un bug.

## Testnets : le même coût, sans valeur réelle

Un testnet (Sepolia, par exemple) fonctionne exactement comme le réseau principal — même notion de gas, mêmes frais — mais son ETH n'a aucune valeur et s'obtient gratuitement via un **faucet**. Déployer et tester un contrat sur un testnet ne coûte donc rien de réel, tout en validant le même comportement qu'en production.

## Prérequis & suite

- [[Blockchain — Home]] ← retour à l'accueil du domaine
- [[Blockchain Fondamentaux — Index des fiches]] ← retour à l'index du module
- [[Blockchain Fondamentaux 02 — Smart contracts & comptes]] ← prérequis
- [[Blockchain Fondamentaux 04 — Testnets & réseaux]] ← suite logique
