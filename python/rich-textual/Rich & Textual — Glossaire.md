#python #rich-textual #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **`App`** | Classe de base Textual représentant une application ; `compose()` y déclare l'arbre de widgets. |
| **`Binding`** | Association d'une touche à une action nommée, affichée automatiquement dans le `Footer`. |
| **`compose()`** | Méthode générateur d'une `App` (ou d'un widget) qui `yield` les widgets enfants à afficher. |
| **`Console`** | Objet Rich central pour produire une sortie terminal cohérente (styles, largeur, redirection). |
| **`console.status()`** | Affiche un spinner animé pour une activité sans progression mesurable. |
| **markup Rich** | Langage de balisage entre crochets (`[bold red]texte[/bold red]`) interprété par `rich.print`/`Console`. |
| **`Panel`** | Composant Rich encadrant un contenu dans une bordure avec titre optionnel. |
| **`Progress`** | Composant Rich gérant une ou plusieurs barres de progression avec colonnes personnalisables. |
| **`query_one()`** | Méthode Textual retrouvant un widget précis dans l'arbre, par identifiant et type. |
| **`reactive`** | Attribut Textual qui déclenche automatiquement une méthode `watch_<attribut>` à chaque changement. |
| **renderable** | Tout objet implémentant le protocole d'affichage Rich (`Table`, `Panel`, texte stylisé...), combinable avec les autres. |
| **`rich.inspect`** | Affiche attributs, valeurs et méthodes d'un objet Python, formaté dans le terminal. |
| **`RichHandler`** | Handler du module `logging` qui délègue le rendu des messages à Rich (couleurs, tracebacks enrichis). |
| **`Table`** | Composant Rich affichant un tableau avec largeur de colonnes calculée automatiquement. |
| **`textual console`** | Console de logs séparée recevant `self.log()`, utilisée pendant qu'une app Textual tourne en plein écran. |
| **traceback enrichi** | Trace d'exception Rich avec coloration syntaxique et, en option, valeurs des variables locales. |
| **`track()`** | Raccourci Rich pour ajouter une barre de progression à un itérable, équivalent simple de `tqdm`. |
| **widget** | Composant d'interface Textual (bouton, champ de texte, liste...) affiché dans l'arbre de `compose()`. |
