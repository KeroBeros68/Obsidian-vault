#devops #proxmox #cluster #quorum #corosync

## Ce qu'apporte un cluster

Un cluster réunit plusieurs nœuds Proxmox sous une seule interface : on administre tout depuis n'importe quel nœud, on migre des VM de l'un à l'autre, et la configuration est commune.

| Composant | Rôle |
|---|---|
| **Corosync** | Fait communiquer les nœuds et décide qui est présent (UDP 5405-5412) |
| **pmxcfs** | Réplique `/etc/pve` sur tous les nœuds en temps réel |

Ce qui est donc **partagé** : `storage.cfg`, les tâches de sauvegarde (`jobs.cfg`), le pare-feu du cluster (`firewall/cluster.fw`), les configurations des invités, les utilisateurs, et `/root/.ssh/authorized_keys` (lien vers `/etc/pve/priv/authorized_keys`).

Ce qui reste **propre à chaque nœud** : la configuration réseau, le pare-feu de l'hôte (rangé dans `/etc/pve/nodes/<nœud>/host.fw`), les paquets installés.

> [!info] Un cluster ne mutualise ni la RAM ni le CPU
> Une VM tourne entièrement sur un seul nœud. Le cluster simplifie l'administration et permet de déplacer les invités, il ne crée pas une « grosse machine » unique.

## Le quorum

Le cluster n'accepte de modification (démarrer une VM, changer une configuration) que si la **majorité des voix** est présente : c'est le quorum. Il empêche deux moitiés d'un cluster coupé en deux de modifier chacune la configuration de leur côté (*split-brain*).

| Nœuds (1 voix chacun) | Voix nécessaires | Pannes tolérées |
|---|---|---|
| 2 | 2 | **0** |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

> [!warning] Le piège du cluster à deux nœuds
> Avec 2 nœuds à 1 voix, la panne de l'un fait perdre le quorum à l'autre : `/etc/pve` passe en **lecture seule**, impossible de démarrer ou modifier une VM, et les sauvegardes planifiées échouent. Les VM déjà lancées continuent de tourner.

Trois façons d'en sortir :

| Solution | Principe | Limite |
|---|---|---|
| **QDevice** | Un arbitre externe (un Raspberry Pi, une petite VM ailleurs) apporte une voix supplémentaire | Une 3ᵉ machine à maintenir |
| **2 voix au nœud principal** | Le nœud principal garde le quorum seul (2 voix sur 3) | Si le principal tombe, le second se bloque |
| Un 3ᵉ vrai nœud | La solution standard | Le coût du matériel |

```bash
# QDevice : sur l'arbitre externe
apt install corosync-qnetd
# sur chaque nœud du cluster
apt install corosync-qdevice
# sur un seul nœud
pvecm qdevice setup 10.0.0.40
```

```bash
# Dépannage d'urgence : faire accepter un quorum réduit (le temps de réparer)
pvecm expected 1
```

## Créer et rejoindre

```bash
# sur le premier nœud
pvecm create labo --link0 10.0.0.11
# sur le nœud qui rejoint
pvecm add 10.0.0.11 --link0 10.0.0.12
pvecm status          # quorum, voix attendues et présentes
pvecm nodes           # membres
corosync-cfgtool -s   # état des liens corosync
```

> [!warning] Le nœud qui rejoint doit être vide
> Son `/etc/pve` est **remplacé** par celui du cluster : un nœud qui héberge déjà des invités ne peut pas rejoindre (les VMID risqueraient d'entrer en collision). Contournement : sauvegarder ses invités, rejoindre, puis les restaurer. Après la jonction, le nom et l'IP du nœud ne se changent plus.

> [!warning] Le pare-feu du cluster s'applique dès la jonction
> Si `cluster.fw` a une politique `DROP`, elle touche le nouveau nœud dès qu'il rejoint. Lui préparer un `host.fw` (SSH, port 8006, corosync) **avant**, sous peine de perdre l'accès (voir [[Proxmox VE 07 — Pare-feu]]).

Corosync est sensible à la **latence**, pas au débit : un lien gigabit suffit, mais un réseau saturé (sauvegardes, migrations) peut faire croire qu'un nœud a disparu. La documentation recommande un réseau dédié à corosync, et accepte jusqu'à 8 liens redondants.

## Les clés SSH dans un cluster

`/root/.ssh/authorized_keys` étant partagé, une clé qui y est ajoutée ouvre **tous** les nœuds. Pour autoriser une clé sur un seul nœud, l'ajouter dans `/root/.ssh/authorized_keys2`, que sshd lit aussi par défaut et que le cluster ne réplique pas.

## Migrer une VM

```bash
qm migrate 110 pve2 --online         # à chaud, la VM continue de tourner
qm migrate 110 pve2                  # à froid, VM arrêtée
```

Avec un stockage local, le disque est copié par le réseau, ce qui prend du temps. Avec un stockage partagé, seule la mémoire est transférée. La migration à chaud exige des processeurs compatibles (voir [[Proxmox VE 03 — Machines virtuelles]]).

> [!info] Haute disponibilité
> Le gestionnaire HA de Proxmox redémarre automatiquement les VM d'un nœud tombé sur un autre nœud. Il exige au moins 3 voix et un stockage partagé : hors de portée d'un cluster à deux nœuds sans QDevice.

## Prérequis & suite

- [[Proxmox VE — Index des fiches]] ← retour à l'index du module
- [[Proxmox VE 05 — Stockage]] ← fiche précédente du module
- [[Proxmox VE 07 — Pare-feu]] ← suite

Sources : [Proxmox VE — Cluster Manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
