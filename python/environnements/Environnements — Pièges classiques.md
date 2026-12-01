#python #environnements #pièges #erreurs #debugging

## 🪤 Piège 1 — `curl | bash` sans vérifier le hash

```bash
curl -fsSL https://exemple.com/install.sh | bash   # ❌ exécute à l'aveugle, sans vérification
```

Télécharger, vérifier le SHA-256, puis exécuter — voir [[Environnements 01 — Conda & environnements reproductibles]].

---

## 🪤 Piège 2 — Créer un environnement sans épingler les versions

```bash
conda create -n data numpy pandas   # ⚠️ versions "dernière disponible au moment de l'exécution"
```

`numpy=2.5.4 pandas=3.0.6` pour une reproductibilité réelle — voir [[Environnements 01 — Conda & environnements reproductibles]].

---

## 🪤 Piège 3 — Oublier `source activate` dans un nouveau terminal

```bash
conda activate data   # ❌ CondaError: Run 'conda init' before 'conda activate'
```

`source "$HOME/miniforge3/bin/activate"` à refaire dans chaque nouveau terminal — voir [[Environnements 01 — Conda & environnements reproductibles]].

---

## 🪤 Piège 4 — Partager un `environment.yml` avec la ligne `prefix:`

```yaml
prefix: /home/alice/miniforge3/envs/data   # ⚠️ chemin local, sans intérêt pour un autre utilisateur
```

Retirer cette ligne avant de committer ou partager le fichier — voir [[Environnements 01 — Conda & environnements reproductibles]].

---

## 🪤 Piège 5 — Confondre `import` qui échoue avec un bug de code

```python
import pandas   # ❌ ModuleNotFoundError — alors que pip list le montre installé... dans un AUTRE environnement
```

Vérifier quel environnement conda alimente le kernel actif — voir [[Environnements 02 — Jupyter — architecture & écosystème]].

---

## 🪤 Piège 6 — Exécuter les cellules dans le désordre

```python
# Cellule 2 exécutée avant la cellule 1 qui définit la variable utilisée
print(resultat)   # ❌ NameError
```

Exécuter en ordre, ou redémarrer le kernel pour un état propre — voir [[Environnements 03 — Premier notebook Jupyter]].

---

## 🪤 Piège 7 — Partager un notebook jamais testé de bout en bout

```bash
# Le notebook "marche" dans la session de son auteur (cellules ré-exécutées dans le désordre,
# anciennes cellules supprimées) mais échouerait sur une exécution fraîche
```

`jupyter nbconvert --to notebook --execute` avant de considérer un notebook fiable — voir [[Environnements 03 — Premier notebook Jupyter]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `curl \| bash` sans vérification | Vérifier le SHA-256 avant d'exécuter |
| Environnement sans versions épinglées | `paquet=version` systématiquement |
| `conda activate` sans activation préalable | `source .../activate` dans chaque nouveau terminal |
| `environment.yml` partagé avec `prefix:` | Retirer la ligne avant de partager |
| `import` qui échoue malgré une installation | Vérifier l'environnement derrière le kernel |
| Cellules exécutées dans le désordre | Exécuter en ordre, ou redémarrer le kernel |
| Notebook jamais testé de bout en bout | `nbconvert --execute` avant de le considérer fiable |
