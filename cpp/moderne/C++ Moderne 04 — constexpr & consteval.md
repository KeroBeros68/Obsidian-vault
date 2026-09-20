#cpp #moderne #constexpr #consteval #cpp20

## Rappel — `constexpr` sur une variable

[[Bases C++ 02 — Variables, types & auto]] a introduit `constexpr` comme garantie qu'une valeur est connue à la compilation, plus fort que `const`. Cette fiche couvre `constexpr` sur une **fonction**, et sa variante plus stricte `consteval`.

## Fonction `constexpr` — évaluable à la compilation, mais pas obligée

```cpp
constexpr int carre(int n) {
    return n * n;
}

constexpr int a = carre(5);   // ✅ calculé entièrement à la compilation — 25 gravé dans le binaire

int valeurSaisie = /* ... lue au clavier ... */;
int b = carre(valeurSaisie);    // ✅ compile aussi — évalué normalement à l'EXÉCUTION cette fois
```

> [!info] Une fonction `constexpr` a une double vie
> Contrairement à ce que le nom pourrait suggérer, `constexpr` ne force pas l'évaluation à la compilation — elle l'**autorise**, quand tous les arguments sont eux-mêmes connus à la compilation. Avec un argument dont la valeur n'est connue qu'à l'exécution (`valeurSaisie`), la même fonction s'exécute normalement, comme une fonction ordinaire. C'est cette flexibilité qui permet à `carre` de servir aussi bien pour une taille de tableau statique (`int tab[carre(4)];`, voir [[Templates C++ 04 — Paramètres non-type & templates à plusieurs paramètres]]) que pour un calcul classique.

## `if constexpr` — branchement résolu à la compilation

```cpp
template<typename T>
auto valeurAbsolue(T x) {
    if constexpr (std::is_unsigned_v<T>) {
        return x;                // les types non signés n'ont pas besoin de valeur absolue
    } else {
        return x < 0 ? -x : x;
    }
}
```

> [!info] La branche non prise n'est même pas compilée
> Rappelé depuis [[Templates C++ 04 — Paramètres non-type & templates à plusieurs paramètres]] : contrairement à un `if` ordinaire (voir [[Bases C++ 04 — Conditions & boucles]]) où les deux branches doivent compiler quel que soit le chemin réellement emprunté à l'exécution, `if constexpr` élimine entièrement la branche non retenue **avant** la compilation du reste — utile en contexte de template quand une branche contiendrait du code invalide pour certains types (ici, appliquer l'unaire `-` à un type non signé produirait un avertissement, voire une erreur selon le contexte).

## `consteval` (C++20) — toujours à la compilation, sans exception

```cpp
consteval int carreImmediat(int n) {
    return n * n;
}

constexpr int a = carreImmediat(5);   // ✅ évalué à la compilation

int valeurSaisie = /* ... */;
int b = carreImmediat(valeurSaisie);    // ❌ erreur de compilation — argument non constant
```

> [!warning] `consteval` interdit tout appel avec un argument non constant
> Une « fonction immédiate » (*immediate function*) `consteval` ne peut être appelée que dans un contexte entièrement évaluable à la compilation — l'appeler avec une valeur connue seulement à l'exécution est une erreur de compilation, pas un simple retour à l'exécution normale comme pour `constexpr`. Utile quand un calcul n'a de sens que fait une fois pour toutes (validation d'une constante de configuration, génération d'une table à la compilation) et où un appel accidentel à l'exécution serait un bug de conception à détecter immédiatement.

## Quand choisir l'un ou l'autre

| | `constexpr` | `consteval` |
|---|---|---|
| Évaluation à la compilation | Possible | Obligatoire |
| Évaluation à l'exécution | Possible (repli automatique) | ❌ interdite |
| Cas d'usage | Fonction à usage mixte (compile-time ou non selon l'appelant) | Calcul qui ne doit **jamais** s'exécuter à l'exécution |

> [!tip] `constexpr` par défaut, `consteval` par exception
> `constexpr` couvre l'immense majorité des cas — une fonction potentiellement utilisable dans les deux contextes sans code dupliqué. Réserver `consteval` aux fonctions dont l'exécution à l'exécution n'aurait tout simplement pas de sens (générer un identifiant unique à la compilation, valider un format de chaîne littérale...).

## Prérequis & suite

- [[C++ Moderne — Index des fiches]] ← retour à l'index du module
- [[C++ Moderne 03 — std::string_view & std::span]] ← précédent
- [[Bases C++ 02 — Variables, types & auto]] ← prérequis (`constexpr` sur variable)
- [[Templates C++ 04 — Paramètres non-type & templates à plusieurs paramètres]] ← prérequis (premier aperçu, `if constexpr`)
- [[C++ Moderne 05 — Ranges (C++20)]] ← suite logique
