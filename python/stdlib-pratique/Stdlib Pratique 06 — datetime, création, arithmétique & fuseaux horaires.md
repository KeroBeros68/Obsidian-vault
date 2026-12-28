#python #stdlib-pratique #datetime

## Les quatre types principaux

```python
from datetime import date, time, datetime, timedelta

date(2026, 12, 26)              # date seule, sans heure
time(14, 30, 0)                 # heure seule, sans date
datetime(2026, 12, 26, 14, 30)  # date + heure combinées
timedelta(days=3, hours=2)      # une durée, pas un instant
```

`date` et `time` représentent chacun une moitié de l'information ; `datetime` combine les deux. `timedelta` n'est pas un instant mais un **écart** — le résultat d'une soustraction entre deux `datetime`, ou une durée à ajouter/soustraire.

## Obtenir l'instant courant

```python
datetime.now()           # date + heure locales actuelles
date.today()               # juste la date actuelle
datetime.now(timezone.utc)  # date + heure en UTC, avec fuseau explicite
```

## Arithmétique avec `timedelta`

```python
maintenant = datetime.now()
dans_une_semaine = maintenant + timedelta(weeks=1)
il_y_a_3_jours = maintenant - timedelta(days=3)

debut = datetime(2026, 1, 1)
fin = datetime(2026, 12, 26)
ecart = fin - debut            # timedelta(days=359)
ecart.days                      # 359
ecart.total_seconds()           # durée totale en secondes, utile pour comparer à un seuil
```

`timedelta` gère les dépassements automatiquement — ajouter `timedelta(days=5)` au 30 décembre bascule correctement sur l'année suivante, sans logique à écrire soi-même pour les fins de mois ou d'année.

## Formater et parser : `strftime` / `strptime`

```python
maintenant = datetime(2026, 12, 26, 14, 30)
maintenant.strftime("%d/%m/%Y %H:%M")    # "26/12/2026 14:30"
maintenant.strftime("%A %d %B %Y")       # "Saturday 26 December 2026" (dépend de la locale)

datetime.strptime("26/12/2026", "%d/%m/%Y")   # datetime(2026, 12, 26, 0, 0) — reconstruit depuis du texte
```

| Code | Signification |
|---|---|
| `%Y` / `%y` | Année sur 4 / 2 chiffres |
| `%m` / `%d` | Mois / jour, sur 2 chiffres |
| `%H` / `%M` / `%S` | Heure / minute / seconde |
| `%A` / `%B` | Nom complet du jour / du mois (dépend de la locale) |

> [!tip] `isoformat()` plutôt qu'un format personnalisé pour stocker ou transmettre une date
> ```python
> maintenant.isoformat()   # "2026-12-26T14:30:00" — format ISO 8601, non ambigu
> datetime.fromisoformat("2026-12-26T14:30:00")   # reconstruit directement, sans format à préciser
> ```
> Contrairement à un format `strftime` personnalisé, l'ISO 8601 est non ambigu (ordre année-mois-jour toujours identique) et se reconstruit sans avoir à retenir le format exact utilisé à l'écriture — le bon choix pour stocker une date en JSON (voir [[Stdlib Pratique 03 — JSON, sérialisation & désérialisation]]) ou dans un fichier de log.

## Naïf vs "aware" — le piège central des fuseaux horaires

```python
naif = datetime.now()                    # pas d'information de fuseau — "naïf"
conscient = datetime.now(timezone.utc)   # porte explicitement son fuseau — "aware"

naif == conscient   # ❌ TypeError : impossible de comparer un naïf et un aware
```

Un `datetime` **naïf** ne sait pas à quel fuseau horaire il appartient — `datetime.now()` sans argument renvoie l'heure locale de la machine, sans le dire explicitement nulle part dans l'objet. Un `datetime` **aware** porte cette information (`tzinfo`), ce qui permet de le comparer ou de le convertir correctement vers un autre fuseau.

```python
from zoneinfo import ZoneInfo   # stdlib depuis Python 3.9, remplace l'ancien pytz tiers

paris = datetime.now(ZoneInfo("Europe/Paris"))
tokyo = paris.astimezone(ZoneInfo("Asia/Tokyo"))   # même instant, fuseau différent
```

> [!warning] Mélanger naïf et aware casse silencieusement, jusqu'à l'exception
> Deux `datetime` naïfs se comparent sans erreur mais en supposant implicitement le même fuseau — correct tant que tout le code tourne dans un seul fuseau, faux dès qu'une donnée vient d'ailleurs (un serveur en UTC, un utilisateur dans un autre pays). Stocker et manipuler en UTC (`datetime.now(timezone.utc)`), convertir vers un fuseau local seulement à l'affichage final, évite la classe entière de bugs liés aux fuseaux horaires.

## Prérequis & suite

- [[Stdlib Pratique — Index des fiches]] ← retour à l'index du module
- [[Stdlib Pratique 05 — Logging, niveaux, handlers & getLogger]] ← fiche précédente du module
- [[Stdlib Pratique 03 — JSON, sérialisation & désérialisation]] ← lien : sérialiser une date (`isoformat()` + `default=`)
- [[Bases Python 10 — Formatage des chaînes (f-strings, format specs, t-strings)]] ← lien : insérer un `strftime` directement dans une f-string
- [[requests — Index des fiches]] ← suite : appeler une API HTTP (module dédié)

Sources : [Manipuler les dates et heures en Python — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/datetime/)
