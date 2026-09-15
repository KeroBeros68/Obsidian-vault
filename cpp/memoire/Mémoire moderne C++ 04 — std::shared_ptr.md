#cpp #mémoire #shared_ptr #smart-pointers

## Propriété partagée par comptage de références

```cpp
#include <memory>

std::shared_ptr<int> a = std::make_shared<int>(42);   // ✅ forme recommandée
std::shared_ptr<int> b = a;                             // copie autorisée — contrairement à unique_ptr

std::cout << a.use_count();   // 2 — deux shared_ptr possèdent le même objet
```

Contrairement à [[Mémoire moderne C++ 03 — std::unique_ptr]], `shared_ptr` autorise la copie : plusieurs `shared_ptr` peuvent posséder **conjointement** le même objet. Un compteur de références, partagé entre toutes les copies, suit combien de `shared_ptr` pointent encore vers l'objet.

```cpp
{
    std::shared_ptr<int> a = std::make_shared<int>(42);
    {
        std::shared_ptr<int> b = a;      // compteur : 2
        std::cout << a.use_count();        // 2
    }                                      // b détruit → compteur : 1
    std::cout << a.use_count();            // 1
}   // a détruit → compteur : 0 → l'objet est libéré ICI, pas avant
```

> [!info] Libération au dernier `shared_ptr`
> L'objet géré n'est détruit que lorsque le **dernier** `shared_ptr` qui le possède est lui-même détruit (fin de portée, `reset()`, réaffectation) — pas avant. C'est ce qui rend `shared_ptr` adapté à un objet dont la durée de vie ne suit pas une seule portée bien délimitée (partagé entre plusieurs structures de données, par exemple).

## `make_shared` plutôt que `shared_ptr<T>(new T(...))`

```cpp
std::shared_ptr<int> a(new int(42));          // ⚠️ fonctionne, mais deux allocations séparées
std::shared_ptr<int> b = std::make_shared<int>(42);   // ✅ une seule allocation (objet + bloc de contrôle)
```

> [!tip] `make_shared` économise une allocation
> `shared_ptr` doit gérer, en plus de l'objet, un « bloc de contrôle » (compteur de références, entre autres). `make_shared` alloue l'objet et ce bloc **en une seule fois**, contre deux allocations séparées avec `shared_ptr<T>(new T(...))` — plus rapide, et plus sûr en cas d'exception entre les deux allocations.

## Le coût réel par rapport à `unique_ptr`

> [!info] `shared_ptr` n'est pas "gratuit"
> Chaque copie/destruction d'un `shared_ptr` incrémente/décrémente le compteur de références via une opération **atomique** (sûre entre threads), plus coûteuse qu'une simple opération arithmétique. `shared_ptr` occupe aussi deux pointeurs (objet + bloc de contrôle) contre un seul pour `unique_ptr`. Conséquence pratique : ne choisir `shared_ptr` que lorsque le partage réel de propriété est nécessaire, pas par défaut.

## Passer un `shared_ptr` en paramètre

```cpp
void observer(const std::shared_ptr<int>& p) {   // ✅ pas de copie, pas d'incrément atomique
    std::cout << *p << "\n";
}

void partager(std::shared_ptr<int> p) {            // copie volontaire — incrémente le compteur
    membre = p;                                       // p partagé avec un état qui doit survivre
}
```

> [!tip] `const&` sauf besoin explicite de partage
> Comme pour [[Bases C++ 06 — Tableaux & std::string]], passer par référence constante évite une copie coûteuse (ici, un incrément/décrément atomique) quand la fonction n'a pas besoin de devenir elle-même copropriétaire de l'objet.

## Le problème à venir : les cycles de références

```cpp
struct Noeud {
    std::shared_ptr<Noeud> suivant;
};

auto a = std::make_shared<Noeud>();
auto b = std::make_shared<Noeud>();
a->suivant = b;
b->suivant = a;   // ⚠️ cycle : a possède b, b possède a
```

> [!warning] Un cycle empêche le compteur d'atteindre zéro
> Ici, ni `a` ni `b` ne voient jamais leur compteur de références descendre à 0, même après que toutes les variables locales `a`/`b` sortent de portée — chacun est encore retenu par l'autre. Résultat : une fuite mémoire malgré l'usage de `shared_ptr`. La solution (`std::weak_ptr`) est détaillée dans [[Mémoire moderne C++ 05 — std::weak_ptr]].

## Prérequis & suite

- [[Mémoire moderne C++ — Index des fiches]] ← retour à l'index du module
- [[Mémoire moderne C++ 03 — std::unique_ptr]] ← précédent
- [[Bases C++ 09 — Références]] ← prérequis (`const&` en paramètre)
- [[Mémoire moderne C++ 05 — std::weak_ptr]] ← suite logique
