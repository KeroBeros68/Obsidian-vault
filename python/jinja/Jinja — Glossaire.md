#python #jinja #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **`autoescape`** | Option qui échappe le HTML/JS des valeurs insérées ; désactivée par défaut quand Jinja est utilisé seul. Voir [[Jinja 03 — Environment, héritage & autoescape]]. |
| **`block`** | Zone nommée d'un gabarit parent, redéfinissable par un gabarit enfant. |
| **`Environment`** | Objet central qui configure chargeur, filtres, tests et options, et met en cache les gabarits compilés. |
| **`extends`** | Instruction déclarant qu'un gabarit hérite d'un gabarit parent. |
| **`FileSystemLoader`** | Chargeur qui lit les gabarits depuis un dossier du disque. |
| **Filtre** | Fonction appliquée à une valeur à l'affichage : `{{ valeur \| filtre }}`. Voir [[Jinja 02 — Filtres, tests & macros]]. |
| **`include`** | Instruction qui insère un autre gabarit à l'endroit courant. |
| **`loop`** | Variable disponible dans une boucle `for` : `index`, `first`, `last`, `length`... |
| **Macro** | Fragment de gabarit paramétrable, réutilisable comme une fonction. |
| **`safe`** | Filtre qui désactive l'échappement d'une valeur précise ; à réserver à un contenu de confiance. |
| **`StrictUndefined`** | Mode qui fait échouer le rendu sur une variable indéfinie au lieu d'afficher une chaîne vide. |
| **`super()`** | Insère le contenu du bloc parent dans un bloc redéfini. |
| **Test** | Vérification booléenne d'une valeur avec `is` : `defined`, `none`, `divisibleby`... |
