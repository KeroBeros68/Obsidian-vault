#python #stdlib-pratique #jinja #templating

## Un moteur de templates, pas un simple formatage de chaîne

Jinja (bibliothèque tierce, comme PyYAML et `requests`) résout un problème que les f-strings (voir [[Bases Python 10 — Formatage des chaînes (f-strings, format specs, t-strings)]]) ne couvrent pas bien : générer un texte structuré (page HTML, fichier de configuration) à partir d'un gabarit réutilisable, avec des boucles, des conditions et un héritage entre gabarits — sans mélanger logique Python et texte de sortie dans le même fichier source.

```bash
pip install jinja2
```

Très présent en dehors du Python "applicatif" pur : Flask et FastAPI l'utilisent pour le rendu HTML côté serveur, Ansible pour ses fichiers de configuration templatisés.

## Rendu minimal

```python
from jinja2 import Template

gabarit = Template("Bonjour {{ nom }}, vous avez {{ age }} ans.")
gabarit.render(nom="Alice", age=30)
# "Bonjour Alice, vous avez 30 ans."
```

`{{ ... }}` insère une expression évaluée ; `{% ... %}` introduit une instruction de contrôle (boucle, condition) — deux syntaxes distinctes, jamais interchangeables.

## Boucles et conditions dans le gabarit

```python
gabarit = Template("""
{% for utilisateur in utilisateurs %}
- {{ utilisateur.nom }} ({% if utilisateur.actif %}actif{% else %}inactif{% endif %})
{% endfor %}
""")

gabarit.render(utilisateurs=[
    {"nom": "Alice", "actif": True},
    {"nom": "Bob", "actif": False},
])
```

`utilisateur.nom` accède à l'attribut ou à la clé `nom` indifféremment — Jinja essaie l'accès attribut puis l'accès par clé, sans syntaxe différente entre un objet et un `dict`.

## Filtres — transformer une valeur à l'affichage

```python
Template("{{ nom | upper }}").render(nom="alice")           # "ALICE"
Template("{{ roles | join(', ') }}").render(roles=["admin", "user"])   # "admin, user"
Template("{{ surnom | default('Anonyme') }}").render(surnom=None)       # "Anonyme" (si None/absent)
```

Le filtre (`| nom_filtre`) transforme la valeur juste avant l'affichage, sans modifier la variable d'origine — plusieurs filtres s'enchaînent avec `|` successifs (`{{ nom | lower | trim }}`).

## Charger des gabarits depuis des fichiers — `Environment`

```python
from jinja2 import Environment, FileSystemLoader

env = Environment(loader=FileSystemLoader("templates/"))
gabarit = env.get_template("profil.html")
gabarit.render(nom="Alice")
```

Un `Template(...)` construit directement depuis une chaîne convient pour un cas isolé ; `Environment` + `FileSystemLoader` est la configuration normale dès que les gabarits vivent dans des fichiers `.html`/`.j2` séparés du code Python, avec coloration syntaxique et relecture facilitées.

## Héritage de gabarits — `extends` / `block`

```jinja
{# base.html #}
<html>
<body>
  {% block contenu %}contenu par défaut{% endblock %}
</body>
</html>
```

```jinja
{# page.html #}
{% extends "base.html" %}
{% block contenu %}
  <h1>Bienvenue, {{ nom }}</h1>
{% endblock %}
```

`page.html` hérite de toute la structure de `base.html` et ne redéfinit que le contenu du `block` nommé `contenu` — évite de dupliquer l'enveloppe commune (en-tête, pied de page) dans chaque gabarit.

## Échappement automatique — une protection, pas une option à activer soi-même

```python
env = Environment(loader=FileSystemLoader("templates/"), autoescape=True)
```

> [!warning] Sans `autoescape`, une valeur affichée peut injecter du HTML/JS
> ```python
> Template("Bonjour {{ nom }}").render(nom="<script>alert('xss')</script>")
> # autoescape=False (défaut de Template() seul) : le script est inséré tel quel dans la sortie
> # autoescape=True                              : affiché comme texte littéral, inoffensif
> ```
> Pour tout gabarit dont la sortie finale est du HTML réellement servi à un navigateur, `autoescape=True` doit être activé — c'est la configuration par défaut quand Jinja est utilisé via Flask ou FastAPI, mais pas quand `Template`/`Environment` sont instanciés directement à la main, comme dans les exemples ci-dessus.

## Prérequis & suite

- [[Stdlib Pratique — Index des fiches]] ← retour à l'index du module
- [[Stdlib Pratique 07 — requests, HTTP client]] ← fiche précédente du module
- [[Stdlib Pratique 03 — JSON, sérialisation & désérialisation]] ← lien : un gabarit généré à partir de données chargées en JSON
- [[Stdlib Pratique 04 — YAML, PyYAML]] ← lien : idem depuis un fichier YAML

Sources : [Jinja, le moteur de templates Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/jinja/)
