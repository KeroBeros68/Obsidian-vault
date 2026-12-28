#python #jinja #templating #heritage #securite

## Charger des gabarits depuis des fichiers — `Environment`

```python
from jinja2 import Environment, FileSystemLoader, select_autoescape

env = Environment(
    loader=FileSystemLoader("templates/"),
    autoescape=select_autoescape(["html", "xml"]),
)
gabarit = env.get_template("profil.html")
gabarit.render(nom="Alice")
```

`Template("...")` convient pour un cas isolé. Dès que les gabarits vivent dans des fichiers séparés, un `Environment` centralise le chargeur, les filtres personnalisés ([[Jinja 02 — Filtres, tests & macros]]) et les options, et met en cache les gabarits compilés.

## Héritage — `extends` et `block`

```jinja
{# base.html #}
<html>
<head><title>{% block titre %}Mon site{% endblock %}</title></head>
<body>
  <nav>...</nav>
  {% block contenu %}{% endblock %}
</body>
</html>
```

```jinja
{# profil.html #}
{% extends "base.html" %}
{% block titre %}Profil — {{ super() }}{% endblock %}
{% block contenu %}
  <h1>Bienvenue, {{ nom }}</h1>
{% endblock %}
```

Le gabarit enfant reprend toute la structure du parent et ne redéfinit que les blocs nommés. `{{ super() }}` insère le contenu du bloc parent au lieu de le remplacer entièrement.

> [!warning] `extends` doit être la première instruction
> Tout texte placé hors d'un `{% block %}` dans un gabarit enfant est ignoré : seul le contenu des blocs redéfinis apparaît dans la sortie.

## Inclusion — `include`

```jinja
{% include "pied_de_page.html" %}
```

`include` insère un autre gabarit tel quel, avec accès aux mêmes variables. `extends` sert à hériter d'une structure, `include` à réutiliser un fragment.

## Échappement automatique

```python
Template("Bonjour {{ nom }}").render(nom="<script>alert('xss')</script>")
# ❌ autoescape désactivé : le script est inséré tel quel → faille XSS

env = Environment(autoescape=True)
env.from_string("Bonjour {{ nom }}").render(nom="<script>alert('xss')</script>")
# ✅ 'Bonjour &lt;script&gt;alert(&#39;xss&#39;)&lt;/script&gt;'
```

> [!warning] L'échappement n'est pas actif par défaut
> `Template(...)` et `Environment()` instanciés à la main n'échappent rien. Flask l'active automatiquement pour les fichiers `.html`, pas Jinja seul. Tout gabarit qui produit du HTML servi à un navigateur doit activer `autoescape` (idéalement via `select_autoescape`).

```jinja
{{ contenu_html_de_confiance | safe }}
```

Le filtre `safe` désactive l'échappement pour une valeur précise. À réserver à du contenu dont on maîtrise totalement l'origine, jamais à une saisie utilisateur.

## Signaler les variables manquantes — `StrictUndefined`

```python
from jinja2 import Environment, StrictUndefined

env = Environment(undefined=StrictUndefined)
env.from_string("Bonjour {{ nmo }}").render(nom="Alice")
# lève UndefinedError au lieu d'afficher "Bonjour "
```

Par défaut, une variable indéfinie (faute de frappe comprise) s'affiche comme une chaîne vide, sans erreur. `StrictUndefined` fait échouer le rendu : pour un fichier de configuration généré, mieux vaut une erreur qu'une valeur silencieusement vide.

## Prérequis & suite

- [[Jinja — Index des fiches]] ← retour à l'index du module
- [[Jinja 02 — Filtres, tests & macros]] ← fiche précédente du module
- [[Stdlib Pratique 04 — YAML, PyYAML]] ← lien : générer une configuration à partir de données YAML
- [[Python — Home]] ← retour module Python

Sources : [Jinja, le moteur de templates Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/jinja/)
