#dev #regex #pièges #erreurs #debugging

## 🪤 Piège 1 — Le point non échappé

```
192.168.1.1    motif : 192.168.1.1     ❌ correspond aussi à "192x168y1z1"
               motif : 192\.168\.1\.1  ✅ le point devient littéral
```

> [!warning] `.` signifie « n'importe quel caractère »
> Un point non échappé dans une adresse IP, un nom de domaine ou une extension de fichier fonctionne sur les exemples testés, mais accepte aussi des chaînes qui n'ont rien à voir.

---

## 🪤 Piège 2 — Quantificateur gourmand qui avale trop

```
<.+>   sur "<b>gras</b>"   → toute la chaîne, pas seulement <b>
```

Voir [[Regex 04 — Gourmand vs paresseux, frontières & références arrière]] : utiliser `<.+?>` ou, mieux, la classe négative `<[^>]+>`.

---

## 🪤 Piège 3 — Oublier les chaînes brutes en Python

```python
re.search("\d+\b", texte)    # ❌ "\b" devient le caractère backspace
re.search(r"\d+\b", texte)   # ✅
```

> [!tip] Le préfixe `r` systématiquement
> Toutes les regex Python s'écrivent en chaîne brute `r"..."`, même quand elles ne contiennent pas encore d'antislash.

---

## 🪤 Piège 4 — `re.match` ne cherche qu'au début

`re.match(r"\d+", "commande 42")` renvoie `None` : le motif n'est testé qu'en position 0. Pour chercher n'importe où, `re.search` ; pour valider la chaîne entière, `re.fullmatch` (voir [[Regex 05 — Python avancé (groupes nommés, finditer, verbose)]]).

---

## 🪤 Piège 5 — Valider sans ancrer

```
motif : \d{5}     sur "750011234"   → correspond (5 chiffres trouvés au milieu)
motif : ^\d{5}$   sur "750011234"   → ne correspond pas ✅
```

Une validation sans `^...$` (ou sans `fullmatch`) vérifie seulement que le motif apparaît quelque part, pas que l'entrée entière respecte le format.

---

## 🪤 Piège 6 — Retour arrière catastrophique (ReDoS)

```
motif : ^(a+)+$     sur "aaaaaaaaaaaaaaaaaaaaaaaaaaaa!"
```

> [!warning] Quantificateurs imbriqués + échec = temps exponentiel
> Quand la correspondance échoue (ici à cause du `!` final), le moteur essaie toutes les façons de répartir les `a` entre le `+` intérieur et le `+` extérieur : le nombre d'essais double à chaque caractère ajouté. Une entrée de quelques dizaines de caractères peut bloquer un processus pendant des minutes. Appliqué à une saisie utilisateur, c'est une faille de déni de service (ReDoS).

> [!tip] Éviter les répétitions de répétitions
> Réécrire `(a+)+` en `a+`, `(\w+\s?)+` en un motif sans ambiguïté, et limiter la longueur des entrées avant de leur appliquer une regex.

---

## 🪤 Piège 7 — BRE par défaut dans `grep` et `sed`

`grep "a+"` cherche littéralement « a+ » : en syntaxe basique, `+`, `?`, `{}` et `|` doivent être échappés. `grep -E` / `sed -E` activent la syntaxe étendue (voir [[Regex 02 — grep, sed et awk en Bash]]).

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Point non échappé | `\.` pour un point littéral |
| Gourmand qui avale trop | `+?`, ou classe négative `[^>]+` |
| Chaîne non brute en Python | Toujours `r"..."` |
| `re.match` au lieu de `re.search` | `search` pour chercher, `fullmatch` pour valider |
| Validation non ancrée | `^...$` ou `re.fullmatch` |
| Retour arrière catastrophique | Pas de quantificateurs imbriqués ambigus, limiter la taille des entrées |
| BRE par défaut | `grep -E`, `sed -E` |
