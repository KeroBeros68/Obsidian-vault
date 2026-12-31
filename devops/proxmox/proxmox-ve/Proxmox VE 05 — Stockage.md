#devops #proxmox #stockage #lvm

## Un stockage, c'est un nom + un type + des contenus

Proxmox ne manipule jamais directement des chemins : il passe par des **stockages** déclarés dans `/etc/pve/storage.cfg` (partagé par tout le cluster). Chaque stockage a un identifiant, un type et la liste des **contenus** qu'il accepte.

```ini
# /etc/pve/storage.cfg — installation par défaut sur LVM
dir: local
        path /var/lib/vz
        content iso,vztmpl,backup

lvmthin: local-lvm
        thinpool data
        vgname pve
        content images,rootdir
```

| Contenu | Ce que c'est |
|---|---|
| `images` | Disques de VM |
| `rootdir` | Disques de conteneurs |
| `iso` | Images d'installation |
| `vztmpl` | Modèles de conteneurs |
| `backup` | Sauvegardes vzdump |
| `snippets` | Fichiers annexes (cloud-init, scripts de hook) |

Un volume se désigne par `<stockage>:<nom>` : `local-lvm:vm-110-disk-0`, `local:iso/debian-13-netinst.iso`.

## Les principaux types

| Type | Partagé entre nœuds | Instantanés | Usage |
|---|---|---|---|
| `dir` (dossier) | Non | Seulement en `qcow2` | ISO, modèles, sauvegardes |
| `lvmthin` | Non | Oui | Disques de VM sur un seul nœud (défaut) |
| `lvm` | Non (sauf sur SAN) | Oui | Disques épais |
| `zfspool` | Non | Oui | Disques de VM, avec compression et sommes de contrôle |
| `nfs`, `cifs` | **Oui** | Seulement en `qcow2` | Stockage partagé simple, ISO, sauvegardes |
| `rbd` (Ceph) | **Oui** | Oui | Stockage distribué pour la haute disponibilité |
| `pbs` | Oui | — | Sauvegardes vers Proxmox Backup Server ([[PBS — Index des fiches]]) |

**Partagé** signifie que tous les nœuds voient les mêmes données : une VM peut alors migrer sans copier son disque.

## LVM-thin : l'allocation fine

Sur un pool *thin*, un disque virtuel de 100 Go n'occupe sur le disque physique que ce que la VM a réellement écrit. On peut donc donner à l'ensemble des VM plus d'espace qu'il n'en existe : c'est le **sur-provisionnement**.

> [!warning] Un pool thin plein bloque toutes les VM qui l'utilisent
> Si le pool atteint 100 %, chaque VM qui tente d'écrire reçoit une erreur d'E/S : systèmes de fichiers en lecture seule, bases de données corrompues, et ce pour **toutes** les VM du pool à la fois. Surveiller le taux de remplissage (`lvs`, colonne `Data%`), et activer `discard=on` sur les disques pour que l'espace libéré dans les invités soit rendu au pool.

```bash
pvesm status                       # stockages, type, espace utilisé et disponible
pvesm list local-lvm               # volumes d'un stockage
lvs                                # pools thin : remplissage données et métadonnées
```

## Ajouter un stockage

```bash
pvesm add nfs nas-iso --server 10.0.0.30 --export /volume1/iso --content iso,vztmpl
pvesm add dir sauvegardes-usb --path /mnt/usb --content backup --is_mountpoint yes
pvesm set nas-iso --disable 1      # désactiver temporairement
pvesm remove nas-iso               # retire la déclaration, sans effacer les données
```

> [!tip] `is_mountpoint` pour un disque externe
> Sans cette option, si le disque n'est pas monté, Proxmox écrit les sauvegardes dans le dossier vide `/mnt/usb`… c'est-à-dire sur le disque système, qu'elles finissent par remplir. Avec `is_mountpoint yes`, le stockage est marqué indisponible tant que rien n'est monté. Monter le disque par UUID dans `/etc/fstab`, car son nom (`/dev/sdb`) peut changer d'un démarrage à l'autre.

> [!warning] Ne jamais déclarer deux fois le même emplacement
> Deux identifiants de stockage pointant vers le même dossier ou le même pool font que Proxmox voit chaque disque en double et peut supprimer un volume qu'il croit orphelin.

## Prérequis & suite

- [[Proxmox VE — Index des fiches]] ← retour à l'index du module
- [[Proxmox VE 04 — Conteneurs LXC]] ← fiche précédente du module
- [[Docker 13 — Volumes réseau & plugins (NFS, CIFS, SSHFS)]] ← complément : NFS et CIFS vus côté conteneurs
- [[Proxmox VE 06 — Cluster & quorum]] ← suite

Sources : [Proxmox VE — Storage](https://pve.proxmox.com/pve-docs/chapter-pvesm.html)
