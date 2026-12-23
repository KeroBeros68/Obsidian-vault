#math #equations-polynomiales #pièges #erreurs

## 🪤 Piège 1 — Annoncer le degré avant d'avoir réduit

```
3·X² + 2·X − 3·X² + 5 = 0   ← a l'air d'être degré 2

Réduction : (3 − 3)·X² + 2·X + 5 = 0
          →            2·X + 5 = 0   ← en réalité degré 1
```

Le degré se lit **après** réduction, jamais sur l'équation telle qu'elle a été écrite.

---

## 🪤 Piège 2 — Confondre Δ = 0 avec "pas de solution"

```
Δ = 0   ❌  "aucune racine"
Δ = 0   ✅  une racine réelle, double : X = −b / 2a
```

La parabole est tangente à l'axe des abscisses — elle le touche, elle ne le manque pas. Il existe bien une solution.

---

## 🪤 Piège 3 — S'arrêter à "pas de solution réelle" quand Δ < 0

```
Δ < 0   ❌  conclure qu'il n'y a pas de solution
Δ < 0   ✅  deux solutions complexes conjuguées : X = −b/2a ± i·√|Δ|/2a
```

L'équation a toujours deux racines dans le plan complexe. "Pas de racine réelle" et "pas de racine" ne sont pas la même affirmation.

---

## 🪤 Piège 4 — Oublier que `a = 0` change tout

```
a·X² + b·X + c = 0,  avec a = 0
❌  appliquer quand même la formule du discriminant (division par 2a = 0)
✅  retomber sur une équation de degré 1 : b·X + c = 0
```

La forme `a·X² + b·X + c = 0` suppose `a ≠ 0` par définition du second degré. Si `a = 0` après réduction, l'équation n'est plus du second degré — voir [[Équations polynomiales 01 — Forme réduite & degré d'une équation polynomiale]].

---

## Récapitulatif rapide

| Piège | À retenir |
|-------|-----------|
| Degré annoncé trop tôt | Toujours réduire avant de lire le degré |
| Δ = 0 | Racine double, pas absence de racine |
| Δ < 0 | Deux racines complexes, pas absence de racine |
| a = 0 | L'équation retombe en degré 1 (ou 0) |
