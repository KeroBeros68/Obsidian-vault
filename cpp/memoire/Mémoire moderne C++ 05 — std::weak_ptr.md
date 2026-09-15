#cpp #mémoire #weak_ptr #smart-pointers

## Une référence qui ne possède pas l'objet

`std::weak_ptr` observe un objet géré par un `std::shared_ptr`, **sans** incrémenter son compteur de références (voir [[Mémoire moderne C++ 04 — std::shared_ptr]]) — sans empêcher sa destruction, contrairement à une copie de `shared_ptr`.

```cpp
std::shared_ptr<int> a = std::make_shared<int>(42);
std::weak_ptr<int> w = a;   // observe a, sans participer au comptage

std::cout << a.use_count();   // 1 — w n'a pas incrémenté le compteur
```

## Résoudre le cycle de la fiche précédente

```cpp
struct Noeud {
    std::shared_ptr<Noeud> suivant;
    std::weak_ptr<Noeud> precedent;   // ✅ weak_ptr — casse le cycle
};

auto a = std::make_shared<Noeud>();
auto b = std::make_shared<Noeud>();
a->suivant = b;         // a possède b (shared_ptr)
b->precedent = a;        // b observe a, sans le posséder (weak_ptr)

// a sort de portée → son compteur passe à 0 (b->precedent ne compte pas) → a détruit
// b détruit ensuite normalement, sans jamais former de cycle
```

> [!info] Qui doit être `weak_ptr` dans une relation bidirectionnelle
> Dans une relation où deux objets se référencent mutuellement (liste doublement chaînée, parent/enfant, observateur/observé), un seul sens de la relation doit rester `shared_ptr` (la propriété réelle) — l'autre sens devient `weak_ptr` (une simple référence d'accès). Typiquement : un parent possède ses enfants (`shared_ptr`), un enfant référence son parent sans le posséder (`weak_ptr`).

## Accéder à l'objet : `lock()`

Un `weak_ptr` ne peut pas être déréférencé directement — l'objet observé a pu être détruit entre-temps.

```cpp
std::weak_ptr<int> w = a;

std::shared_ptr<int> temp = w.lock();   // renvoie un shared_ptr valide, ou vide si l'objet n'existe plus
if (temp) {
    std::cout << *temp << "\n";           // ✅ accès sûr — temp maintient l'objet vivant pendant l'usage
} else {
    std::cout << "objet déjà détruit\n";
}
```

```cpp
int* p = *w;   // ❌ erreur de compilation — weak_ptr n'a pas d'operator*/operator->
```

> [!warning] Toujours passer par `lock()` avant utilisation
> `w.lock()` renvoie un `shared_ptr` temporaire — vide (convertible en `false`) si l'objet a déjà été détruit, valide sinon. Le temps de cet accès, ce `shared_ptr` temporaire incrémente le compteur de références, garantissant que l'objet ne peut pas être détruit *pendant* qu'on l'utilise, même depuis un autre thread.

## Vérifier sans obtenir de propriété : `expired()`

```cpp
if (w.expired()) {
    std::cout << "l'objet n'existe plus\n";
}
```

> [!info] `expired()` vs `lock()`
> `expired()` répond juste à la question « l'objet existe-t-il encore ? », sans obtenir d'accès. Entre l'appel à `expired()` et une utilisation ultérieure, l'objet pourrait être détruit entre-temps (notamment en contexte multithread) — `lock()` est la façon sûre d'obtenir un accès garanti valide pendant sa durée d'utilisation.

## Cas d'usage typiques

- **Casser un cycle de références** (exemple ci-dessus).
- **Cache** : le cache observe des objets via `weak_ptr` sans empêcher leur libération quand plus personne d'autre ne les possède.
- **Observateur** : un objet observateur référence le sujet observé sans prolonger sa durée de vie au-delà de ce que ses propriétaires réels décident.

## Prérequis & suite

- [[Mémoire moderne C++ — Index des fiches]] ← retour à l'index du module
- [[Mémoire moderne C++ 04 — std::shared_ptr]] ← précédent, prérequis direct (comptage de références, cycles)
- [[Mémoire moderne C++ 06 — Références rvalue & std::move]] ← suite logique
