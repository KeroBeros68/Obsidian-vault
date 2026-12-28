#python #rich-textual #textual #architecture #widgets

## Installation et application minimale

```bash
pip install textual
```

```python
from textual.app import App, ComposeResult
from textual.widgets import Header, Footer, Static

class MonApp(App):
    def compose(self) -> ComposeResult:
        yield Header()
        yield Static("Bonjour, Textual !")
        yield Footer()

if __name__ == "__main__":
    MonApp().run()
```

Textual (même éditeur que Rich, Textualize) construit des interfaces terminal **interactives** — fenêtres, souris, clavier, mise à jour en temps réel — plutôt que la sortie figée que produit Rich (voir [[Rich Textual 01 — Console & sortie stylisée]]). En interne, Textual utilise Rich pour le rendu de chaque widget : tout ce qui est « renderable » Rich (`Table`, `Panel`, markup `[bold]`) s'affiche directement dans un widget Textual.

## `compose()` — déclarer l'arbre de widgets

```python
from textual.app import App, ComposeResult
from textual.widgets import Button, Label
from textual.containers import Horizontal

class MonApp(App):
    def compose(self) -> ComposeResult:
        yield Label("Choisissez une action :")
        with Horizontal():
            yield Button("Valider", id="valider")
            yield Button("Annuler", id="annuler")
```

`compose()` est une méthode générateur (voir [[Générateurs — Index des fiches]]) : chaque `yield` ajoute un widget à l'arbre affiché. Les conteneurs (`Horizontal`, `Vertical`) utilisés avec `with` regroupent des widgets enfants dans une disposition donnée — l'arbre de widgets ressemble structurellement à un arbre HTML, conteneurs imbriqués compris.

## Styliser avec le CSS Textual

```python
class MonApp(App):
    CSS = """
    Button {
        background: blue;
        color: white;
    }
    #valider {
        background: green;
    }
    """
```

```css
/* ou dans un fichier séparé mon_app.tcss */
Screen {
    align: center middle;
}
```

Textual utilise un langage de style très proche du CSS web (sélecteurs par type de widget, par `#id`, par `.classe`) plutôt que des paramètres Python — un widget `Button` ciblé par son type s'applique à tous les boutons, un `#id` cible un widget précis, exactement comme en CSS web.

> [!tip] Lancer l'app en mode développement avec rechargement
> `textual run --dev mon_app.py` recharge l'interface automatiquement à chaque modification du fichier CSS (`.tcss`) séparé — pratique pour ajuster un style sans redémarrer l'application à chaque essai.

## Prérequis & suite

- [[Rich & Textual — Index des fiches]] ← retour à l'index du module
- [[Rich Textual 04 — Inspection, tracebacks & logging]] ← fiche précédente du module
- [[Rich Textual 01 — Console & sortie stylisée]] ← prérequis : Rich, le moteur de rendu sous-jacent de Textual
- [[Générateurs — Index des fiches]] ← prérequis : `compose()` est une méthode générateur
- [[Rich Textual 06 — Widgets, événements & réactivité]] ← suite

Sources : [Textual, construire des interfaces terminal interactives — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/textual/)
