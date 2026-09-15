#cpp #templates #spécialisation

## Pourquoi spécialiser

La version générique d'un template convient à la plupart des types, mais certains types méritent un traitement différent — plus efficace, ou simplement correct là où la version générique ne le serait pas.

## Spécialisation totale d'une classe

```cpp
template<typename T>
class Boite {
public:
    Boite(T v) : valeur(v) {}
    void afficher() const { std::cout << valeur << "\n"; }
private:
    T valeur;
};

template<>                          // ✅ template<> — liste de paramètres vide : spécialisation totale
class Boite<bool> {
public:
    Boite(bool v) : valeur(v) {}
    void afficher() const { std::cout << (valeur ? "vrai" : "faux") << "\n"; }   // comportement dédié
private:
    bool valeur;
};

Boite<int> a(42);
a.afficher();     // 42 — version générique

Boite<bool> b(true);
b.afficher();      // vrai — version spécialisée pour bool, pas "1"
```

`template<>` déclare une implémentation entièrement réécrite de `Boite`, valable **uniquement** pour `T = bool` — le compilateur choisit automatiquement cette version dès que `Boite<bool>` est instanciée, sans rien changer au code appelant.

## Spécialisation partielle — réservée aux class templates

```cpp
template<typename T>
class Boite<T*> {   // spécialisation partielle — s'applique à TOUT type pointeur
public:
    Boite(T* v) : valeur(v) {}
    void afficher() const {
        if (valeur) std::cout << *valeur << "\n";   // déréférence — comportement adapté aux pointeurs
        else std::cout << "(nul)\n";
    }
private:
    T* valeur;
};

int x = 10;
Boite<int*> c(&x);
c.afficher();        // 10

Boite<int*> d(nullptr);
d.afficher();         // (nul) — gestion dédiée absente de la version générique
```

> [!info] Totale vs partielle
> Une spécialisation **totale** (`template<>`, `Boite<bool>`) cible un seul type précis. Une spécialisation **partielle** (`template<typename T> class Boite<T*>`) cible une **famille** de types (ici, tous les pointeurs) tout en gardant un paramètre encore générique (`T`, le type pointé).

## Autre cas de spécialisation partielle : sur un paramètre non-type

```cpp
template<typename T, int N>
class Tableau {
public:
    void afficher() const { std::cout << N << " éléments\n"; }
};

template<typename T>
class Tableau<T, 0> {   // spécialisation partielle pour N = 0 précisément
public:
    void afficher() const { std::cout << "tableau vide\n"; }
};

Tableau<int, 5> t1; t1.afficher();   // "5 éléments"
Tableau<int, 0> t2; t2.afficher();   // "tableau vide" — cas particulier traité différemment
```

Les paramètres non-type (`int N` ici) sont détaillés dans [[Templates C++ 04 — Paramètres non-type & templates à plusieurs paramètres]].

## Les function templates ne supportent QUE la spécialisation totale

```cpp
template<typename T>
T maxi(T a, T b) { return a > b ? a : b; }

template<>
const char* maxi<const char*>(const char* a, const char* b) {   // ✅ spécialisation totale, valide
    return std::strcmp(a, b) > 0 ? a : b;   // compare le contenu, pas les adresses
}
```

```cpp
template<typename T>
T maxi(T* a, T* b) { /* ... */ }   // ❌ ceci n'est PAS une spécialisation partielle de maxi —
                                     // c'est une fonction (surchargée) totalement distincte
```

> [!warning] Pas de spécialisation partielle pour les fonctions
> Le C++ interdit la spécialisation partielle des function templates — seule la spécialisation totale est permise. Pour un comportement différent sur une famille de types (comme les pointeurs), la solution habituelle est la **surcharge** (voir [[Bases C++ 05 — Fonctions]]) : écrire une fonction template séparée dont la signature capture le cas voulu, plutôt qu'une "spécialisation partielle" qui n'existe pas syntaxiquement pour les fonctions.

> [!tip] En pratique, préférer la surcharge à la spécialisation totale pour les fonctions
> Une spécialisation totale de function template participe moins prévisiblement à la résolution de surcharge qu'une fonction surchargée normale, dans certains cas limites (plusieurs surcharges disponibles). La pratique courante en C++ moderne est de préférer une surcharge ordinaire chaque fois que c'est possible, et de réserver la spécialisation totale de fonctions aux cas où seule cette syntaxe convient (rare).

## Prérequis & suite

- [[Templates C++ — Index des fiches]] ← retour à l'index du module
- [[Templates C++ 02 — Class templates]] ← précédent
- [[Templates C++ 04 — Paramètres non-type & templates à plusieurs paramètres]] ← suite logique
