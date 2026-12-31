#devops #pbs #sauvegardes #stockage

## Le datastore

Un **datastore** est un dossier où PBS range morceaux et index. Il se crée sur un système de fichiers `ext4`, `xfs` ou `zfs` (il doit supporter plus de 65 536 sous-dossiers par dossier). La configuration est dans `/etc/proxmox-backup/datastore.cfg`.

```bash
proxmox-backup-manager disk list                          # disques vus par PBS
proxmox-backup-manager disk smart-attributes sdb          # santé SMART

# Formater un disque vierge et en faire un datastore en une commande
proxmox-backup-manager disk fs create sauvegardes --disk sdb --filesystem ext4 --add-datastore true
# → monté (par UUID) dans /mnt/datastore/sauvegardes

# Ou déclarer un datastore sur un dossier existant
proxmox-backup-manager datastore create sauvegardes /mnt/disque/sauvegardes
proxmox-backup-manager datastore list
```

> [!warning] Identifier le disque avant toute commande destructive
> `disk fs create` et `disk initialize` effacent le disque. Vérifier modèle et numéro de série (`ls -l /dev/disk/by-id/`) plutôt que de se fier à `sdb`, qui peut désigner un autre disque après un redémarrage ou un branchement USB.

> [!info] Disque mécanique et SMR
> Un HDD convient pour des sauvegardes, mais la vérification et le nettoyage lisent énormément de petits fichiers : ils sont lents sur disque mécanique, et plus encore sur un disque **SMR** (pistes qui se chevauchent, écritures aléatoires très lentes). Acceptable pour un petit volume, à éviter pour un gros datastore.

`datastore remove` retire seulement la déclaration : les données restent sur le disque.

## Les trois tâches de maintenance

| Tâche | Ce qu'elle fait | Libère de la place ? |
|---|---|---|
| **Prune** (élagage) | Décide quelles sauvegardes garder selon la rétention, supprime les index des autres | **Non** |
| **Garbage collection** (GC) | Supprime les morceaux qu'aucun index ne référence plus | **Oui** |
| **Verify** | Relit les morceaux et contrôle leur empreinte | Non, détecte la corruption |

> [!warning] Le prune seul ne libère rien
> Supprimer des sauvegardes (prune) ne fait que retirer des index. Les morceaux restent sur le disque jusqu'au passage du **garbage collection**. Un datastore plein après un prune n'est pas un bug : il faut lancer la GC.

### Prune

Mêmes options de rétention que vzdump (voir [[Proxmox VE 08 — Sauvegardes avec vzdump]]) : `keep-last`, `keep-hourly`, `keep-daily`, `keep-weekly`, `keep-monthly`, `keep-yearly`, appliquées dans cet ordre. Les semaines sont des semaines ISO (commençant le lundi).

```bash
proxmox-backup-manager prune-job create quotidien --store sauvegardes \
  --schedule daily --keep-daily 7 --keep-weekly 4 --keep-monthly 6
proxmox-backup-manager prune-job list
```

> [!tip] Une seule autorité de rétention
> Si PBS a sa propre rétention, laisser la tâche de sauvegarde côté Proxmox VE sans rétention (« garder toutes ») évite que deux règles contradictoires suppriment des sauvegardes. L'interface de PBS propose un simulateur de rétention pour vérifier ce qui sera gardé.

### Garbage collection

La GC procède en deux phases :

1. **Marquage** : lit tous les index et met à jour la date d'accès (*atime*) de chaque morceau référencé.
2. **Balayage** : supprime les morceaux dont la date d'accès est plus ancienne que la limite.

La limite est fixée à **24 h 05 min** avant le début de la GC (ou au début de la plus ancienne sauvegarde en cours). Les morceaux plus récents sont listés comme *Pending removals* et seront supprimés au passage suivant : un datastore ne se vide donc jamais immédiatement.

```bash
proxmox-backup-manager garbage-collection start sauvegardes
proxmox-backup-manager garbage-collection status sauvegardes
proxmox-backup-manager datastore update sauvegardes --gc-schedule 'daily'
```

### Verify

```bash
proxmox-backup-manager verify sauvegardes
```

La documentation conseille une vérification régulière des nouvelles sauvegardes, et une revérification complète au moins mensuelle. Sur des sauvegardes chiffrées côté client, le serveur ne peut faire qu'un contrôle partiel (CRC), faute de clé.

## Hors site : synchronisation

Une **tâche de synchronisation** copie un datastore vers (ou depuis) un autre PBS, distant. Seuls les morceaux nouveaux traversent le réseau. C'est la façon d'obtenir la copie hors site de la règle 3-2-1 ; l'autre option prévue par PBS est la sauvegarde sur bande.

## Prérequis & suite

- [[PBS — Index des fiches]] ← retour à l'index du module
- [[PBS 01 — Principe, chunks & déduplication]] ← fiche précédente du module
- [[PBS 03 — Accès, jetons & intégration à Proxmox VE]] ← suite

Sources : [Proxmox Backup Server — Backup Storage](https://pbs.proxmox.com/docs/storage.html) · [Maintenance Tasks](https://pbs.proxmox.com/docs/maintenance.html)
