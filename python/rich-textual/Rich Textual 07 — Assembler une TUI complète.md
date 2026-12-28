#python #rich-textual #textual #application

## Une liste de tâches complète

```python
from textual.app import App, ComposeResult
from textual.containers import Vertical
from textual.widgets import Header, Footer, Input, ListView, ListItem, Label
from textual.binding import Binding


class TodoApp(App):
    CSS = """
    Screen {
        align: center middle;
    }
    #todo-list {
        width: 60;
        height: 20;
        border: solid green;
    }
    """

    BINDINGS = [
        Binding("q", "quit", "Quitter"),
    ]

    def compose(self) -> ComposeResult:
        yield Header()
        yield Vertical(
            Input(placeholder="Nouvelle tâche, puis Entrée"),
            ListView(id="todo-list"),
        )
        yield Footer()

    def on_input_submitted(self, event: Input.Submitted) -> None:
        texte = event.value.strip()
        if texte:
            self.query_one("#todo-list", ListView).append(ListItem(Label(texte)))
            event.input.value = ""

    def on_list_view_selected(self, event: ListView.Selected) -> None:
        event.item.remove()   # Entrée sur un élément sélectionné → le retire


if __name__ == "__main__":
    TodoApp().run()
```

```bash
python todo_app.py
```

Cette application assemble directement les briques des fiches précédentes : `compose()` déclare l'arbre de widgets ([[Rich Textual 05 — Architecture d'une app Textual]]), les gestionnaires `on_input_submitted` et `on_list_view_selected` réagissent aux événements ([[Rich Textual 06 — Widgets, événements & réactivité]]), `BINDINGS` ajoute un raccourci global de sortie, et le CSS `Screen`/`#todo-list` positionne et borde la liste. Taper du texte dans le champ puis `Entrée` ajoute un élément ; sélectionner un élément de la liste (flèches + `Entrée`) le retire.

> [!info] Remplace l'exemple de la documentation source
> La page source citée en bas de fiche propose un exemple final dont le code ne s'exécute pas tel quel. Celui ci-dessus repart des seules briques déjà couvertes dans ce module (événements `on_`, conteneurs, CSS Textual) plutôt que de reprendre cet exemple : en cas de divergence avec une version plus récente de Textual, vérifier d'abord les noms d'événements (`Input.Submitted`, `ListView.Selected`) dans le changelog officiel, ces noms ayant déjà évolué entre versions majeures de la bibliothèque.

## Lancer, déboguer, empaqueter

```bash
textual run --dev todo_app.py    # rechargement à chaud du CSS pendant le développement
textual console                   # console de logs séparée (print()/self.log() y apparaissent)
```

`textual console`, lancée dans un second terminal, reçoit les logs de l'application (`self.log(...)`) sans perturber l'affichage de la TUI elle-même — un `print()` classique à l'intérieur d'une app Textual en cours d'exécution serait écrasé par le rendu de l'interface, puisque l'application occupe tout l'écran du terminal.

> [!warning] Pas de `print()` de debug dans une app Textual lancée
> Une fois l'app démarrée (`run()`), elle contrôle tout l'écran du terminal — un `print()` s'intercale dans le rendu et le corrompt visuellement plutôt que d'apparaître proprement. Utiliser `self.log()` avec `textual console` à côté, ou les outils de `rich.traceback` ([[Rich Textual 04 — Inspection, tracebacks & logging]]) pour les exceptions non interceptées.

## Prérequis & suite

- [[Rich & Textual — Index des fiches]] ← retour à l'index du module
- [[Rich Textual 06 — Widgets, événements & réactivité]] ← fiche précédente du module
- [[click — Index des fiches]] ← lien : point d'entrée CLI classique pour lancer une app Textual avec des options
- [[Python — Home]] ← retour module Python

Sources : [Textual, construire des interfaces terminal interactives — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/textual/#application-finale)
