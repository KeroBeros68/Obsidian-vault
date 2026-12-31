#devops #proxmox #virtualisation #hyperviseur

## Une plateforme de virtualisation complète

Proxmox VE (*Virtual Environment*) est une distribution Linux, basée sur Debian, qui transforme une machine en **hyperviseur**. Elle fait tourner deux types d'invités, gérés depuis une même interface web :

| Invité | Technologie | Noyau | Usage typique |
|---|---|---|---|
| **Machine virtuelle (VM)** | KVM + QEMU | Le sien, complet | N'importe quel OS (Linux, Windows, BSD), isolation forte |
| **Conteneur système** | LXC | Celui de l'hôte, partagé | Services Linux légers, démarrage en secondes |

Proxmox VE est libre (AGPLv3). L'abonnement payant donne accès au dépôt *enterprise*, plus testé, et au support. Sans lui, tout fonctionne avec le dépôt *no-subscription* (voir [[Proxmox VE 02 — Dépôts & mises à jour]]).

> [!info] Hyperviseur de type 1… sur un Linux complet
> KVM est un module du noyau Linux : l'hôte Proxmox *est* l'hyperviseur, sans couche intermédiaire (type 1, comme VMware ESXi). Mais c'est aussi un Debian ordinaire, administrable en SSH avec `apt`, `systemctl` et tous les outils habituels.

## VM ou conteneur : la différence qui compte

```text
     Machine virtuelle                 Conteneur LXC
┌──────────────────────────┐    ┌──────────────────────────┐
│ Application              │    │ Application              │
│ Noyau invité             │    │ (pas de noyau propre)    │
│ Matériel virtuel (QEMU)  │    │                          │
├──────────────────────────┤    ├──────────────────────────┤
│ KVM, noyau de l'hôte     │    │ Noyau de l'hôte          │
│                          │    │ (namespaces, cgroups)    │
└──────────────────────────┘    └──────────────────────────┘
```

| | VM | LXC |
|---|---|---|
| Isolation | Forte : une faille du noyau invité reste dans la VM | Moindre : une faille du noyau touche l'hôte |
| Ressources | RAM du noyau invité en plus, disque virtuel complet | Quasi nulles en plus de l'application |
| Systèmes possibles | Tous | Linux uniquement |
| Accès au matériel (GPU…) | Passthrough PCI, plus complexe | Simple partage de périphérique |
| Migration à chaud | Oui | Non (redémarrage du conteneur) |

Les mécanismes d'isolation d'un conteneur (namespaces, cgroups) sont détaillés dans [[Conteneurs — Généralités]]. Un conteneur LXC est un **conteneur système** : il démarre un init complet, comme une petite machine. Ce n'est pas un conteneur d'application comme Docker (voir [[Conteneurs — Moteurs]]).

## Architecture d'un nœud

| Élément | Rôle |
|---|---|
| Interface web | `https://<ip-du-nœud>:8006`, compte `root` (royaume PAM) |
| `pveproxy`, `pvedaemon` | API REST derrière l'interface web et la CLI |
| `pmxcfs` | Système de fichiers de configuration monté sur `/etc/pve` |
| `qm`, `pct`, `pvesm`, `pvecm`… | Outils en ligne de commande (VM, conteneurs, stockage, cluster) |

Toute la configuration (VM, stockages, pare-feu, tâches de sauvegarde) vit sous **`/etc/pve`**, sous forme de fichiers texte. Dans un cluster, ce dossier est répliqué sur tous les nœuds (voir [[Proxmox VE 06 — Cluster & quorum]]).

```bash
pveversion            # version de Proxmox VE
pveversion -v         # versions de tous les composants (noyau, QEMU, LXC…)
ls /etc/pve           # configuration : qemu-server/, lxc/, storage.cfg, firewall/…
```

> [!tip] Le certificat de l'interface est auto-signé
> Le navigateur affiche un avertissement à la première connexion sur le port 8006 : c'est normal sur un réseau local. Vérifier l'empreinte du certificat la première fois, comme pour une clé d'hôte SSH.

## Prérequis & suite

- [[Proxmox VE — Index des fiches]] ← retour à l'index du module
- [[Conteneurs — Généralités]] ← prérequis : virtualisation vs conteneurs, namespaces, cgroups
- [[Proxmox VE 02 — Dépôts & mises à jour]] ← suite

Sources : [Proxmox VE Administration Guide — Introduction](https://pve.proxmox.com/pve-docs/pve-admin-guide.html) · [Proxmox Container Toolkit](https://pve.proxmox.com/pve-docs/chapter-pct.html)
