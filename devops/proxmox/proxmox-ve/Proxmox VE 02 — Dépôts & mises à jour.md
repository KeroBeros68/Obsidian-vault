#devops #proxmox #apt #mises-à-jour

## Les dépôts de paquets

Proxmox VE 9 repose sur Debian 13 (*trixie*). Ses dépôts sont décrits au format **deb822**, dans des fichiers `.sources` sous `/etc/apt/sources.list.d/` :

| Fichier | Dépôt | Accès |
|---|---|---|
| `debian.sources` | Debian (main, updates, security) | Libre |
| `pve-enterprise.sources` | Proxmox *enterprise* — paquets les plus éprouvés | Abonnement requis |
| `proxmox.sources` | Proxmox *no-subscription* — recommandé hors production | Libre |
| `ceph.sources` | Ceph (enterprise ou no-subscription) | Selon le dépôt |

Le dépôt *enterprise* est **activé par défaut**. Sans abonnement, `apt update` échoue avec une erreur **401 Unauthorized** sur `enterprise.proxmox.com`.

```ini
# /etc/apt/sources.list.d/pve-enterprise.sources — désactivé
Types: deb
URIs: https://enterprise.proxmox.com/debian/pve
Suites: trixie
Components: pve-enterprise
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
Enabled: false
```

```ini
# /etc/apt/sources.list.d/proxmox.sources — dépôt gratuit
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

> [!warning] Un nouveau paquet Proxmox peut réactiver un dépôt enterprise
> Installer un autre produit Proxmox sur le nœud (Proxmox Backup Server, par exemple) peut ajouter son propre fichier `.sources` *enterprise*. Après toute installation de ce type, relancer `apt update` et désactiver le nouveau dépôt de la même façon (`Enabled: false`).

L'ancien format sur une ligne (`/etc/apt/sources.list`) déclenche un avertissement sur trixie. `apt modernize-sources` convertit les anciens fichiers.

## Mettre à jour : `full-upgrade`, pas `upgrade`

```bash
apt update
apt full-upgrade          # équivalent : apt dist-upgrade
```

`apt upgrade` refuse d'installer de nouveaux paquets ou d'en retirer. Or une mise à jour de Proxmox en a souvent besoin (nouveau noyau, dépendance renommée). Avec `upgrade` seul, une partie des paquets reste bloquée et le système se retrouve dans un état à moitié mis à jour.

> [!tip] Depuis l'interface web
> *Nœud → Updates* : le bouton *Refresh* lance `apt update`, *Upgrade* ouvre une console qui exécute `apt full-upgrade`. Le résultat est le même.

## Quand faut-il redémarrer

| Paquet mis à jour | Conséquence |
|---|---|
| Noyau (`proxmox-kernel-*`) | Redémarrage du nœud pour l'utiliser |
| QEMU (`pve-qemu-kvm`) | Les VM **déjà lancées** gardent l'ancien binaire jusqu'à leur arrêt complet (un redémarrage depuis l'invité ne suffit pas) |
| Services Proxmox (`pve-manager`…) | Redémarrés automatiquement par le paquet |

```bash
shutdown -r +5 "Redémarrage pour le nouveau noyau"   # différé, annulable
shutdown -c                                           # annuler
uname -r                                              # noyau en cours, après redémarrage
```

> [!warning] Redémarrer l'hôte arrête toutes ses VM
> Au redémarrage, Proxmox arrête proprement tous les invités, puis ne relance que ceux qui ont `onboot` activé (voir [[Proxmox VE 03 — Machines virtuelles]]). Si l'on administre le nœud depuis une VM qu'il héberge, la session se coupe avec elle.

## Renommer un nœud : à éviter

Le nom d'hôte apparaît dans `/etc/hosts`, dans le certificat, et surtout dans `/etc/pve/nodes/<nom>/` où sont rangées les configurations des invités. Après un renommage, l'ancien dossier reste et le nœud apparaît en double dans l'interface (« nœud fantôme ») : il faut y déplacer les configurations puis supprimer l'ancien dossier. Mieux vaut choisir le nom définitif **avant** l'installation, en minuscules, sans caractères spéciaux. Dans un cluster, un nœud ne se renomme plus du tout.

La politique générale des mises à jour (fréquence, fenêtres, retour arrière) est traitée dans [[Operations 03 — Patch management]].

## Prérequis & suite

- [[Proxmox VE — Index des fiches]] ← retour à l'index du module
- [[Proxmox VE 01 — Qu'est-ce que Proxmox VE]] ← fiche précédente du module
- [[Operations 03 — Patch management]] ← complément : organiser les mises à jour
- [[Proxmox VE 03 — Machines virtuelles]] ← suite

Sources : [Proxmox VE — Package Repositories](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html#sysadmin_package_repositories) · [System Software Updates](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html)
