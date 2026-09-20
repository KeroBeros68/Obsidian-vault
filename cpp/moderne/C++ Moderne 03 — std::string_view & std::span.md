#cpp #moderne #string_view #span #cpp17 #cpp20

## Le problème : `const std::string&` provoque parfois une allocation cachée

```cpp
void afficher(const std::string& s) { std::cout << s << "\n"; }

afficher("bonjour");   // ⚠️ construit un std::string TEMPORAIRE à partir du littéral, juste pour l'appel
```

> [!warning] Une conversion implicite peut coûter une allocation
> `"bonjour"` est un `const char*` (voir [[Bases C++ 06 — Tableaux & std::string]]) — pour l'adapter au paramètre `const std::string&`, le compilateur construit un `std::string` temporaire, ce qui peut allouer de la mémoire sur le tas juste pour la durée de l'appel, même si `afficher` ne fait que lire le contenu sans jamais en avoir besoin d'une copie possédée.

## `std::string_view` — une vue, sans copie ni possession

```cpp
#include <string_view>

void afficher(std::string_view s) { std::cout << s << "\n"; }

afficher("bonjour");                 // ✅ pas d'allocation — s pointe directement vers le littéral
afficher(std::string("monde"));       // ✅ pas de copie non plus — s pointe vers le buffer du std::string
```

`std::string_view` ne stocke qu'un pointeur et une longueur — une **vue** en lecture seule sur des caractères existants, jamais leur propriétaire. Aucune allocation, quelle que soit la source (littéral, `std::string`, tableau de `char`).

```cpp
std::string s = "bonjour le monde";
std::string_view vue = s;

vue.substr(0, 7)   // "bonjour" — O(1), ajuste juste pointeur + longueur, AUCUNE allocation
s.substr(0, 7)      // "bonjour" — alloue un NOUVEAU std::string pour le résultat
```

> [!tip] `substr()` sur une `string_view` est gratuit
> Contrairement à `std::string::substr()` qui alloue toujours une nouvelle chaîne, `std::string_view::substr()` se contente de recalculer son pointeur et sa longueur internes — un gain réel dès qu'un code découpe fréquemment des sous-chaînes sans avoir besoin de les posséder durablement.

## Le danger : une vue peut devenir pendante

```cpp
std::string_view creerVue() {
    std::string local = "temporaire";
    return local;   // ❌ local est détruit à la sortie de la fonction — la vue pointe dans le vide
}
```

> [!warning] `string_view` ne prolonge la durée de vie de rien
> Exactement le même risque qu'une référence pendante (voir [[Bases C++ 09 — Références]]) ou qu'un `c_str()` conservé trop longtemps (voir [[Bases C++ 06 — Tableaux & std::string]]) : `string_view` ne possède jamais les données qu'elle observe. Modifier ou détruire le `std::string`/tableau d'origine invalide toute `string_view` qui le référence, sans avertissement à la compilation.

## `std::span` (C++20) — généraliser l'idée à toute séquence contiguë

```cpp
#include <span>

int somme(std::span<const int> nums) {   // fonctionne sur vector, array, tableau C — sans copie
    int total = 0;
    for (int n : nums) total += n;
    return total;
}

std::vector<int> v = {1, 2, 3};
std::array<int, 3> a = {4, 5, 6};
int t[] = {7, 8, 9};

somme(v);   // ✅
somme(a);    // ✅
somme(t);     // ✅ — une seule fonction, trois types de conteneurs source différents
```

> [!info] `span` est à n'importe quel type ce que `string_view` est à `char`
> Avant `std::span`, une fonction générique sur une séquence contiguë (voir [[STL Conteneurs 01 — std::vector]] pour la contiguïté) devait soit être un template ([[Templates C++ 01 — Function templates]]), soit se limiter à un seul type de conteneur. `std::span<T>` (ou `std::span<const T>` en lecture seule) offre une vue non-possédante uniforme sur `vector<T>`, `array<T, N>` ou un tableau C-style, exactement comme `string_view` le fait spécifiquement pour les caractères.

> [!warning] Même danger que `string_view`
> `span`, comme `string_view`, ne possède jamais les données observées — devient pendant si la séquence source est détruite ou redimensionnée (un `push_back` sur le `vector` sous-jacent peut réallouer, voir [[STL Conteneurs 01 — std::vector]], invalidant le `span`) pendant que la vue existe encore.

## Prérequis & suite

- [[C++ Moderne — Index des fiches]] ← retour à l'index du module
- [[C++ Moderne 02 — std::variant]] ← précédent
- [[Bases C++ 06 — Tableaux & std::string]] ← prérequis (`c_str()`, danger similaire)
- [[C++ Moderne 04 — constexpr & consteval]] ← suite logique
