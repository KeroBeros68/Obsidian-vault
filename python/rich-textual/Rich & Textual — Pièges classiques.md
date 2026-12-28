#python #rich-textual #pièges #erreurs #debugging

## 🪤 Piège 1 — `print()` natif dans une balise Rich

```python
print("[bold]texte[/bold]")   # ❌ affiche littéralement les crochets
```

> [!warning] Le markup n'est interprété que par Rich
> Les balises `[style]...[/style]` ne sont comprises que par `rich.print`, `Console.print` ou un composant Rich — un `print()` natif les affiche telles quelles, comme du texte brut.

---

## 🪤 Piège 2 — `print()` de debug dans une app Textual lancée

Une fois `App.run()` appelée, l'application occupe tout l'écran du terminal — un `print()` s'intercale dans le rendu et corrompt l'affichage plutôt que d'apparaître proprement.

> [!tip] `self.log()` + `textual console`
> Lancer `textual console` dans un second terminal et utiliser `self.log(...)` dans le code de l'app affiche les messages de debug sans perturber l'interface.

---

## 🪤 Piège 3 — Gestionnaire d'événement mal nommé

```python
def on_buton_pressed(self, event):   # ❌ faute de frappe, jamais appelé
    ...
```

> [!warning] Aucune erreur si le nom ne correspond à aucun événement
> Textual appelle une méthode `on_<widget>_<evenement>` par convention de nommage — une faute de frappe ne lève aucune exception, le gestionnaire est simplement ignoré silencieusement. Vérifier l'orthographe exacte en cas de handler qui ne semble jamais s'exécuter.

---

## 🪤 Piège 4 — Oublier `ensure_object` avant d'utiliser `reactive` avec un état mutable partagé

Un attribut `reactive([])` (liste mutable) partagé entre plusieurs instances d'un widget réutilisable peut se comporter comme un argument par défaut mutable classique (voir [[Bases Python 05 — Fonctions]]) si la valeur initiale n'est pas recréée pour chaque instance — toutes les instances finissent par partager la même liste sous-jacente.

> [!tip] Préférer une valeur immuable ou une fabrique pour l'état initial
> Initialiser un `reactive` avec une valeur immuable (`0`, `""`, `None`) ou recréer explicitement la structure mutable dans `__init__` évite le partage accidentel entre instances.

---

## 🪤 Piège 5 — Confondre Rich (sortie figée) et Textual (interface interactive)

Rich produit une sortie qui s'affiche une fois et défile avec le reste du terminal ; Textual prend le contrôle total de l'écran pour une interface qui reste en place et réagit aux entrées. Essayer d'utiliser des composants Rich comme `Progress` en dehors d'un `with` (donc sans rafraîchissement géré) ou vouloir qu'une sortie Rich classique « reste affichée » comme un widget Textual part d'une confusion entre les deux bibliothèques.

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Crochets de markup affichés littéralement | Utiliser `rich.print`/`Console.print`, pas `print()` natif |
| `print()` casse l'affichage d'une app Textual | `self.log()` + `textual console` |
| Handler `on_` jamais appelé | Vérifier l'orthographe exacte du nom de la méthode |
| État `reactive` mutable partagé entre instances | Valeur initiale immuable, ou fabrique dans `__init__` |
| Confondre sortie Rich figée et interface Textual interactive | Rich pour un affichage ponctuel, Textual pour une interface qui reste à l'écran |
