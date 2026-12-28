#python #jupyter #notebook #pratique

## Vérifier l'installation et lancer Jupyter

```bash
conda activate data          # voir Environnements 01
jupyter --version             # liste jupyterlab, notebook, ipykernel, nbconvert...

jupyter lab                    # interface moderne, recommandée
jupyter notebook                # interface classique
```

Jupyter démarre un serveur local et ouvre `http://localhost:8888`.

> [!warning] Le token d'accès dans l'URL ne doit jamais être partagé
> N'importe qui en possession de ce token peut exécuter du code sur la machine qui fait tourner le serveur. Sur une machine distante, utiliser un tunnel chiffré (SSH) plutôt que d'exposer le port directement sur internet. `Ctrl+C` dans le terminal arrête le serveur.

## Créer, nommer, exécuter

```python
# Dans une cellule de code :
print("Bonjour depuis un notebook Jupyter")   # Shift+Entrée pour exécuter
```

Un nouveau notebook s'appelle « Untitled » par défaut — cliquer sur le nom pour le renommer (ex. `mon-premier-notebook`). Jupyter sauvegarde automatiquement vers `<nom>.ipynb` dans le dossier de lancement.

## Les variables persistent selon l'ordre d'exécution, pas l'ordre d'écriture

```python
# Cellule 1
a = 10
b = 5

# Cellule 2
resultat = a * b

# Cellule 3 (exécutée AVANT la cellule 2 par erreur)
print(resultat)   # ❌ NameError — resultat n'existe pas encore à ce moment
```

> [!warning] `NameError` = cellules exécutées dans le désordre
> Les variables suivent l'ordre réel d'**exécution**, pas la position visuelle des cellules dans le notebook — ré-exécuter une cellule plus haut après en avoir modifié une plus bas peut laisser le notebook dans un état incohérent avec ce qui est affiché. Exécuter les cellules dans l'ordre, ou redémarrer le kernel pour repartir propre.

## Un graphique reproductible

```python
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(2026)          # graine fixe — voir Probabilites, reproductibilité
charge_cpu = rng.normal(50, 10, 24)          # 24 valeurs, moyenne 50, écart-type 10

plt.plot(charge_cpu)
plt.title("Charge CPU simulée sur 24h")
plt.xlabel("Heure")
plt.ylabel("Charge (%)")
plt.show()
```

Avec la même graine (`2026`), ré-exécuter produit exactement la même série — changer la graine donne une série différente mais tout aussi reproductible pour quiconque utilise cette nouvelle graine.

## Cellules Markdown

Changer le type d'une cellule de "Code" à "Markdown" (raccourci `M` en mode commande) permet d'alterner texte explicatif et code — titres `#`, **gras**, listes — pour produire un notebook d'analyse lisible plutôt qu'une suite de cellules de code brutes.

## Le kernel : interrompre, redémarrer

> [!tip] `[*]` à côté d'une cellule = kernel occupé
> Si l'interface ne répond plus ou qu'une cellule reste bloquée sur `[*]`, le menu Kernel propose *Interrupt* (arrêter le calcul en cours) ou *Restart* (repartir avec une mémoire vide — toutes les variables sont perdues, une confirmation est demandée).

## Prouver qu'un notebook s'exécute de haut en bas

```bash
jupyter nbconvert --to notebook --execute mon-premier-notebook.ipynb --output execute.ipynb
```

> [!info] Pourquoi ce n'est pas superflu
> Un notebook qui n'a « marché » que dans la session où il a été écrit (cellules supprimées, ré-exécutées dans le désordre) peut cacher des erreurs invisibles à l'écran. `nbconvert --execute` relance un kernel **neuf**, exécute toutes les cellules dans l'ordre, et échoue bruyamment (traceback affiché, code de sortie 1) à la première erreur — exactement ce qu'une étape de CI peut vérifier automatiquement avant de faire confiance à un notebook.

## Dépannage

| Symptôme | Cause | Solution |
|---|---|---|
| `jupyter: command not found` | Environnement conda non activé | `conda activate data` |
| Cellule bloquée sur `[*]` | Kernel occupé ou planté | Interrupt, sinon Restart Kernel |
| `NameError` en cours de route | Cellules exécutées dans le désordre | Exécuter en ordre, ou redémarrer le kernel |

## Raccourcis essentiels

| Raccourci | Effet |
|---|---|
| `Shift + Entrée` | Exécuter la cellule, passer à la suivante |
| `Ctrl + Entrée` | Exécuter sans changer de cellule |
| `Échap` puis `A` / `B` | Insérer une cellule au-dessus / en-dessous |
| `Échap` puis `M` / `Y` | Convertir en Markdown / Code |
| `Échap` puis `D D` | Supprimer la cellule |

## Prérequis & suite

- [[Jupyter — Index des fiches]] ← retour à l'index du module
- [[Jupyter 01 — Architecture & écosystème]] ← fiche précédente du module
- [[Outillage Python 09 — Conda & environnements reproductibles]] ← prérequis (activer l'environnement avant de lancer Jupyter)
- [[Python — Home]] ← retour module Python
