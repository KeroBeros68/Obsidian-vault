#cpp #moderne #optional #cpp17

## Le problème : représenter une valeur potentiellement absente

```cpp
int trouverIndex(const std::vector<int>& v, int valeur) {
    for (size_t i = 0; i < v.size(); i++) {
        if (v[i] == valeur) return i;
    }
    return -1;   // ⚠️ -1 est-il une vraie valeur d'échec, ou un indice invalide qui ressemble à un indice ?
}
```

> [!warning] Les valeurs sentinelles sont ambiguës et faciles à mal interpréter
> `-1`, `nullptr`, `0` utilisés comme « pas de résultat » se confondent parfois avec de vraies valeurs, et rien dans le type de retour ne rappelle à l'appelant de vérifier l'absence — [[Exceptions C++ 05 — Garanties de sécurité & bonnes pratiques]] a déjà signalé le problème inverse (utiliser une exception pour un cas attendu et fréquent, ce qui n'est pas non plus la bonne solution).

## `std::optional<T>` — une valeur, ou son absence, explicitement

```cpp
#include <optional>

std::optional<int> trouverIndex(const std::vector<int>& v, int valeur) {
    for (size_t i = 0; i < v.size(); i++) {
        if (v[i] == valeur) return i;
    }
    return std::nullopt;   // ✅ absence explicite, distincte de toute valeur réelle
}

auto resultat = trouverIndex({1, 2, 3}, 5);
if (resultat.has_value()) {
    std::cout << "trouvé à l'indice " << resultat.value() << "\n";
} else {
    std::cout << "absent\n";
}
```

`std::optional<T>` stocke soit une valeur de type `T`, soit rien (`std::nullopt`) — le type de retour lui-même documente qu'une absence est un cas normal à gérer, sans recourir à une exception ni à une valeur sentinelle arbitraire.

## Accès à la valeur

```cpp
std::optional<int> o = 42;

if (o) { std::cout << *o; }              // ✅ operator bool + operator* — comme un pointeur
if (o.has_value()) { std::cout << o.value(); }   // ✅ équivalent, plus explicite

std::optional<int> vide;
vide.value();     // ❌ lève std::bad_out_of_range... en réalité std::bad_optional_access
*vide;              // ❌ comportement indéterminé — pas de vérification, comme *nullptr
```

> [!warning] `value()` lève, `operator*` ne vérifie rien
> `value()` lève `std::bad_optional_access` (voir [[Exceptions C++ 02 — Hiérarchie std::exception]]) si l'`optional` est vide — un échec sûr et détectable. `*o`/`o->` supposent que l'appelant a déjà vérifié `has_value()` (ou `if (o)`), exactement comme déréférencer un pointeur suppose qu'il n'est pas `nullptr` — voir [[Bases C++ 09 — Références]].

## `value_or` — une valeur de repli sans branche explicite

```cpp
std::optional<int> o;
int x = o.value_or(0);   // 0 — valeur de repli si o est vide, sans if/else à écrire
```

## Pourquoi pas juste un pointeur ?

```cpp
int* trouverPointeur(std::vector<int>& v, int valeur) { /* ... retourne &v[i] ou nullptr ... */ }
```

> [!info] `optional` stocke la valeur, pas une adresse
> Un pointeur nullable pose des questions supplémentaires : qui possède la mémoire pointée, faut-il la libérer, reste-t-elle valide après le retour de la fonction ? `std::optional<T>` stocke directement une copie de `T` (ou rien) — pas d'allocation dynamique, pas de question de propriété, sémantique de valeur habituelle (copiable, déplaçable comme n'importe quel type, voir [[Mémoire moderne C++ 07 — Constructeur & affectation par déplacement]]).

## Prérequis & suite

- [[C++ Moderne — Index des fiches]] ← retour à l'index du module
- [[Exceptions C++ 05 — Garanties de sécurité & bonnes pratiques]] ← prérequis direct (motivation initiale)
- [[C++ Moderne 02 — std::variant]] ← suite logique
