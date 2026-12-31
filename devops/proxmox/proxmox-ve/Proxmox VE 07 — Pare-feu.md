#devops #proxmox #pare-feu #sécurité #réseau

## Trois niveaux de règles

Le pare-feu de Proxmox se configure par fichiers texte, sous `/etc/pve` :

| Fichier | Portée |
|---|---|
| `/etc/pve/firewall/cluster.fw` | Options globales, groupes de sécurité, IPSet, alias. **Active ou désactive tout le pare-feu** |
| `/etc/pve/nodes/<nœud>/host.fw` | Règles d'un hôte Proxmox |
| `/etc/pve/firewall/<vmid>.fw` | Règles d'une VM ou d'un conteneur (appliquées sur son interface réseau, hors de l'invité) |

```ini
# /etc/pve/firewall/cluster.fw
[OPTIONS]
enable: 1
policy_in: DROP
policy_out: ACCEPT

[IPSET lan]
10.0.0.0/24

[RULES]
IN SSH(ACCEPT) -source +lan
IN ACCEPT -source +lan -p tcp -dport 8006
IN Ping(ACCEPT)
```

Syntaxe d'une règle : `DIRECTION ACTION [options]`, ou `DIRECTION MACRO(ACTION)` avec une macro prédéfinie (`SSH`, `HTTP`, `HTTPS`, `DNS`, `Ping`…). Options courantes : `-source`, `-dest`, `-p` (protocole), `-dport`, `-sport`, `-i` (interface), `-log`. Un `|` en début de ligne désactive la règle.

Les règles d'un invité ne s'appliquent que si l'option *Firewall* est cochée sur sa carte réseau (`firewall=1` dans `net0`).

## Ports à connaître

| Port | Service |
|---|---|
| TCP 8006 | Interface web et API |
| TCP 22 | SSH (aussi utilisé entre nœuds : migrations, réplication) |
| UDP 5405-5412 | Corosync (entre nœuds du cluster) |
| TCP 3128 | Proxy SPICE (console graphique) |
| TCP 5900-5999 | Consoles VNC |
| TCP 60000-60050 | Migrations à chaud |
| TCP 8007 | Proxmox Backup Server ([[PBS — Index des fiches]]) |

## Activer sans se verrouiller dehors

> [!warning] `policy_in: DROP` peut couper l'accès à l'administrateur
> Activer le pare-feu avec une politique `DROP` sans règle autorisant SSH et le port 8006 depuis son poste coupe immédiatement l'accès distant. Procédure prudente : garder une session SSH ouverte, écrire les règles d'accès **d'abord**, activer ensuite, puis tester une **nouvelle** connexion avant de fermer l'ancienne.

> [!info] L'IPSet `management` et l'alias `local_network`
> Par défaut, Proxmox autorise l'accès à l'interface web et à SSH depuis son réseau local (alias `local_network`, détecté automatiquement). `pve-firewall localnet` affiche ce que Proxmox considère comme réseau local. Pour administrer depuis un autre réseau (un VPN, par exemple), ajouter ce réseau à l'IPSet `management`.

```bash
pve-firewall status          # actif ? règles compilées ?
pve-firewall localnet        # réseau local détecté
pve-firewall compile         # vérifier les règles sans les appliquer
```

## DROP ou REJECT

| Action | Ce que voit le client | Usage |
|---|---|---|
| `DROP` | Rien : il attend jusqu'à l'expiration du délai | Politique par défaut, ne révèle rien |
| `REJECT` | Un refus immédiat | Quand un client légitime doit échouer vite |

> [!example] Le navigateur qui tente HTTPS en premier
> Un service web interne n'écoute qu'en HTTP sur le port 80. Un navigateur réglé pour essayer HTTPS d'abord se connecte au port 443 : avec `DROP`, il attend plusieurs secondes avant de se rabattre sur HTTP, et le site paraît en panne. Une règle `IN REJECT -p tcp -dport 443` le fait se rabattre immédiatement.

## Groupes de sécurité

Un groupe regroupe des règles réutilisables, déclaré dans `cluster.fw` et appliqué aux invités :

```ini
# cluster.fw
[group web]
IN HTTP(ACCEPT)
IN HTTPS(ACCEPT)
```

```ini
# /etc/pve/firewall/110.fw
[OPTIONS]
enable: 1
policy_in: DROP

[RULES]
GROUP web
IN SSH(ACCEPT) -source +lan
```

> [!tip] Isoler une VM à risque
> Une VM de tests de sécurité ou un service exposé peut recevoir `policy_out: DROP` avec des exceptions précises, pour qu'une compromission ne puisse pas atteindre le reste du réseau. Le pare-feu s'applique à l'extérieur de l'invité : même `root` dans la VM ne peut pas le désactiver.

Penser à retirer les règles devenues inutiles (ancien port d'un service déplacé) : une règle oubliée est une ouverture que personne ne surveille. Les principes généraux d'un pare-feu (stateful, zones, DMZ) relèvent du futur module Firewall prévu dans [[Linux — Home]].

## Prérequis & suite

- [[Proxmox VE — Index des fiches]] ← retour à l'index du module
- [[Proxmox VE 06 — Cluster & quorum]] ← fiche précédente du module
- [[Docker 06 — Réseaux]] ← complément : isolation réseau côté conteneurs Docker
- [[Proxmox VE 08 — Sauvegardes avec vzdump]] ← suite

Sources : [Proxmox VE — Firewall](https://pve.proxmox.com/pve-docs/chapter-pve-firewall.html)
