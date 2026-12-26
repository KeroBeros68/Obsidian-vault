#python #stdlib-pratique #pièges #erreurs #debugging

## 🪤 Piège 1 — Ouvrir en `"w"` croyant ajouter du contenu

```python
with open("historique.log", "w") as f:   # ❌ tronque tout l'existant
    f.write("nouvelle entrée\n")
```

> [!warning] Symptôme
> Le fichier ne contient plus que la dernière écriture — tout l'historique précédent a disparu dès l'ouverture, pas seulement au moment du `write`. Voir [[Stdlib Pratique 01 — Fichiers, lecture & écriture]] — `"a"` est le mode correct pour ajouter.

---

## 🪤 Piège 2 — Oublier `encoding="utf-8"` sur un fichier texte

```python
with open("data.txt") as f:   # ❌ dépend de l'encodage par défaut du système
    contenu = f.read()
```

Fonctionne souvent sur Linux/macOS (UTF-8 par défaut), lève `UnicodeDecodeError` sur une machine où l'encodage par défaut diffère, pour un fichier strictement identique.

---

## 🪤 Piège 3 — `mkdir()` sans `parents=True` sur un chemin à plusieurs niveaux

```python
Path("a/b/c").mkdir()   # ❌ FileNotFoundError si "a/b" n'existe pas déjà
```

Voir [[Stdlib Pratique 02 — Pathlib, chemins orientés objet]] — `parents=True, exist_ok=True` couvre le cas général.

---

## 🪤 Piège 4 — `yaml.load()` sans `Loader` explicite sur un contenu non maîtrisé

```python
config = yaml.load(contenu_utilisateur)   # ❌ peut exécuter du code arbitraire
config = yaml.safe_load(contenu_utilisateur)   # ✅
```

Voir [[Stdlib Pratique 04 — YAML, PyYAML]] — `safe_load` doit être le réflexe, pas l'exception.

---

## 🪤 Piège 5 — Une valeur YAML `no`/`yes`/`on`/`off` interprétée comme un booléen

```yaml
pays: no   # ❌ devient pays: False, pas la chaîne "no"
```

Toujours mettre entre guillemets une valeur censée rester du texte si elle ressemble à un mot-clé booléen YAML — voir [[Stdlib Pratique 04 — YAML, PyYAML]].

---

## 🪤 Piège 6 — Utiliser `logging.info(...)` directement dans du code réutilisable

```python
# mon_module.py
import logging
logging.info("démarrage")   # ❌ passe par le logger racine implicite, partagé par tout le programme
```

Dans un module destiné à être importé ailleurs, toujours créer `logger = logging.getLogger(__name__)` — voir [[Stdlib Pratique 05 — Logging, niveaux, handlers & getLogger]].

---

## 🪤 Piège 7 — Comparer un `datetime` naïf et un `datetime` aware

```python
naif = datetime.now()
conscient = datetime.now(timezone.utc)
naif < conscient   # ❌ TypeError: can't compare offset-naive and offset-aware datetimes
```

Mélanger les deux casse dès la première comparaison croisée — voir [[Stdlib Pratique 06 — datetime, création, arithmétique & fuseaux horaires]], rester en UTC *aware* partout évite le problème.

---

## 🪤 Piège 8 — Oublier `timeout` sur une requête HTTP

```python
requests.get("https://api-lente.exemple.com/")   # ❌ peut bloquer indéfiniment
requests.get("https://api-lente.exemple.com/", timeout=5)   # ✅
```

Voir [[Stdlib Pratique 07 — requests, HTTP client]] — `timeout` doit être systématique, pas une option de confort.

---

## 🪤 Piège 9 — Ignorer un code 404/500 sans `raise_for_status()`

```python
reponse = requests.get("https://api.exemple.com/utilisateurs/999")
donnees = reponse.json()   # ❌ traite un corps d'erreur comme une réponse normale
```

`requests` ne lève jamais d'exception sur un code d'erreur HTTP par défaut — voir [[Stdlib Pratique 07 — requests, HTTP client]], `raise_for_status()` ou une vérification explicite de `status_code` sont nécessaires.

---

## 🪤 Piège 10 — Gabarit Jinja sans `autoescape` produisant du HTML

```python
Template("Bonjour {{ nom }}").render(nom="<script>alert('xss')</script>")
# ❌ sans autoescape, le script est inséré tel quel dans la sortie
```

Voir [[Stdlib Pratique 08 — Jinja, moteur de templates]] — `autoescape=True` est indispensable dès que la sortie est du HTML réellement servi à un navigateur.

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `"w"` croyant ajouter | `"a"` pour ajouter sans tronquer |
| `encoding` omis | Toujours préciser `encoding="utf-8"` sur un fichier texte |
| `mkdir()` sur un chemin profond | `parents=True, exist_ok=True` |
| `yaml.load()` sans Loader | `yaml.safe_load()` systématiquement |
| `no`/`yes` interprété comme booléen | Guillemets explicites sur le texte ambigu |
| `logging.info()` global dans un module | `logging.getLogger(__name__)` dans tout code réutilisable |
| `datetime` naïf comparé à un aware | Rester en UTC *aware* partout |
| `timeout` omis sur une requête HTTP | Toujours préciser `timeout=` |
| Code d'erreur HTTP ignoré | `raise_for_status()` ou vérifier `status_code` |
| Gabarit HTML sans `autoescape` | `autoescape=True` dès que la sortie est du HTML servi à un navigateur |
