#blockchain #solidity #fonctions

## Visibilité : qui peut appeler quoi

Chaque fonction (et chaque variable d'état) déclare explicitement qui peut y accéder :

| Visibilité | Appelable depuis l'extérieur | Appelable depuis le contrat lui-même | Appelable depuis un contrat dérivé |
|---|---|---|---|
| `public` | ✅ | ✅ | ✅ |
| `external` | ✅ | ❌ (sauf via `this.f()`, coûteux) | ✅ |
| `internal` | ❌ | ✅ | ✅ |
| `private` | ❌ | ✅ | ❌ |

```solidity
function transfer(address to, uint256 amount) public returns (bool) { ... }   // API du contrat
function _update(address from, address to, uint256 amount) internal { ... }    // détail d'implémentation, réutilisable par un contrat enfant
```

> [!tip] `external` plutôt que `public` pour une fonction jamais appelée en interne
> `external` coûte moins de gas que `public` sur des arguments volumineux (tableaux, chaînes) car les paramètres sont lus directement depuis le *calldata* de la transaction, sans copie en mémoire. Si rien dans le contrat n'appelle la fonction en interne, `external` est strictement préférable.

## Variable d'état publique = getter automatique, jamais de setter

```solidity
uint256 public totalSupply;
```

Déclarer une variable d'état `public` génère automatiquement une fonction `totalSupply()` qui la lit — mais **aucune** fonction pour l'écrire. Modifier `totalSupply` depuis l'extérieur nécessite toujours une fonction dédiée (`mint`, `burn`...) qui contrôle qui a le droit de le faire.

## Mutabilité : ce que la fonction fait à l'état

| Mot-clé | Lit le storage | Modifie le storage | Reçoit de l'ETH |
|---|---|---|---|
| *(aucun)* | ✅ | ✅ | ❌ |
| `view` | ✅ | ❌ | ❌ |
| `pure` | ❌ | ❌ | ❌ |
| `payable` | ✅ | ✅ | ✅ |

```solidity
function balanceOf(address account) public view returns (uint256) {
    return _balances[account];          // ✅ lit, ne modifie rien
}

function add(uint256 a, uint256 b) public pure returns (uint256) {
    return a + b;                        // ✅ ne touche même pas au storage
}

function deposit() public payable {
    // ✅ msg.value contient l'ETH envoyé avec l'appel
}
```

> [!warning] Une fonction non `payable` rejette tout ETH envoyé avec l'appel
> Sans `payable`, envoyer de l'ETH en même temps qu'un appel de fonction fait échouer toute la transaction — même si la logique de la fonction elle-même n'a rien à voir avec de l'ETH. C'est une protection : sans ce mot-clé explicite, aucun ETH ne peut rester bloqué par erreur dans le contrat.

## `view` et `pure` sont vérifiés par le compilateur

```solidity
function lire() public view returns (uint256) {
    valeur = 10;   // ❌ erreur de compilation : view interdit la modification du storage
    return valeur;
}
```

Le compilateur rejette toute tentative de modifier le storage dans une fonction `view`, et toute lecture du storage dans une fonction `pure` — ce ne sont pas de simples conventions de nommage, mais des contraintes imposées au code.

## Prérequis & suite

- [[Solidity — Index des fiches]] ← retour à l'index du module
- [[Solidity 01 — Anatomie d'un contrat]] ← prérequis
- [[Solidity 03 — Modifiers & contrôle d'accès]] ← suite logique
- [[Blockchain Fondamentaux 03 — Gas, native coin & frais de transaction]] ← prérequis (coût du storage, lecture vs écriture)
