#python #click #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **`@click.argument`** | Déclare un paramètre positionnel, obligatoire par défaut. |
| **`@click.command`** | Transforme une fonction en commande CLI exécutable. |
| **`@click.confirmation_option`** | Protège une commande entière derrière une confirmation `[y/N]` obligatoire. |
| **`@click.group`** | Transforme une fonction en point d'entrée regroupant des sous-commandes. |
| **`@click.option`** | Déclare un paramètre nommé (`--nom`), généralement optionnel avec valeur par défaut. |
| **`@click.pass_context`** | Injecte l'objet `Context` courant comme premier argument de la fonction décorée. |
| **callback** | Fonction appelée après conversion de type d'une option/argument, pour valider ou transformer sa valeur. |
| **`click.BadParameter`** | Exception à lever dans un callback pour signaler une valeur invalide avec un message formaté. |
| **`click.Choice`** | Type restreignant une valeur à une liste fermée de choix valides. |
| **`click.confirm`** | Demande une confirmation ponctuelle à l'intérieur de la logique d'une commande. |
| **`click.Context`** | Objet portant l'état de l'invocation courante : paramètres résolus, `ctx.obj`, nom du programme. |
| **`click.echo`** | Équivalent de `print()` pensé pour une sortie CLI robuste (encodage, redirection). |
| **`click.Path`** | Type validant qu'un chemin existe (ou non) sur le disque avant l'exécution de la commande. |
| **`ctx.obj`** | Espace libre du `Context`, pour transmettre un état construit une seule fois entre groupe et sous-commandes. |
| **`is_flag=True`** | Marque une option comme un drapeau simple : présence → `True`, absence → `False`. |
| **`multiple=True`** | Permet de répéter une option plusieurs fois ; les valeurs sont collectées dans un tuple. |
| **`prompt=`** | Demande interactivement une valeur manquante si elle n'a pas été fournie en argument. |
| **sous-commande** | Commande enregistrée auprès d'un groupe via `@groupe.command()`. |
