#devops #pbs #sauvegardes #déduplication

## Qu'est-ce que Proxmox Backup Server

Proxmox Backup Server (PBS) est un serveur de sauvegarde, distribué comme une installation Debian à part (ou ajoutable sur un Debian existant). Il sauvegarde les VM et conteneurs de Proxmox VE, mais aussi des machines physiques via son client (`proxmox-backup-client`).

| Élément | Détail |
|---|---|
| Interface web et API | `https://<serveur>:8007` |
| Administration | `proxmox-backup-manager` sur le serveur |
| Client | `proxmox-backup-client` (hôtes Linux), intégré à Proxmox VE |
| Configuration | `/etc/proxmox-backup/` |

> [!info] Un serveur séparé de la production
> PBS n'a d'intérêt que sur une **autre machine** que celle qu'il protège : si le nœud Proxmox tombe, les sauvegardes doivent survivre. Il peut tourner sur un vieux matériel tant que le disque est fiable.

## Le découpage en morceaux (*chunks*)

PBS ne stocke pas des archives : il découpe chaque sauvegarde en **morceaux**, identifiés par l'empreinte SHA-256 de leur contenu.

| Type de donnée | Découpage | Index |
|---|---|---|
| Disque de VM (image) | Morceaux de **taille fixe** (4 Mio) | `.fidx` |
| Fichiers (conteneur, hôte) | Morceaux de **taille variable**, coupés par empreinte glissante | `.didx` |

Les morceaux sont rangés dans `<datastore>/.chunks/`, répartis dans 65 536 sous-dossiers (`0000` à `ffff`) selon le début de leur empreinte. Une sauvegarde n'est plus qu'un **index** : la liste ordonnée des morceaux nécessaires pour reconstituer les données, plus un manifeste.

## La déduplication

Deux morceaux identiques ont la même empreinte : ils ne sont stockés **qu'une fois**, quel que soit le nombre de sauvegardes ou de VM qui les contiennent.

```text
Sauvegarde du lundi  : [A][B][C][D]
Sauvegarde du mardi  : [A][B][E][D]   ← seul E est nouveau
Stocké sur le disque : A B C D E      ← 5 morceaux pour 2 sauvegardes « complètes »
```

Chaque sauvegarde reste **complète** du point de vue de la restauration (elle référence tous ses morceaux), mais ne coûte en place que ce qui a changé. Dix VM installées à partir du même système partagent aussi une grande partie de leurs morceaux.

> [!example] Ordre de grandeur
> Une VM dont le disque virtuel fait 60 Go, mais dont seule une partie est réellement utilisée et compressible, peut n'occuper que quelques Go dès la première sauvegarde : les blocs vides ne produisent qu'un seul morceau, et chaque morceau est compressé (zstd). Les sauvegardes suivantes n'ajoutent que les morceaux modifiés.

## L'incrémental côté client : le *dirty bitmap*

Pour une VM, Proxmox VE tient à jour un **dirty bitmap** : la liste des blocs du disque modifiés depuis la dernière sauvegarde. À la sauvegarde suivante, seuls ces blocs sont lus et envoyés. Une sauvegarde qui prenait plusieurs minutes peut alors durer quelques secondes.

> [!warning] Le bitmap est perdu à l'arrêt de la VM
> Le dirty bitmap vit dans le processus QEMU. Après un arrêt complet de la VM (ou une migration, ou une mise à jour de QEMU suivie d'un redémarrage), la sauvegarde suivante relit tout le disque. Elle reste dédupliquée côté serveur (rien de neuf n'est réellement stocké), mais elle dure aussi longtemps que la première.

Pour les fichiers, le client télécharge la liste des morceaux de la sauvegarde précédente et n'envoie que ceux que le serveur n'a pas.

## Chiffrement et intégrité

- Les échanges client-serveur passent toujours par **TLS**.
- Les sauvegardes peuvent être **chiffrées côté client** (AES-256-GCM) : le serveur ne voit alors jamais les données en clair. La clé doit être conservée à part (`proxmox-backup-client key paperkey` en produit une version imprimable) : sans elle, la sauvegarde est irrécupérable.
- Chaque morceau a une empreinte : PBS peut **vérifier** que les données n'ont pas été altérées sur le disque (voir [[PBS 02 — Datastores & maintenance]]).

## Vocabulaire des sauvegardes

| Terme | Exemple |
|---|---|
| Type | `vm`, `ct`, `host` |
| Groupe | `vm/110` : toutes les sauvegardes de la VM 110 |
| Instantané (*snapshot*) | `vm/110/2026-12-30T00:30:00Z` : une sauvegarde précise (heure UTC) |
| Espace de noms (*namespace*) | Sous-dossier d'un datastore, pour séparer des clusters ou des clients et leurs droits |

## Prérequis & suite

- [[PBS — Index des fiches]] ← retour à l'index du module
- [[Proxmox VE 08 — Sauvegardes avec vzdump]] ← prérequis : sauvegarde classique, modes, rétention
- [[PBS 02 — Datastores & maintenance]] ← suite

Sources : [Proxmox Backup Server — Introduction](https://pbs.proxmox.com/docs/introduction.html) · [Technical Overview](https://pbs.proxmox.com/docs/technical-overview.html) · [Terminology](https://pbs.proxmox.com/docs/terminology.html)
