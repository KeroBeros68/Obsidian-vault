#devops #pbs #pièges #erreurs #debugging

## 🪤 Piège 1 — Attendre de la place après un prune

> [!warning] Le prune ne supprime que des index
> Les morceaux restent sur le disque jusqu'au passage du garbage collection, et ceux de moins de 24 h 05 min attendent la GC suivante. Planifier une GC régulière. Voir [[PBS 02 — Datastores & maintenance]].

---

## 🪤 Piège 2 — Perdre le secret du jeton

> [!warning] Affiché une seule fois
> PBS n'en garde qu'une empreinte. Le noter immédiatement dans un gestionnaire de secrets ; s'il est perdu, supprimer le jeton et en recréer un. Voir [[PBS 03 — Accès, jetons & intégration à Proxmox VE]].

---

## 🪤 Piège 3 — Donner le rôle au jeton seulement

```bash
proxmox-backup-manager acl update /datastore/sauvegardes DatastoreBackup --auth-id 'sauvegarde@pbs!pve'   # ❌ seul
proxmox-backup-manager acl update /datastore/sauvegardes DatastoreBackup --auth-id sauvegarde@pbs         # ✅ aussi
```

> [!tip] Intersection des droits
> Les droits effectifs d'un jeton sont l'intersection des siens et de ceux de son utilisateur. Vérifier avec `user permissions`.

---

## 🪤 Piège 4 — `!` non protégé dans le shell

```bash
--auth-id sauvegarde@pbs!pve      # ❌ bash tente une expansion d'historique
--auth-id 'sauvegarde@pbs!pve'    # ✅
```

---

## 🪤 Piège 5 — Ajouter le stockage dans Proxmox VE avant les ACL

> [!tip] Correction
> Utilisateur, jeton, ACL pour les deux, empreinte du certificat : **puis** `pvesm add pbs`. Sans cela, l'ajout échoue sur une erreur de permission peu explicite.

---

## 🪤 Piège 6 — Donner `DatastoreAdmin` à l'hyperviseur

> [!warning] Un hyperviseur compromis peut effacer l'historique
> Avec un rôle qui permet de supprimer des sauvegardes, un rançongiciel sur le nœud Proxmox peut détruire aussi les sauvegardes. `DatastoreBackup` suffit ; la rétention reste gérée par PBS.

---

## 🪤 Piège 7 — Formater le mauvais disque

> [!warning] `disk fs create` efface tout
> Identifier le disque par modèle et numéro de série (`/dev/disk/by-id/`), jamais par `sdb` seul. Voir [[PBS 02 — Datastores & maintenance]].

---

## 🪤 Piège 8 — Perdre la clé de chiffrement client

> [!warning] Sauvegarde irrécupérable
> Une sauvegarde chiffrée côté client ne se restaure qu'avec sa clé. En garder une copie hors du serveur (`proxmox-backup-client key paperkey`). Voir [[PBS 01 — Principe, chunks & déduplication]].

---

## 🪤 Piège 9 — PBS sur la même machine que la production

> [!warning] Il ne protège pas d'une panne de cette machine
> PBS doit tourner sur un autre matériel que les VM qu'il sauvegarde, et une copie hors site (synchronisation vers un autre PBS) complète la règle 3-2-1.

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Pas de place après un prune | Garbage collection planifiée |
| Secret du jeton perdu | Le noter tout de suite, sinon recréer le jeton |
| Rôle donné au jeton seul | ACL pour l'utilisateur **et** le jeton |
| `!` non protégé | Apostrophes autour de l'identifiant |
| Stockage ajouté avant les ACL | ACL et empreinte d'abord |
| `DatastoreAdmin` pour l'hyperviseur | `DatastoreBackup` seulement |
| Mauvais disque formaté | Identifier par `/dev/disk/by-id/` |
| Clé de chiffrement perdue | Copie hors serveur, paperkey |
| PBS sur la machine protégée | Matériel séparé + copie hors site |
