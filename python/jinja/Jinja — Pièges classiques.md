#python #jinja #pièges #erreurs #debugging

## 🪤 Piège 1 — HTML généré sans `autoescape`

```python
Template("Bonjour {{ nom }}").render(nom="<script>alert('xss')</script>")
# ❌ le script est inséré tel quel dans la page
```

> [!warning] Faille XSS
> Instancié à la main, Jinja n'échappe rien par défaut. Tout gabarit produisant du HTML servi à un navigateur doit activer `autoescape`. Voir [[Jinja 03 — Environment, héritage & autoescape]].

---

## 🪤 Piège 2 — Faute de frappe silencieuse sur une variable

```jinja
Bonjour {{ nmo }}   {# affiche "Bonjour " sans aucune erreur #}
```

Une variable indéfinie devient une chaîne vide. `Environment(undefined=StrictUndefined)` transforme ce cas en erreur explicite.

---

## 🪤 Piège 3 — `default` qui ne remplace pas `None`

```jinja
{{ surnom | default("Anonyme") }}         {# surnom = None → affiche "None" #}
{{ surnom | default("Anonyme", true) }}   {# ✅ remplace aussi None, "" et 0 #}
```

---

## 🪤 Piège 4 — Contenu hors `block` dans un gabarit enfant

Dans un gabarit qui commence par `{% extends %}`, tout ce qui est écrit en dehors d'un `{% block %}` disparaît de la sortie, sans avertissement.

---

## 🪤 Piège 5 — Lignes vides parasites

Chaque balise `{% %}` laisse sa ligne dans la sortie. Pour un fichier de configuration, utiliser les variantes `{%-` / `-%}` (voir [[Jinja 01 — Templates, expressions & structures de contrôle]]) ou les options `trim_blocks` et `lstrip_blocks` de l'`Environment`.

---

## 🪤 Piège 6 — `safe` appliqué à une saisie utilisateur

`{{ commentaire | safe }}` annule l'échappement : si `commentaire` vient d'un utilisateur, la faille XSS revient. `safe` ne s'applique qu'à du HTML produit par le code lui-même.

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| HTML sans échappement | `autoescape=True` ou `select_autoescape` |
| Variable mal orthographiée silencieuse | `undefined=StrictUndefined` |
| `default` ignore `None` | `default(valeur, true)` |
| Texte hors `block` dans un enfant | Tout contenu dans un `{% block %}` |
| Lignes vides parasites | `{%-` / `-%}`, `trim_blocks`, `lstrip_blocks` |
| `safe` sur une saisie utilisateur | Réserver `safe` au contenu de confiance |
