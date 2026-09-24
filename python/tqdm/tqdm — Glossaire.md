#python #tqdm #glossaire #référence

| Terme | Définition |
|---|---|
| **bar_format** | Paramètre — format d'affichage entièrement personnalisable |
| **colour** | Paramètre — couleur de la barre (nom ou code hex) |
| **desc** | Paramètre — label descriptif affiché à gauche |
| **disable** | Paramètre — `True` = aucun affichage (mode silencieux) |
| **dynamic_ncols** | Paramètre — adapte automatiquement la largeur au terminal |
| **initial** | Paramètre — valeur de départ non-zéro (reprise de progression) |
| **it/s** | Itérations par seconde — métrique de vitesse de la barre |
| **leave** | Paramètre — `True` = barre reste après fin, `False` = disparaît |
| **ncols** | Paramètre — largeur fixe de la barre en caractères |
| **pbar.clear()** | Effacer temporairement l'affichage de la barre |
| **pbar.close()** | Fermer et libérer la barre proprement |
| **pbar.reset()** | Remettre la barre à zéro pour réutilisation |
| **pbar.set_description()** | Changer le label à gauche de la barre |
| **pbar.set_postfix()** | Afficher un dict de métriques à droite de la barre |
| **pbar.set_postfix_str()** | Afficher une chaîne libre à droite de la barre |
| **pbar.update(n)** | Avancer la barre de n unités |
| **pbar.write()** | Afficher un message sans casser la barre |
| **position** | Paramètre — ligne d'affichage pour les barres imbriquées |
| **postfix** | Zone d'affichage de métriques à droite de la barre |
| **process_map** | `tqdm.contrib.concurrent` — multiprocessing avec barre automatique |
| **progress_apply** | Méthode Pandas activée par `tqdm.pandas()` |
| **s/it** | Secondes par itération — affiché quand < 1 it/s |
| **smoothing** | Paramètre — lissage de la vitesse (0 = moyenne, 1 = instantané) |
| **tenumerate** | `tqdm.contrib` — tqdm + enumerate |
| **thread_map** | `tqdm.contrib.concurrent` — threading avec barre automatique |
| **total** | Paramètre — nombre total d'itérations (obligatoire pour les générateurs) |
| **tqdm** | Librairie Python de barres de progression — "taqaddum" (progrès en arabe) |
| **tqdm.asyncio** | Backend asyncio — compatible avec `as_completed` et `gather` |
| **tqdm.auto** | Import auto-détectant l'environnement (CLI vs Jupyter) |
| **tqdm.notebook** | Backend Jupyter — rendu widget HTML interactif |
| **tqdm.rich** | Backend rich — barres stylisées avec couleurs |
| **trange** | Raccourci pour `tqdm(range(...))` |
| **tzip** | `tqdm.contrib` — tqdm + zip |
| **unit** | Paramètre — unité affichée (défaut : "it") |
| **unit_divisor** | Paramètre — 1000 (défaut) ou 1024 (octets) |
| **unit_scale** | Paramètre — active l'affichage 1k / 1M / 1G |
