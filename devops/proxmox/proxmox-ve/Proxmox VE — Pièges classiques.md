#devops #proxmox #pièges #erreurs #debugging

## 🪤 Piège 1 — `apt update` en erreur 401

```text
❌ Err: https://enterprise.proxmox.com/debian/pve trixie InRelease
     401  Unauthorized
```

> [!tip] Correction
> Sans abonnement, désactiver `pve-enterprise.sources` (`Enabled: false`) et activer le dépôt `pve-no-subscription`. Recommencer après l'installation d'un autre produit Proxmox, qui peut ajouter son propre dépôt enterprise. Voir [[Proxmox VE 02 — Dépôts & mises à jour]].

---

## 🪤 Piège 2 — `apt upgrade` au lieu de `apt full-upgrade`

```bash
apt upgrade         # ❌ laisse des paquets bloqués (nouveau noyau, dépendances renommées)
apt full-upgrade    # ✅
```

---

## 🪤 Piège 3 — Redémarrer l'hôte depuis une VM qu'il héberge

> [!warning] La session disparaît avec la VM
> Redémarrer un nœud arrête tous ses invités, y compris celui depuis lequel on travaille. Seuls les invités avec `onboot=1` repartent. Prévenir, programmer (`shutdown -r +5`) et vérifier `onboot` avant. Voir [[Proxmox VE 02 — Dépôts & mises à jour]].

---

## 🪤 Piège 4 — Type de CPU `host` puis migration à chaud

> [!warning] Migration refusée ou VM figée
> Une VM en `host` utilise les instructions du processeur de son nœud. Entre CPU différents, et a fortiori entre Intel et AMD, migrer à froid. Voir [[Proxmox VE 03 — Machines virtuelles]].

---

## 🪤 Piège 5 — Pool LVM-thin plein

```bash
lvs        # ❌ Data% à 100 : toutes les VM du pool reçoivent des erreurs d'E/S
```

> [!tip] Correction
> Surveiller le remplissage, activer `discard=on` sur les disques, ne pas sur-provisionner au-delà de ce qui est surveillé. Voir [[Proxmox VE 05 — Stockage]].

---

## 🪤 Piège 6 — Disque de sauvegarde non monté

> [!warning] Les sauvegardes remplissent le disque système
> Un stockage `dir` sur `/mnt/usb` sans `is_mountpoint yes` écrit dans le dossier vide si le disque n'est pas monté. Monter par UUID, et poser `is_mountpoint`. Voir [[Proxmox VE 05 — Stockage]].

---

## 🪤 Piège 7 — Cluster à deux nœuds sans arbitre

> [!warning] Un nœud éteint bloque l'autre
> Sans QDevice ni voix supplémentaire, la panne d'un nœud fait perdre le quorum : `/etc/pve` en lecture seule, sauvegardes en échec. Voir [[Proxmox VE 06 — Cluster & quorum]].

---

## 🪤 Piège 8 — Faire rejoindre un nœud qui a déjà des invités

> [!tip] Correction
> Le nœud qui rejoint doit être vide : sauvegarder ses invités, rejoindre, restaurer. Choisir nom et IP définitifs avant. Voir [[Proxmox VE 06 — Cluster & quorum]].

---

## 🪤 Piège 9 — Clé SSH ajoutée dans `authorized_keys` d'un nœud du cluster

> [!warning] La clé ouvre tous les nœuds
> Ce fichier est répliqué par le cluster. Pour une clé limitée à un nœud : `/root/.ssh/authorized_keys2`. Voir [[Proxmox VE 06 — Cluster & quorum]].

---

## 🪤 Piège 10 — Activer le pare-feu sans règle d'accès

```ini
[OPTIONS]
enable: 1
policy_in: DROP     # ❌ sans règle SSH / 8006 pour son poste : accès coupé
```

> [!tip] Correction
> Écrire les règles d'accès d'abord, garder une session ouverte, tester une nouvelle connexion. Préparer aussi le `host.fw` d'un nœud avant qu'il rejoigne un cluster en `DROP`. Voir [[Proxmox VE 07 — Pare-feu]].

---

## 🪤 Piège 11 — Sauvegarder sur la machine qu'on protège

> [!warning] La sauvegarde disparaît avec le nœud
> Une sauvegarde sur le disque local ne survit ni à une panne de disque ni à un rançongiciel. La sauvegarde principale va sur une autre machine (PBS, NAS), une copie hors site complète la règle 3-2-1. Voir [[Proxmox VE 08 — Sauvegardes avec vzdump]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `apt update` en 401 | Dépôt no-subscription, enterprise désactivé |
| `apt upgrade` | `apt full-upgrade` |
| Redémarrage depuis une VM hébergée | Prévenir, différer, vérifier `onboot` |
| CPU `host` et migration | Type générique, ou migration à froid |
| Pool thin plein | Surveiller `lvs`, `discard=on` |
| Disque de sauvegarde absent | `is_mountpoint yes`, montage par UUID |
| Cluster à deux nœuds | QDevice ou voix supplémentaire |
| Nœud non vide à la jonction | Sauvegarder, rejoindre, restaurer |
| Clé dans `authorized_keys` | `authorized_keys2` pour un seul nœud |
| Pare-feu sans règle d'accès | Règles d'abord, session de secours |
| Sauvegarde locale seulement | Autre machine + copie hors site |
