#cpp #templates #non-type #paramètres

## Paramètre non-type — une valeur, pas un type

Un template peut prendre en paramètre non seulement des types (`typename T`), mais aussi des **valeurs** connues à la compilation.

```cpp
template<typename T, int N>
class Tableau {
public:
    T& operator[](int i) { return donnees[i]; }
    int taille() const { return N; }

private:
    T donnees[N];   // N doit être connu à la compilation — exactement comme un tableau C-style
};

Tableau<int, 5> t;        // T = int, N = 5
t[0] = 42;
std::cout << t.taille();   // 5
```

`N` se comporte comme une `constexpr` (voir [[Bases C++ 02 — Variables, types & auto]]) : sa valeur doit être connue du compilateur, pas seulement à l'exécution.

```cpp
int n = 5;
Tableau<int, n> t;   // ❌ erreur de compilation si n n'est pas elle-même constexpr
```

`std::array<T, N>` (voir [[Bases C++ 06 — Tableaux & std::string]]) est construit exactement sur ce principe.

## Quels types de valeurs sont acceptés

> [!info] Restrictions sur les paramètres non-type
> Historiquement limités aux entiers, énumérations, `bool`, pointeurs/références vers des objets à durée de vie statique. C++20 élargit aux types à virgule flottante et à certains types classe simples (« types structurels »). En pratique, l'immense majorité des usages courants se limite à des entiers (tailles, dimensions, capacités).

## `N` fait partie du type lui-même

```cpp
Tableau<int, 5> a;
Tableau<int, 10> b;

a = b;   // ❌ erreur de compilation — Tableau<int, 5> et Tableau<int, 10> sont deux types DIFFÉRENTS
```

> [!warning] Deux instanciations avec des `N` différents ne sont pas compatibles
> Exactement comme `Boite<int>` et `Boite<double>` (voir [[Templates C++ 02 — Class templates]]) sont deux classes distinctes générées par le compilateur, `Tableau<int, 5>` et `Tableau<int, 10>` le sont tout autant — la valeur du paramètre non-type participe à l'identité du type, pas seulement à son contenu. Aucune conversion implicite entre les deux, même si l'un pourrait sembler "contenir" l'autre.

## Valeur par défaut d'un paramètre de template

```cpp
template<typename T, int N = 10>
class Tableau { /* ... */ };

Tableau<int> t;         // ✅ N = 10 par défaut
Tableau<int, 20> t2;     // N précisé explicitement
```

Même logique que les paramètres par défaut d'une fonction (voir [[Bases C++ 05 — Fonctions]]) — doivent être placés en fin de liste de paramètres du template.

## Combiner plusieurs paramètres de type

```cpp
template<typename Cle, typename Valeur, int CapaciteMax = 16>
class TablePetite {
public:
    void inserer(Cle c, Valeur v) { /* ... */ }
private:
    std::pair<Cle, Valeur> donnees[CapaciteMax];
};

TablePetite<std::string, int> table;          // CapaciteMax = 16 par défaut
TablePetite<std::string, int, 32> grandeTable; // CapaciteMax = 32
```

Combine ce qui a été vu séparément : plusieurs paramètres de type (comme `Paire<T1, T2>` en [[Templates C++ 02 — Class templates]]), un paramètre non-type, et une valeur par défaut.

## Cas particuliers

> [!tip] Calculs à la compilation avec un paramètre non-type
> ```cpp
> template<int N>
> constexpr int factorielle() {
>     if constexpr (N <= 1) return 1;         // if constexpr — voir Bases C++ 04 pour l'esprit, approfondi en C++ Moderne
>     else return N * factorielle<N - 1>();
> }
>
> constexpr int f5 = factorielle<5>();   // 120 — calculé entièrement à la compilation
> ```
> Un paramètre non-type combiné à `constexpr` permet des calculs entièrement résolus avant l'exécution — base de la métaprogrammation par templates, dont [[Templates C++ 05 — Variadic templates]] pousse le principe plus loin.

## Prérequis & suite

- [[Templates C++ — Index des fiches]] ← retour à l'index du module
- [[Templates C++ 03 — Spécialisation]] ← précédent
- [[Bases C++ 02 — Variables, types & auto]] ← prérequis (`constexpr`)
- [[Templates C++ 05 — Variadic templates]] ← suite logique
