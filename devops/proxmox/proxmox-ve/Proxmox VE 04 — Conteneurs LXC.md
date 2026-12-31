#devops #proxmox #lxc #conteneurs

## Télécharger un modèle

Un conteneur LXC se crée à partir d'un **modèle** : une archive d'un système Linux minimal (Debian, Alpine, Ubuntu…).

```bash
pveam update                                  # actualiser la liste des modèles
pveam available --section system              # modèles disponibles
pveam download local debian-13-standard_13.1-2_amd64.tar.zst   # nom exact : voir pveam available
pveam list local                              # modèles déjà téléchargés
```

## Créer et utiliser un conteneur

```bash
pct create 200 local:vztmpl/debian-13-standard_13.1-2_amd64.tar.zst \
  --hostname dns1 --memory 512 --swap 512 --cores 1 \
  --rootfs local-lvm:8 \
  --net0 name=eth0,bridge=vmbr0,ip=10.0.0.53/24,gw=10.0.0.1 \
  --unprivileged 1 --features nesting=1 \
  --ssh-public-keys ~/.ssh/id_ed25519.pub \
  --onboot 1
pct start 200
pct enter 200          # shell root dans le conteneur, sans SSH
```

```bash
pct list ; pct config 200
pct exec 200 -- apt update      # commande ponctuelle
pct shutdown 200 ; pct stop 200
```

La configuration est dans `/etc/pve/lxc/200.conf`. Les identifiants sont partagés avec les VM : un VMID ne sert qu'une fois dans le cluster.

## Privilégié ou non privilégié

| | Non privilégié (défaut) | Privilégié |
|---|---|---|
| `root` du conteneur | Correspond à un utilisateur sans droits sur l'hôte (UID décalé, 100000+) | Est le vrai `root` de l'hôte |
| Évasion du conteneur | Arrive sur un compte sans pouvoir | Arrive en `root` sur l'hôte |
| Compatibilité | Quelques limites (montages NFS, certains périphériques) | Tout fonctionne |

> [!warning] Un conteneur privilégié, c'est `root` sur l'hôte
> La documentation réserve les conteneurs privilégiés aux « environnements de confiance ». Pour un service exposé, toujours non privilégié. Le mécanisme de décalage d'UID est celui des *user namespaces* (voir [[Docker 11 — Sous le capot (namespaces, cgroups, seccomp)]]).

> [!info] `nesting=1` pour systemd et Docker
> Les systèmes récents (systemd) ont besoin de l'option `nesting` pour fonctionner normalement. Elle est aussi nécessaire pour faire tourner Docker *dans* un conteneur LXC, une pratique courante mais fragile : beaucoup préfèrent une VM dédiée à Docker.

## Partager un dossier de l'hôte

```bash
pct set 200 -mp0 /srv/partage,mp=/mnt/partage            # montage « bind » d'un dossier
pct set 200 -mp1 local-lvm:20,mp=/var/lib/donnees        # volume géré par Proxmox
```

> [!warning] Les montages bind ne sont jamais sauvegardés
> `vzdump` ignore les montages bind et les périphériques. Un volume géré par Proxmox (`mp1` ci-dessus) n'est inclus que si l'option `backup=1` est posée dessus. Les données d'un montage bind doivent être sauvegardées autrement.

Dans un conteneur non privilégié, les fichiers d'un montage bind appartiennent, vus de l'intérieur, à `nobody`, à cause du décalage d'UID : il faut ajuster les droits sur l'hôte (UID 100000 + UID interne) ou configurer un `idmap`.

## VM ou LXC : comment choisir

| Choisir une VM si… | Choisir un LXC si… |
|---|---|
| L'OS n'est pas Linux | Service Linux simple (DNS, proxy, petite base) |
| L'isolation doit être forte (service exposé, code non fiable) | Les ressources sont comptées |
| La migration à chaud est nécessaire | Accès simple à un périphérique (GPU pour du transcodage) |
| On veut faire tourner Docker sereinement | Démarrage et sauvegarde rapides importent |

## Prérequis & suite

- [[Proxmox VE — Index des fiches]] ← retour à l'index du module
- [[Proxmox VE 03 — Machines virtuelles]] ← fiche précédente du module
- [[Conteneurs — Moteurs]] ← complément : LXC parmi les autres moteurs de conteneurs
- [[Proxmox VE 05 — Stockage]] ← suite

Sources : [Proxmox VE — Proxmox Container Toolkit](https://pve.proxmox.com/pve-docs/chapter-pct.html)
