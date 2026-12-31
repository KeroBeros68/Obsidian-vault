#devops #pbs #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **ACL** | Association d'un chemin (`/datastore/<nom>`), d'un utilisateur ou jeton, et d'un rôle. Voir [[PBS 03 — Accès, jetons & intégration à Proxmox VE]]. |
| **Chunk (morceau)** | Bloc de données identifié par l'empreinte SHA-256 de son contenu, stocké une seule fois. Voir [[PBS 01 — Principe, chunks & déduplication]]. |
| **Datastore** | Dossier où PBS range les morceaux et les index des sauvegardes. |
| **DatastoreBackup** | Rôle qui permet de sauvegarder et de restaurer ses propres sauvegardes, sans pouvoir en supprimer. |
| **Déduplication** | Stockage unique des morceaux identiques, quel que soit le nombre de sauvegardes qui les contiennent. |
| **Dirty bitmap** | Liste, tenue par QEMU, des blocs d'un disque de VM modifiés depuis la dernière sauvegarde ; perdue à l'arrêt de la VM. |
| **Empreinte (fingerprint)** | Empreinte du certificat TLS de PBS, que Proxmox VE doit connaître pour lui faire confiance. |
| **Garbage collection** | Tâche qui supprime les morceaux plus référencés par aucun index ; seule à libérer de l'espace. Voir [[PBS 02 — Datastores & maintenance]]. |
| **Groupe de sauvegarde** | Ensemble des sauvegardes d'un même invité ou hôte (`vm/110`). |
| **Index (`.fidx` / `.didx`)** | Liste ordonnée des morceaux qui constituent un fichier sauvegardé, à taille fixe (disques) ou dynamique (fichiers). |
| **Instantané (snapshot)** | Une sauvegarde précise d'un groupe, horodatée en UTC (`vm/110/2026-12-30T00:30:00Z`). |
| **Jeton d'API** | Identifiant `utilisateur@royaume!nom` avec un secret affiché une seule fois ; ses droits sont l'intersection des siens et de ceux de son utilisateur. |
| **Namespace** | Sous-division d'un datastore, pour séparer des sources de sauvegarde et leurs droits. |
| **Prune (élagage)** | Tâche qui applique la rétention en supprimant les index des sauvegardes à ne pas garder, sans libérer d'espace. |
| **Royaume (realm)** | Source d'authentification d'un utilisateur : `pam`, `pbs`, LDAP, AD, OpenID. |
| **Tâche de synchronisation** | Copie d'un datastore vers ou depuis un autre PBS, en ne transférant que les morceaux nouveaux. |
| **Verify** | Tâche qui relit les morceaux et contrôle leur empreinte pour détecter la corruption. |
