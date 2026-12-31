#devops #proxmox #vm #kvm #qemu

## Créer une VM en ligne de commande

L'assistant de l'interface web (*Create VM*) fait la même chose que `qm create`. Chaque VM a un identifiant numérique (**VMID**, à partir de 100), unique dans tout le cluster.

```bash
qm create 110 --name web1 --ostype l26 \
  --memory 2048 --cores 2 --cpu x86-64-v2-AES \
  --scsihw virtio-scsi-single --scsi0 local-lvm:32,iothread=1,discard=on \
  --net0 virtio,bridge=vmbr0 \
  --ide2 local:iso/debian-13-netinst.iso,media=cdrom \
  --boot order=scsi0\;ide2 \
  --agent enabled=1 --onboot 1
qm start 110
```

La configuration est un simple fichier texte : `/etc/pve/qemu-server/110.conf`.

```bash
qm list                      # VM du nœud et leur état
qm config 110                # configuration d'une VM
qm set 110 --memory 4096     # modifier (certains changements demandent un arrêt)
qm shutdown 110              # arrêt propre (ACPI ou agent invité)
qm stop 110                  # arrêt brutal, équivalent à couper le courant
```

## Les choix matériels qui comptent

| Réglage | Recommandation | Pourquoi |
|---|---|---|
| Contrôleur disque | **VirtIO SCSI single** + `iothread=1` | Pilote paravirtualisé, un fil d'E/S par disque. VirtIO Block est dépassé |
| Carte réseau | **VirtIO** | Bien plus rapide qu'une carte émulée (e1000) |
| `discard=on` | Activé sur stockage fin | Le TRIM de l'invité libère réellement l'espace sur l'hôte |
| Format de disque | `raw` sur LVM/ZFS, `qcow2` possible sur un stockage fichier | Seul `qcow2` apporte instantanés et allocation fine sur un dossier simple |
| Type de machine | `i440fx` (défaut) ; `q35` pour le passthrough PCIe | `q35` émule un chipset moderne avec PCIe natif |

Les invités Linux récents embarquent les pilotes VirtIO. Pour Windows, il faut monter l'ISO `virtio-win` pendant l'installation.

## Le type de CPU : performance contre migration

| Type | Effet |
|---|---|
| `host` | La VM voit exactement le processeur physique : performances maximales |
| `x86-64-v2-AES` (défaut de l'interface) | Jeu d'instructions commun à tous les processeurs x86 récents |

> [!warning] `host` bloque la migration à chaud vers un autre processeur
> Une VM lancée en `host` utilise les instructions spécifiques du CPU de son nœud. La migrer à chaud vers un nœud au CPU différent la ferait planter : Proxmox refuse, ou la VM se fige. Entre processeurs de **fabricants différents** (Intel et AMD), la migration à chaud n'est de toute façon pas garantie, même avec un type générique : prévoir une migration à froid (VM arrêtée). Voir [[Proxmox VE 06 — Cluster & quorum]].

## L'agent invité QEMU

```bash
# dans la VM
apt install qemu-guest-agent
systemctl enable --now qemu-guest-agent
# sur l'hôte : option activée (--agent enabled=1), puis arrêt/démarrage complet de la VM
```

| Sans agent | Avec agent |
|---|---|
| Arrêt par signal ACPI, parfois ignoré | Arrêt propre demandé à l'OS |
| IP de la VM inconnue de l'interface | IP affichées dans le résumé |
| Sauvegarde à chaud d'un disque en cours d'écriture | `fs-freeze` / `fs-thaw` : systèmes de fichiers figés pendant l'instantané |

```bash
qm agent 110 ping                        # l'agent répond-il ?
qm guest exec 110 -- uname -a            # exécuter une commande dans la VM
qm guest cmd 110 network-get-interfaces  # IP vues depuis l'invité
```

> [!info] Pourquoi l'agent compte pour les sauvegardes
> En mode *snapshot*, la sauvegarde copie le disque pendant que la VM tourne. Sans gel des systèmes de fichiers, une base de données peut être saisie au milieu d'une écriture. L'agent rend la sauvegarde cohérente au niveau du système de fichiers (voir [[Proxmox VE 08 — Sauvegardes avec vzdump]]).

## Démarrage automatique et ordre

```bash
qm set 110 --onboot 1
qm set 110 --startup order=1,up=30     # démarre en premier, attend 30 s avant la suivante
```

`onboot` relance la VM au démarrage du nœud. L'ordre sert quand un service en attend un autre (DNS avant les applications qui l'utilisent). À l'arrêt, l'ordre est inversé.

## Modèles et clones

```bash
qm template 9000                          # transforme la VM 9000 en modèle (lecture seule)
qm clone 9000 120 --name web2             # clone lié : instantané, dépend du modèle
qm clone 9000 121 --name web3 --full      # clone complet : copie indépendante
```

| Clone lié | Clone complet |
|---|---|
| Créé en une seconde, ne stocke que les différences | Copie intégrale, plus long |
| Le modèle ne peut plus être supprimé | Indépendant du modèle |
| Même stockage que le modèle | Stockage et format au choix |

Un clone reçoit une nouvelle adresse MAC. Combiné à cloud-init, un modèle permet de créer une VM prête à l'emploi (utilisateur, clé SSH, IP) en une commande.

## Prérequis & suite

- [[Proxmox VE — Index des fiches]] ← retour à l'index du module
- [[Proxmox VE 02 — Dépôts & mises à jour]] ← fiche précédente du module
- [[Proxmox VE 05 — Stockage]] ← complément : où vivent les disques des VM
- [[Proxmox VE 04 — Conteneurs LXC]] ← suite

Sources : [Proxmox VE — QEMU/KVM Virtual Machines](https://pve.proxmox.com/pve-docs/chapter-qm.html) · [qm(1)](https://pve.proxmox.com/pve-docs/qm.1.html)
