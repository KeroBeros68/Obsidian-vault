#cpp #stl #hash #unordered_map

## Rappel du problème

[[STL Conteneurs 04 — std::map & std::unordered_map]] a montré qu'un type utilisateur doit spécialiser `std::hash<T>` pour servir de clé dans `unordered_map`/`unordered_set`. Pour un type à un seul champ, hacher ce champ suffit. Pour un type à **plusieurs champs**, il faut combiner leurs hachages individuels en une seule valeur — c'est ce que fait `hash_combine`.

```cpp
struct Point {
    int x, y;
    bool operator==(const Point&) const = default;   // requis, voir plus bas
};

std::unordered_map<Point, std::string> carte;   // ❌ toujours une erreur sans std::hash<Point>
```

## Les mauvaises approches — et pourquoi elles collisionnent

```cpp
// ❌ Hacher un seul champ
struct HashPointNaif1 {
    size_t operator()(const Point& p) const {
        return std::hash<int>{}(p.x);   // ignore p.y — TOUS les points de même x collisionnent
    }
};
```

```cpp
// ❌ XOR direct des hachages
struct HashPointNaif2 {
    size_t operator()(const Point& p) const {
        return std::hash<int>{}(p.x) ^ std::hash<int>{}(p.y);
    }
};

Point a{1, 2};
Point b{2, 1};
// hash(a) == hash(b) — XOR est commutatif, l'ordre des champs se perd complètement

Point c{5, 5};
// hash(c) == hash(x) ^ hash(x) == 0 — TOUT point avec x == y hache à 0
```

> [!warning] Le XOR simple perd de l'information structurelle
> `a ^ b == b ^ a` (commutatif) et `a ^ a == 0` — deux propriétés désastreuses pour une fonction de hachage. `Point{1,2}` et `Point{2,1}` obtiennent le même hachage malgré des champs différents, et tout point avec deux champs identiques hache systématiquement à la même valeur. Une bonne fonction de hachage doit produire des résultats bien répartis même pour des entrées structurellement proches.

## `hash_combine` — la formule canonique

```cpp
template<typename T>
void hash_combine(std::size_t& seed, const T& valeur) {
    seed ^= std::hash<T>{}(valeur) + 0x9e3779b9 + (seed << 6) + (seed >> 2);
}
```

> [!info] D'où vient cette formule
> Popularisée par Boost (`boost::hash_combine`), c'est l'idiome de facto en C++ pour combiner des hachages — la bibliothèque standard n'offre toujours aucun équivalent officiel à ce jour. `0x9e3779b9` est dérivé du nombre d'or (2³² / φ) : une constante qui, ajoutée à chaque étape, casse les régularités qu'un simple XOR ou une simple addition laisseraient passer. Le décalage du `seed` existant (`<< 6`, `>> 2`) avant de le réintégrer répand les bits sur toute la largeur du résultat, plutôt que de les laisser se cumuler dans les bits de poids faible.

## Spécialiser `std::hash` avec `hash_combine`

```cpp
struct Point {
    int x, y;
    bool operator==(const Point&) const = default;
};

namespace std {
    template<>
    struct hash<Point> {
        size_t operator()(const Point& p) const {
            size_t seed = 0;
            hash_combine(seed, p.x);
            hash_combine(seed, p.y);
            return seed;
        }
    };
}

std::unordered_map<Point, std::string> carte;
carte[{1, 2}] = "A";   // ✅ compile — Point est maintenant hachable
```

```cpp
Point a{1, 2}, b{2, 1}, c{5, 5};
// hash(a) != hash(b) != hash(c) — ordre des champs et champs identiques distingués correctement
```

> [!warning] `operator==` reste obligatoire, en plus de `std::hash`
> Une table de hachage vérifie l'égalité réelle des clés en cas de collision de hachage (deux clés différentes peuvent légitimement produire le même hachage) — `std::hash<Point>` seule ne suffit jamais, `Point` a aussi besoin d'un `operator==` cohérent (voir [[POO C++ 08 — Surcharge d'opérateurs]] et [[Bases C++ 03 — Opérateurs & expressions]] pour `= default`).

## Le contrat entre `==` et `hash`

> [!info] Deux objets égaux DOIVENT avoir le même hachage
> C'est la seule règle réellement obligatoire : si `a == b`, alors `hash(a) == hash(b)` doit toujours être vrai — sinon `unordered_map`/`unordered_set` ne retrouvent plus une clé pourtant présente (elle est cherchée dans le mauvais compartiment interne de la table). L'inverse n'est pas exigé : deux objets différents peuvent parfaitement partager le même hachage (une collision), la table sait gérer ce cas via `operator==`. Toujours faire correspondre exactement les champs utilisés dans `hash_combine` à ceux comparés dans `operator==` — omettre un champ dans l'un des deux viole le contrat.

## Combiner plus de deux champs, ou des champs de types différents

```cpp
struct Personne {
    std::string nom;
    int age;
    double taille;
    bool operator==(const Personne&) const = default;
};

namespace std {
    template<>
    struct hash<Personne> {
        size_t operator()(const Personne& p) const {
            size_t seed = 0;
            hash_combine(seed, p.nom);      // std::hash<std::string> existe déjà
            hash_combine(seed, p.age);
            hash_combine(seed, p.taille);
            return seed;
        }
    };
}
```

`hash_combine` étant un template, il fonctionne avec n'importe quel type déjà pourvu d'un `std::hash` (types de base, `std::string`, un autre type utilisateur déjà spécialisé...) — appeler `hash_combine` une fois par champ, dans un ordre fixe et cohérent, suffit à construire un hachage correct pour un nombre arbitraire de champs.

## Prérequis & suite

- [[STL Conteneurs — Index des fiches]] ← retour à l'index du module
- [[STL Conteneurs 04 — std::map & std::unordered_map]] ← prérequis direct (le problème que cette fiche résout)
- [[Templates C++ 03 — Spécialisation]] ← prérequis (spécialiser `std::hash<T>`)
- [[POO C++ 08 — Surcharge d'opérateurs]] ← prérequis (`operator==`, contrat hash/égalité)
- [[SD 08 — Table de hachage (Hash Map)]] ← théorie générale des tables de hachage et des collisions
