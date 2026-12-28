#python #jinja #templating #bases

## Un moteur de templates, pas un simple formatage de chaîne

```bash
pip install jinja2
```

Jinja génère un texte structuré (page HTML, fichier de configuration, e-mail) à partir d'un gabarit réutilisable, avec boucles, conditions et héritage entre gabarits. Les f-strings ([[Bases Python 10 — Formatage des chaînes (f-strings, format specs, t-strings)]]) suffisent pour une ligne ; dès qu'il faut un document entier, mélanger logique Python et texte de sortie dans le même fichier devient illisible.

On le retrouve partout : Flask et FastAPI pour le rendu HTML côté serveur, Ansible pour ses fichiers de configuration, de nombreux générateurs de sites statiques.

## Rendu minimal

```python
from jinja2 import Template

gabarit = Template("Bonjour {{ nom }}, vous avez {{ age }} ans.")
gabarit.render(nom="Alice", age=30)
# 'Bonjour Alice, vous avez 30 ans.'
```

| Délimiteur | Rôle |
|---|---|
| `{{ ... }}` | Expression évaluée et insérée dans la sortie |
| `{% ... %}` | Instruction de contrôle (boucle, condition, bloc), rien n'est affiché |
| `{# ... #}` | Commentaire, absent de la sortie |

## Accès aux attributs et aux clés

```jinja
{{ utilisateur.nom }}        {# attribut OU clé "nom" #}
{{ utilisateur["nom"] }}     {# clé explicite #}
{{ liste[0] }}
```

`utilisateur.nom` essaie l'attribut puis la clé : un objet et un `dict` s'utilisent avec la même syntaxe dans le gabarit.

## Conditions

```jinja
{% if utilisateur.admin %}
  Accès administrateur
{% elif utilisateur.actif %}
  Accès standard
{% else %}
  Compte désactivé
{% endif %}
```

## Boucles et variable `loop`

```jinja
<ul>
{% for article in articles %}
  <li class="{{ 'premier' if loop.first }}">{{ loop.index }}. {{ article.titre }}</li>
{% else %}
  <li>Aucun article.</li>
{% endfor %}
</ul>
```

| Variable | Valeur |
|---|---|
| `loop.index` | Position courante, à partir de 1 |
| `loop.index0` | Position courante, à partir de 0 |
| `loop.first` / `loop.last` | Premier / dernier tour |
| `loop.length` | Nombre total d'éléments |

Le bloc `{% else %}` d'une boucle s'exécute quand la séquence est vide : pas besoin d'un `if` séparé pour gérer le cas « aucun élément ».

## Contrôler les espaces

```jinja
{%- for x in valeurs -%}
{{ x }}
{%- endfor %}
```

Chaque balise `{% %}` laisse sa ligne vide dans la sortie. Un `-` collé au délimiteur (`{%-` ou `-%}`) supprime les espaces et retours à la ligne de ce côté-là : indispensable pour produire un fichier de configuration propre, où des lignes vides parasites peuvent poser problème.

## Prérequis & suite

- [[Jinja — Index des fiches]] ← retour à l'index du module
- [[Bases Python 10 — Formatage des chaînes (f-strings, format specs, t-strings)]] ← prérequis : formatage simple, la limite que Jinja dépasse
- [[Jinja 02 — Filtres, tests & macros]] ← suite

Sources : [Jinja, le moteur de templates Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/jinja/)
