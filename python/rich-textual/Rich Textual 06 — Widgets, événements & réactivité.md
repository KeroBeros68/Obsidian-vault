#python #rich-textual #textual #evenements #reactivite

## Réagir à un événement — gestionnaires `on_`

```python
from textual.app import App, ComposeResult
from textual.widgets import Button, Label

class MonApp(App):
    def compose(self) -> ComposeResult:
        yield Button("Cliquez-moi", id="action")
        yield Label(id="resultat")

    def on_button_pressed(self, event: Button.Pressed) -> None:
        self.query_one("#resultat", Label).update("Bouton pressé !")
```

Textual appelle automatiquement une méthode nommée `on_<widget>_<evenement>` quand l'événement correspondant se produit — `on_button_pressed` pour l'appui sur un bouton, sans inscription manuelle d'un callback. `query_one("#id", Type)` retrouve un widget précis dans l'arbre par son identifiant, pour le modifier après coup.

## `reactive` — un attribut qui redessine l'interface tout seul

```python
from textual.app import App, ComposeResult
from textual.reactive import reactive
from textual.widgets import Label

class Compteur(App):
    valeur = reactive(0)

    def compose(self) -> ComposeResult:
        yield Label(id="affichage")

    def watch_valeur(self, nouvelle_valeur: int) -> None:
        self.query_one("#affichage", Label).update(str(nouvelle_valeur))

    def on_key(self, event) -> None:
        if event.key == "up":
            self.valeur += 1
```

Un attribut déclaré `reactive(...)` déclenche automatiquement une méthode `watch_<attribut>` à chaque changement de sa valeur — pas besoin d'appeler manuellement une fonction de mise à jour après chaque modification, contrairement à un attribut Python ordinaire qui ne notifie jamais personne de son changement (voir [[OOP Python 04 — Méthodes spéciales (dunder)|`__setattr__`]] pour le mécanisme équivalent écrit à la main).

> [!tip] `watch_` s'appelle aussi à l'initialisation si `init=True`
> Par défaut, `reactive(valeur_initiale)` déclenche aussi `watch_` une première fois au montage du widget — pratique pour que l'affichage initial et les mises à jour ultérieures passent par le même chemin de code, sans dupliquer la logique d'affichage.

## Bindings — raccourcis clavier globaux

```python
from textual.app import App
from textual.binding import Binding

class MonApp(App):
    BINDINGS = [
        Binding("q", "quit", "Quitter"),
        Binding("r", "refresh_data", "Rafraîchir"),
    ]

    def action_refresh_data(self) -> None:
        ...
```

`BINDINGS` associe une touche à une action nommée (`action_<nom>`), affichée automatiquement dans le pied de page (`Footer`) de l'application — une alternative déclarative à l'interception manuelle de `on_key` pour des raccourcis globaux valables dans toute l'application.

> [!warning] Un handler `on_` mal nommé ne lève pas d'erreur
> `on_buton_pressed` (faute de frappe) ne provoque aucune exception : Textual appelle simplement une méthode qui n'existe pas sous ce nom, donc rien ne se passe. Un gestionnaire d'événement silencieusement ignoré se diagnostique en vérifiant l'orthographe exacte du nom attendu (`on_<nom_classe_minuscule>_<evenement>`), pas par un message d'erreur.

## Prérequis & suite

- [[Rich & Textual — Index des fiches]] ← retour à l'index du module
- [[Rich Textual 05 — Architecture d'une app Textual]] ← fiche précédente du module
- [[OOP Python 04 — Méthodes spéciales (dunder)]] ← lien : mécanisme équivalent à `reactive`/`watch_` écrit à la main
- [[Rich Textual 07 — Assembler une TUI complète]] ← suite

Sources : [Textual, construire des interfaces terminal interactives — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/textual/)
