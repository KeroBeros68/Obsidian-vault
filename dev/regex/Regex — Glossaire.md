#dev #regex #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **Alternance** | Opérateur `\|` à l'intérieur d'un groupe, correspondant à l'une ou l'autre des options (`(a\|b)`). |
| **BRE (Basic Regular Expression)** | Syntaxe regex basique POSIX, utilisée par défaut par `grep` et `sed` — `{}`, `+`, `?`, `\|` doivent être échappés pour agir comme métacaractères. |
| **Chaîne brute (`r"..."`)** | Chaîne Python où les antislashs ne sont pas interprétés, indispensable pour écrire une regex. |
| **Classe de caractères** | Ensemble de caractères possibles à une position donnée, délimité par `[]` (ex. `[a-z]`). |
| **Classe prédéfinie** | Raccourci pour une classe courante : `\d` (chiffre), `\w` (alphanumérique), `\s` (espace blanc), et leurs négations `\D`, `\W`, `\S`. |
| **ERE (Extended Regular Expression)** | Syntaxe regex étendue POSIX (activée avec `grep -E` / `egrep`, `sed -E`), plus proche de la syntaxe courante des autres langages. |
| **Frontière de mot (`\b`)** | Ancre qui correspond à la position entre un caractère `\w` et un caractère non-`\w` (ou le bord de la chaîne). Voir [[Regex 04 — Gourmand vs paresseux, frontières & références arrière]]. |
| **Groupe capturant** | Sous-partie du motif entre parenthèses `()`, dont la correspondance est mémorisée et accessible séparément. |
| **Groupe nommé** | Groupe capturant `(?P<nom>...)` accessible par son nom (`m.group("nom")`) plutôt que par sa position. |
| **Groupe non capturant** | Groupement `(?:...)` qui structure le motif (ex. pour l'alternance) sans mémoriser la sous-chaîne correspondante. |
| **Littéral** | Caractère qui correspond à lui-même dans le motif (ex. `abc` correspond à "abc"). |
| **Lookahead** | Assertion qui vérifie ce qui suit une position sans consommer de caractères — positif `(?=...)`, négatif `(?!...)`. |
| **Lookbehind** | Assertion qui vérifie ce qui précède une position sans consommer de caractères — positif `(?<=...)`, négatif `(?<!...)`. |
| **Métacaractère** | Caractère spécial ayant une signification particulière dans une regex (`.`, `^`, `$`, `*`, `+`, `?`...) plutôt que d'être interprété littéralement. |
| **PCRE (Perl Compatible Regular Expressions)** | Implémentation de regex héritée de Perl, devenue la référence de fait dans la plupart des langages modernes (Python, JavaScript, Java...). |
| **Quantificateur** | Symbole indiquant le nombre d'occurrences requises de l'élément précédent (`*`, `+`, `?`, `{n,m}`). |
| **Quantificateur gourmand** | Comportement par défaut de `*`, `+`, `?`, `{n,m}` : prendre le plus de caractères possible. |
| **Quantificateur paresseux** | Quantificateur suivi de `?` (`*?`, `+?`) qui prend le moins de caractères possible. |
| **ReDoS** | Déni de service par expression régulière : une entrée qui déclenche un retour arrière catastrophique et bloque le moteur. Voir [[Regex — Pièges classiques]]. |
| **Référence arrière** | `\1`, `\2`... : correspond au même texte que celui capturé par le groupe numéroté, plus tôt dans le motif. |
| **Regex / Regexp** | Séquence de caractères définissant un motif de recherche pour trouver, valider ou manipuler du texte. |
| **Retour arrière (backtracking)** | Mécanisme du moteur qui revient sur ses choix précédents quand la suite du motif échoue. |
