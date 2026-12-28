#python #jupyter #pièges #erreurs #debugging

## 🪤 Piège 1 — Confondre `import` qui échoue avec un bug de code

```python
import pandas   # ❌ ModuleNotFoundError — alors que pip list le montre installé... dans un AUTRE environnement
```

Vérifier quel environnement conda alimente le kernel actif — voir [[Jupyter 01 — Architecture & écosystème]].

---

## 🪤 Piège 2 — Exécuter les cellules dans le désordre

```python
# Cellule 2 exécutée avant la cellule 1 qui définit la variable utilisée
print(resultat)   # ❌ NameError
```

Exécuter en ordre, ou redémarrer le kernel pour un état propre — voir [[Jupyter 02 — Premier notebook]].

---

## 🪤 Piège 3 — Partager un notebook jamais testé de bout en bout

```bash
# Le notebook "marche" dans la session de son auteur (cellules ré-exécutées dans le désordre,
# anciennes cellules supprimées) mais échouerait sur une exécution fraîche
```

`jupyter nbconvert --to notebook --execute` avant de considérer un notebook fiable — voir [[Jupyter 02 — Premier notebook]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `import` qui échoue malgré une installation | Vérifier l'environnement derrière le kernel |
| Cellules exécutées dans le désordre | Exécuter en ordre, ou redémarrer le kernel |
| Notebook jamais testé de bout en bout | `nbconvert --execute` avant de le considérer fiable |
