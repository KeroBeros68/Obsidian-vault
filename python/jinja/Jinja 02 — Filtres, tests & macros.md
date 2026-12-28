#python #jinja #templating #filtres #macros

## Filtres — transformer une valeur à l'affichage

```jinja
{{ nom | upper }}                    {# ALICE #}
{{ roles | join(", ") }}             {# admin, editeur #}
{{ surnom | default("Anonyme") }}    {# si la variable est absente #}
{{ prix | round(2) }}
{{ description | truncate(80) }}
{{ nom | lower | trim }}             {# filtres enchaînés de gauche à droite #}
```

| Filtre | Effet |
|---|---|
| `upper`, `lower`, `title`, `trim` | Casse et espaces |
| `default(v)` | Valeur de remplacement si la variable est indéfinie |
| `join(sep)` | Concatène une liste |
| `length` | Taille d'une séquence |
| `sort`, `unique`, `reverse` | Manipulation de liste |
| `tojson` | Sérialise en JSON (utile pour injecter des données dans un script) |

Un filtre transforme la valeur au moment de l'affichage, sans modifier la variable d'origine passée à `render`.

> [!warning] `default` ne remplace pas une valeur vide
> `{{ x | default("?") }}` ne s'applique que si `x` est **indéfinie**. Pour remplacer aussi `None`, `""` ou `0`, il faut `default("?", true)`.

## Filtres personnalisés

```python
from jinja2 import Environment

def euros(valeur):
    return f"{valeur:,.2f} €".replace(",", " ")

env = Environment()
env.filters["euros"] = euros
env.from_string("{{ total | euros }}").render(total=1234.5)
# '1 234.50 €'
```

Un filtre est une simple fonction Python enregistrée dans `env.filters` : la mise en forme métier reste dans le code Python, testable, et le gabarit se contente de l'appliquer.

## Tests — `is`

```jinja
{% if utilisateur is defined %} ... {% endif %}
{% if nombre is divisibleby(3) %} ... {% endif %}
{% if valeur is none %} ... {% endif %}
```

Un test vérifie une propriété d'une valeur et renvoie un booléen, utilisé dans une condition : `defined`, `none`, `number`, `string`, `divisibleby`, `even`, `odd`.

## Macros — des fonctions dans le gabarit

```jinja
{% macro champ(nom, type="text", valeur="") -%}
  <label for="{{ nom }}">{{ nom | title }}</label>
  <input type="{{ type }}" id="{{ nom }}" name="{{ nom }}" value="{{ valeur }}">
{%- endmacro %}

{{ champ("email", type="email") }}
{{ champ("mot_de_passe", type="password") }}
```

```jinja
{# dans un autre gabarit #}
{% from "formulaires.html" import champ %}
{{ champ("nom") }}
```

Une macro factorise un fragment répété (un champ de formulaire, une carte produit) avec des paramètres et des valeurs par défaut, comme une fonction Python. Rangées dans un fichier dédié, elles s'importent dans n'importe quel gabarit.

> [!tip] Logique dans Python, présentation dans le gabarit
> Calculs, tris complexes et accès aux données se font avant `render`, côté Python. Le gabarit ne devrait contenir que de la logique d'affichage : boucles, conditions simples, filtres. Un gabarit rempli de calculs devient aussi difficile à tester qu'à lire.

## Prérequis & suite

- [[Jinja — Index des fiches]] ← retour à l'index du module
- [[Jinja 01 — Templates, expressions & structures de contrôle]] ← fiche précédente du module
- [[Bases Python 05 — Fonctions]] ← lien : les macros reprennent paramètres et valeurs par défaut
- [[Jinja 03 — Environment, héritage & autoescape]] ← suite

Sources : [Jinja, le moteur de templates Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/jinja/)
