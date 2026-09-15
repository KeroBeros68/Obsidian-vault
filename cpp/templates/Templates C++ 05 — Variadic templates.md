#cpp #templates #variadic

## Le problème : un nombre d'arguments inconnu à l'avance

Ni un function template classique ([[Templates C++ 01 — Function templates]]) ni une surcharge fixe (voir [[Bases C++ 05 — Fonctions]]) ne permettent d'écrire une seule fonction acceptant 1, 2, 5 ou 10 arguments de types potentiellement tous différents.

## Le pack de paramètres (`typename... Args`)

```cpp
template<typename... Args>
void compterArguments(Args... args) {
    std::cout << sizeof...(Args) << " arguments\n";
}

compterArguments(1, 2.5, "texte");   // 3 arguments
compterArguments();                    // 0 arguments
```

`Args` est un **pack de paramètres de type** : il représente zéro, un ou plusieurs types à la fois. `args` (sans majuscule) est le pack de paramètres de fonction correspondant. `sizeof...(Args)` — avec les points de suspension — donne le nombre d'éléments du pack, à la compilation.

## Déballer le pack par récursion (technique classique)

```cpp
void afficher() {}   // cas de base — pack vide, ne fait rien

template<typename T, typename... Reste>
void afficher(T premier, Reste... reste) {
    std::cout << premier << " ";
    afficher(reste...);            // ré-appelle avec un élément de moins dans le pack
}

afficher(1, "deux", 3.0, 'q');   // 1 deux 3 q
```

```
afficher(1, "deux", 3.0, 'q')
  → affiche 1        , appelle afficher("deux", 3.0, 'q')
      → affiche "deux", appelle afficher(3.0, 'q')
          → affiche 3.0, appelle afficher('q')
              → affiche 'q', appelle afficher()   ← cas de base, pack vide, s'arrête
```

> [!info] Chaque appel instancie une nouvelle fonction
> Comme pour tout template ([[Templates C++ 01 — Function templates]]), chaque taille de pack rencontrée génère une instanciation distincte de `afficher` à la compilation — la "récursion" se déroule entièrement à la compilation, il n'y a aucun appel récursif réel à l'exécution une fois le code généré.

## Expression de repli (*fold expression*, C++17) — la forme moderne

```cpp
template<typename... Args>
void afficher(Args... args) {
    ((std::cout << args << " "), ...);   // fold expression — remplace la récursion ci-dessus
}

afficher(1, "deux", 3.0, 'q');   // 1 deux 3 q
```

```cpp
template<typename... Args>
auto somme(Args... args) {
    return (args + ...);   // équivaut à args1 + (args2 + (args3 + ...))
}

somme(1, 2, 3, 4);   // 10
```

> [!tip] Préférer les fold expressions à la récursion manuelle
> Depuis C++17, une fold expression remplace la plupart des cas où l'ancienne technique exigeait deux fonctions (cas de base + cas récursif) — plus court, sans risque d'oublier le cas de base, et sans instanciations intermédiaires inutiles.

## Classe template variadique

```cpp
template<typename... Types>
class Tuple;   // déclaration seulement — implémentation complète hors du périmètre ici

Tuple<int, std::string, double> t;   // équivalent au principe de std::tuple
```

`std::tuple<Types...>` de la bibliothèque standard applique exactement ce principe pour stocker un nombre arbitraire de valeurs de types différents.

## Cas d'usage réel : `std::make_unique`

```cpp
template<typename T, typename... Args>
std::unique_ptr<T> monMakeUnique(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}

monMakeUnique<Personne>("Alice", 30);   // transmet ("Alice", 30) au constructeur de Personne
```

`Args&&...` (pack de références rvalue) combiné à `std::forward` est la technique exacte derrière `std::make_unique`/`std::make_shared` (voir [[Mémoire moderne C++ 03 — std::unique_ptr]]) pour transmettre un nombre arbitraire d'arguments au constructeur du type cible — détaillé dans [[Templates C++ 06 — Perfect forwarding]].

## Prérequis & suite

- [[Templates C++ — Index des fiches]] ← retour à l'index du module
- [[Templates C++ 04 — Paramètres non-type & templates à plusieurs paramètres]] ← précédent
- [[Templates C++ 06 — Perfect forwarding]] ← suite logique, explique `Args&&...` et `std::forward`
