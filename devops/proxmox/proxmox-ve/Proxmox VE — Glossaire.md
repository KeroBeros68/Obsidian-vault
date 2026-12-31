#devops #proxmox #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **Agent invité QEMU** | Service installé dans une VM (`qemu-guest-agent`) qui permet à l'hôte de l'arrêter proprement, de lire ses IP et de figer ses systèmes de fichiers pendant une sauvegarde. Voir [[Proxmox VE 03 — Machines virtuelles]]. |
| **Clone lié** | Copie d'un modèle qui ne stocke que les différences : instantanée, mais dépendante du modèle. |
| **Conteneur non privilégié** | Conteneur LXC dont le `root` correspond à un utilisateur sans droits sur l'hôte (UID décalé). |
| **Corosync** | Couche de communication du cluster : détermine quels nœuds sont présents et calcule le quorum. |
| **deb822** | Format de description des dépôts APT en fichiers `.sources` à champs nommés, utilisé par Proxmox VE 9. |
| **Groupe de sécurité** | Ensemble de règles de pare-feu déclaré dans `cluster.fw` et appliqué à plusieurs invités. |
| **IPSet** | Liste nommée d'adresses ou de réseaux, référencée dans les règles du pare-feu par `+nom`. |
| **KVM** | Module du noyau Linux qui utilise les extensions matérielles du processeur pour exécuter des machines virtuelles. |
| **LVM-thin** | Pool LVM à allocation fine : un volume n'occupe que l'espace réellement écrit. Voir [[Proxmox VE 05 — Stockage]]. |
| **LXC** | Technologie de conteneurs système : un Linux complet qui partage le noyau de l'hôte. Voir [[Proxmox VE 04 — Conteneurs LXC]]. |
| **Migration à chaud** | Déplacement d'une VM en marche vers un autre nœud, sans interruption perceptible. |
| **Modèle (template)** | VM ou archive de conteneur en lecture seule, servant de base pour créer des invités. |
| **Nœud** | Serveur physique exécutant Proxmox VE. |
| **pmxcfs** | Système de fichiers du cluster, monté sur `/etc/pve`, qui réplique la configuration sur tous les nœuds. |
| **QDevice** | Arbitre externe qui apporte une voix supplémentaire à un cluster, typiquement à deux nœuds. Voir [[Proxmox VE 06 — Cluster & quorum]]. |
| **QEMU** | Émulateur qui fournit le matériel virtuel (disques, cartes réseau) aux VM accélérées par KVM. |
| **Quorum** | Majorité des voix du cluster, nécessaire pour modifier la configuration ; sans elle, `/etc/pve` passe en lecture seule. |
| **Sur-provisionnement** | Attribution aux invités de plus d'espace disque qu'il n'en existe physiquement, possible sur un stockage fin. |
| **VirtIO** | Pilotes paravirtualisés (disque, réseau) bien plus performants que le matériel émulé. |
| **VMID** | Identifiant numérique d'un invité (VM ou conteneur), unique dans le cluster. |
| **vzdump** | Outil de sauvegarde intégré de Proxmox VE. Voir [[Proxmox VE 08 — Sauvegardes avec vzdump]]. |
