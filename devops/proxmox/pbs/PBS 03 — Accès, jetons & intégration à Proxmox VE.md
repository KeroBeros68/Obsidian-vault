#devops #pbs #sécurité #jetons #proxmox

## Utilisateurs et royaumes

| Royaume | Comptes |
|---|---|
| `pam` | Utilisateurs Linux du serveur (dont `root@pam`, l'administrateur) |
| `pbs` | Utilisateurs propres à PBS, mot de passe stocké par PBS |
| `ldap`, `ad`, `openid` | Annuaire ou fournisseur d'identité externe |

Un utilisateur s'écrit `nom@royaume`. Un nouvel utilisateur n'a **aucun droit**.

```bash
proxmox-backup-manager user create sauvegarde@pbs
proxmox-backup-manager user list
```

## Rôles et ACL

Un droit associe un **chemin**, un **utilisateur** (ou jeton) et un **rôle**. Quelques rôles intégrés :

| Rôle | Permet |
|---|---|
| `DatastoreBackup` | Sauvegarder, et restaurer ses propres sauvegardes |
| `DatastorePowerUser` | Idem, plus élaguer ses propres sauvegardes |
| `DatastoreReader` | Lire et restaurer |
| `DatastoreAdmin` | Tout sur les datastores existants |
| `Audit` | Consultation seule |

```bash
proxmox-backup-manager acl update /datastore/sauvegardes DatastoreBackup --auth-id sauvegarde@pbs
proxmox-backup-manager acl list
```

Chemins : `/datastore` (tous), `/datastore/<nom>`, `/datastore/<nom>/<namespace>`. Les droits se propagent aux chemins inférieurs.

## Jetons d'API

Un **jeton** appartient à un utilisateur et s'écrit `utilisateur@royaume!nom-du-jeton`. C'est ce qu'on donne à une machine (Proxmox VE, un script) plutôt qu'un mot de passe : il se révoque sans toucher au compte.

```bash
proxmox-backup-manager user generate-token sauvegarde@pbs pve
# affiche le secret du jeton — une seule fois
```

> [!warning] Le secret n'est affiché qu'une fois
> PBS ne stocke qu'une empreinte du secret. S'il est perdu, il n'y a pas de récupération possible : supprimer le jeton (`user delete-token`) et en générer un nouveau.

> [!warning] Les droits d'un jeton sont une intersection
> Un jeton a ses **propres** ACL, et ses droits effectifs sont l'**intersection** de ses ACL et de celles de son utilisateur. Un jeton ne peut jamais faire plus que son utilisateur. Conséquence : donner `DatastoreBackup` au jeton seul ne suffit pas, il faut aussi le donner à l'utilisateur, sinon l'intersection est vide.

```bash
# les deux sont nécessaires
proxmox-backup-manager acl update /datastore/sauvegardes DatastoreBackup --auth-id sauvegarde@pbs
proxmox-backup-manager acl update /datastore/sauvegardes DatastoreBackup --auth-id 'sauvegarde@pbs!pve'

# vérifier les droits effectifs
proxmox-backup-manager user permissions 'sauvegarde@pbs!pve' --path /datastore/sauvegardes
```

Le `!` doit être entre apostrophes dans le shell, sinon bash l'interprète (expansion d'historique).

> [!tip] Le moindre privilège
> Pour un nœud Proxmox VE, `DatastoreBackup` suffit : il sauvegarde et restaure ses propres sauvegardes. Il ne peut pas en supprimer, ce qui limite les dégâts si le nœud est compromis (un rançongiciel sur l'hyperviseur ne peut pas effacer l'historique). L'élagage reste confié à PBS lui-même.

## Ajouter PBS comme stockage dans Proxmox VE

Le certificat de PBS est auto-signé : Proxmox VE a besoin de son **empreinte** pour lui faire confiance.

```bash
# sur PBS
proxmox-backup-manager cert info | grep Fingerprint
```

```bash
# sur un nœud Proxmox VE
pvesm add pbs pbs1 --server 10.0.0.20 --datastore sauvegardes \
  --username 'sauvegarde@pbs!pve' --password '<secret du jeton>' \
  --fingerprint 'ab:cd:...:ef'
pvesm status --storage pbs1
```

Le stockage apparaît alors dans tout le cluster (il est déclaré dans `storage.cfg`) et peut être choisi comme destination d'une tâche de sauvegarde (voir [[Proxmox VE 08 — Sauvegardes avec vzdump]]).

> [!info] Ordre des opérations
> Créer l'utilisateur, le jeton et les deux ACL **avant** d'ajouter le stockage côté Proxmox VE. Sinon, l'ajout échoue sur une erreur de permission peu explicite.

Le pare-feu des deux côtés doit laisser passer le **TCP 8007** du nœud Proxmox vers PBS (voir [[Proxmox VE 07 — Pare-feu]]).

## Prérequis & suite

- [[PBS — Index des fiches]] ← retour à l'index du module
- [[PBS 02 — Datastores & maintenance]] ← fiche précédente du module
- [[Proxmox VE 05 — Stockage]] ← complément : les stockages déclarés dans Proxmox VE
- [[Secrets 01 — Le problème des secrets en clair]] ← complément : où ranger le secret d'un jeton

Sources : [Proxmox Backup Server — User Management](https://pbs.proxmox.com/docs/user-management.html) · [Proxmox VE Integration](https://pbs.proxmox.com/docs/pve-integration.html)
