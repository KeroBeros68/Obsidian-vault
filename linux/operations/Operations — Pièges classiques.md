#linux #operations #pièges #erreurs #debugging

## 🪤 Piège 1 — Automatiser à moitié

```
Script qui couvre 80% des cas, les 20% restants gérés « à la main en secours »
```

> [!warning] Symptôme
> Double travail permanent : le script à maintenir, plus la procédure manuelle qui ne disparaît jamais vraiment. Aucune des deux voies ne reçoit assez d'attention pour être fiable. Voir [[Operations 01 — Réduire le travail ingrat]] — aller jusqu'au bout de l'automatisation ou ne pas commencer.

---

## 🪤 Piège 2 — Vouloir rembourser toute la dette technique d'un coup

```
« Grand projet de nettoyage » planifié sur 2 sprints
→ 6 sprints plus tard, toujours pas fini, dette accumulée ailleurs entre-temps
```

Le remboursement ponctuel sous-estime systématiquement sa durée et laisse la dette continuer de s'accumuler pendant le chantier — voir [[Operations 02 — Gérer la dette technique]]. Un flux continu (règle des 20%, règle du scout) absorbe mieux l'incertitude qu'un projet isolé.

---

## 🪤 Piège 3 — Patcher en production sans étape de staging

```bash
# ❌ directement en prod
apt update && apt upgrade -y paquet-critique

# ✅ validé en staging représentatif d'abord, avec rollback préparé
virsh snapshot-create-as serveur-staging pre-patch
apt update && apt upgrade -y paquet-critique
# observation, puis déploiement progressif en prod (canary → rolling → full)
```

Voir [[Operations 03 — Patch management]] — un patch non testé expose exactement au risque qu'il est censé réduire (régression, downtime non planifié), sans qu'aucun rollback propre ne soit disponible pour revenir en arrière rapidement.

---

## 🪤 Piège 4 — Corriger une dérive de configuration à la main

```bash
# ❌ correction manuelle — crée une nouvelle dérive
sudo systemctl enable nginx

# ✅ correction via l'outil de gestion de configuration
ansible-playbook -l serveur23 site.yml --tags nginx
```

Se connecter en SSH pour « corriger vite » un écart détecté est exactement le geste qui a produit la dérive en premier lieu — voir [[Operations 04 — Baseline & Drift]]. Toute correction doit repasser par l'outil (IaC, playbook), jamais par une commande ad hoc, sous peine de cercle vicieux.

---

## 🪤 Piège 5 — Dimensionner les capacités sur la moyenne plutôt que sur les pics

```
Utilisation moyenne CPU : 45%  → paraît confortable
P95 réel : 92%                 → la ressource sature déjà régulièrement
```

Une moyenne masque les pics qui causent réellement les incidents — voir [[Operations 05 — Gestion des capacités]]. Le runway et les seuils d'alerte doivent se calculer sur le P95, jamais sur la moyenne, et toujours avec une marge de sécurité de 20-30 % pour absorber l'imprévu.

---

## 🪤 Piège 6 — Croire que l'auto-scaling cloud rend le capacity planning inutile

```
« On est dans le cloud, ça scale tout seul » → disque plein quand même,
base de données saturée quand même, 5-10 min de latence avant réaction
```

L'auto-scaling a des limites (quotas, coûts, délai de réaction) et certaines ressources ne scalent pas du tout (disque, base de données) — voir [[Operations 05 — Gestion des capacités]]. Le capacity planning reste nécessaire même en environnement cloud, il change seulement d'échelle de temps.

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Automatisation partielle, secours manuel permanent | Aller jusqu'au bout ou ne pas commencer |
| Remboursement de dette en un seul grand projet | Flux continu (20%, règle du scout) plutôt qu'un chantier isolé |
| Patch appliqué directement en production | Staging représentatif + rollback préparé, déploiement progressif |
| Dérive corrigée à la main en SSH | Toujours repasser par l'outil de gestion de configuration |
| Capacité dimensionnée sur la moyenne | Dimensionner sur le P95, avec marge de 20-30 % |
| Auto-scaling cloud perçu comme substitut au capacity planning | Garder le capacity planning, même en cloud — limites de quotas et de délai |
