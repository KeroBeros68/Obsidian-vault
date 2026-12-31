#devops #proxmox #sauvegardes #vzdump

## vzdump, l'outil de sauvegarde intégré

`vzdump` sauvegarde une VM ou un conteneur entier : disques et configuration. Il écrit soit une **archive** sur un stockage de contenu `backup` (dossier, NFS…), soit vers **Proxmox Backup Server**, la destination recommandée par la documentation (voir [[PBS — Index des fiches]]).

```bash
vzdump 110 --storage local --mode snapshot --compress zstd
vzdump 110 200 --storage pbs1 --mode snapshot
ls /var/lib/vz/dump/        # vzdump-qemu-110-2026_12_30-02_30_00.vma.zst
```

## Les trois modes

| Mode | VM | Conteneur | Interruption |
|---|---|---|---|
| `snapshot` | À chaud ; gel du système de fichiers si l'agent invité est actif | Exige un stockage capable d'instantanés | Quasi nulle |
| `suspend` | Mis en pause pendant la copie (déconseillé pour les VM) | Copie par rsync, courte pause à la fin | Courte |
| `stop` | Arrêt propre, sauvegarde, redémarrage | Idem | Le temps de la sauvegarde |

Le mode `snapshot` d'une VM ne demande **pas** de stockage capable d'instantanés : QEMU suit lui-même les blocs pendant la copie. Pour une cohérence correcte, l'agent invité doit être installé et activé (voir [[Proxmox VE 03 — Machines virtuelles]]).

> [!info] Ce qui n'est pas sauvegardé
> Les disques marqués « No backup » (`backup=0`), les montages bind et les périphériques des conteneurs (voir [[Proxmox VE 04 — Conteneurs LXC]]).

## Planifier : les tâches de sauvegarde

*Datacenter → Backup* crée des tâches planifiées, stockées dans `/etc/pve/jobs.cfg` (partagé par le cluster) et exécutées par `pvescheduler`.

```ini
# /etc/pve/jobs.cfg
vzdump: sauvegarde-nuit
        schedule 02:30
        all 1
        storage local
        mode snapshot
        compress zstd
        prune-backups keep-last=3
        enabled 1
```

## La rétention

| Option | Garde |
|---|---|
| `keep-last=N` | Les N dernières sauvegardes |
| `keep-daily=N` | La dernière de chacun des N derniers jours |
| `keep-weekly=N` | La dernière de chacune des N dernières semaines |
| `keep-monthly=N`, `keep-yearly=N` | Même principe par mois, par an |

Les options s'appliquent dans cet ordre, chacune ne considérant que les sauvegardes plus anciennes que celles déjà retenues. `keep-daily=7,keep-weekly=4,keep-monthly=6` garde ainsi une semaine au jour près, un mois à la semaine près, six mois au mois près. Une sauvegarde marquée **protégée** n'est jamais supprimée par la rétention.

## Restaurer

```bash
qmrestore /var/lib/vz/dump/vzdump-qemu-110-....vma.zst 150     # restaure sous un nouvel ID
pct restore 250 local:backup/vzdump-lxc-200-....tar.zst
qmrestore ... 110 --force 1                                     # écrase la VM 110 existante
```

> [!tip] Restaurer sous un nouvel identifiant pour tester
> Restaurer sous un VMID libre permet de vérifier une sauvegarde sans toucher à la VM en production. Penser à déconnecter la carte réseau de la copie avant de la démarrer : elle a la même IP et le même nom d'hôte que l'original.

## La règle 3-2-1

| | Signification |
|---|---|
| **3** copies | La production + deux sauvegardes |
| **2** supports | Deux supports différents (disque du nœud, serveur de sauvegarde, bande…) |
| **1** hors site | Une copie ailleurs : incendie, vol, rançongiciel |

> [!warning] Une sauvegarde sur la machine qu'elle protège ne protège presque rien
> Une sauvegarde rangée sur le disque local du nœud disparaît avec lui (panne de disque, erreur de manipulation, chiffrement par un rançongiciel). Elle dépanne pour une suppression accidentelle, pas pour une panne. La sauvegarde principale doit vivre sur une **autre machine**.

Une sauvegarde jamais restaurée n'est qu'une hypothèse : tester régulièrement une restauration complète.

## Prérequis & suite

- [[Proxmox VE — Index des fiches]] ← retour à l'index du module
- [[Proxmox VE 07 — Pare-feu]] ← fiche précédente du module
- [[PBS 01 — Principe, chunks & déduplication]] ← suite : sauvegardes incrémentales et dédupliquées avec Proxmox Backup Server

Sources : [Proxmox VE — Backup and Restore](https://pve.proxmox.com/pve-docs/chapter-vzdump.html)
