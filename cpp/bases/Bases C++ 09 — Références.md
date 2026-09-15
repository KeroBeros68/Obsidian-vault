#cpp #bases #références

## Qu'est-ce qu'une référence

Une référence est un **alias** : un autre nom pour une variable existante, pas une variable séparée qui stockerait une adresse.

```cpp
int x = 42;
int& ref = x;    // ref est un autre nom pour x — pas une copie, pas un pointeur

ref = 10;
std::cout << x;   // 10 — modifier ref modifie x directement, car c'est le même objet
```

```
Mémoire
┌──────────┬──────────┐
│  adresse │  valeur  │
├──────────┼──────────┤
│ 0x...b4c │    10    │  ← x ET ref désignent le même emplacement
└──────────┴──────────┘
```

Contrairement à un [[Pointeurs 01 — Adresses & déclaration|pointeur]] en C, il n'y a pas de syntaxe `&ref`/`*ref` à manipuler pour accéder à la valeur : `ref` s'utilise exactement comme `x`.

## Références vs pointeurs

| | Référence (`int&`) | Pointeur (`int*`) |
|---|---|---|
| Doit être initialisée à la déclaration | ✅ obligatoire | ❌ optionnel (mais risqué, voir [[Pointeurs 01 — Adresses & déclaration]]) |
| Peut être nulle | ❌ jamais | ✅ `nullptr` possible |
| Peut être réassignée à un autre objet | ❌ jamais (alias fixe à vie) | ✅ `p = &autre;` |
| Syntaxe d'accès | Directe (`ref`) | Déréférencement (`*ptr`) |
| Arithmétique possible | ❌ | ✅ `ptr + 1` (voir [[Pointeurs 03 — Arithmétique & tableaux]]) |
| Tableau de... possible | ❌ interdit en C++ | ✅ `int* tab[10];` |

> [!warning] Une référence doit être initialisée immédiatement
> ```cpp
> int& ref;         // ❌ erreur de compilation — impossible de "référencer rien"
> int& ref = x;      // ✅
> ```
> C'est la garantie centrale des références : contrairement à un pointeur, une référence valide ne peut, par construction, jamais être nulle ni non initialisée.

## Référence constante — `const T&`

```cpp
int x = 42;
const int& ref = x;   // alias en lecture seule
ref = 10;               // ❌ erreur de compilation — ref est const

const int& temp = 5 + 3;   // ✅ une référence const peut se lier à une valeur temporaire
```

> [!info] Prolongation de durée de vie
> Normalement, une valeur temporaire (comme `5 + 3`) est détruite à la fin de l'expression. Une référence constante qui s'y lie **prolonge sa durée de vie** jusqu'à la fin de la portée de la référence — c'est ce qui rend `const T&` sûr comme paramètre de fonction même avec un argument temporaire (`afficher(calculer())`).

## Références en paramètre de fonction — récapitulatif du module

```cpp
void f1(int x);         // copie — aucune modification de l'appelant possible
void f2(int& x);         // référence — modifie l'appelant, pas de valeur "vide" possible
void f3(const int& x);   // référence constante — pas de copie, pas de modification, accepte un temporaire
void f4(int* x);          // pointeur — modifie l'appelant, mais x peut être nullptr (à vérifier)
```

Ce choix a déjà été utilisé dans ce module : [[Bases C++ 05 — Fonctions]] (passage par référence), [[Bases C++ 06 — Tableaux & std::string]] (`const std::string&`), [[Bases C++ 07 — Structures (struct)]] (`const Point&`), [[Bases C++ 04 — Conditions & boucles]] (`const auto&` dans un range-based `for`).

> [!tip] Règle de choix par défaut
> `const T&` pour lire sans copier, `T&` uniquement quand une modification de l'appelant est réellement voulue, `T*` seulement quand "pas d'objet" (nullptr) est un cas valide à gérer. La copie simple (`T`) reste correcte pour un type petit et bon marché à copier (`int`, `double`, `bool`).

## Retourner une référence — attention au dangling

```cpp
int& creerDangereux() {
    int local = 42;
    return local;        // ❌ UB — local est détruite à la sortie de la fonction
}

int& acceder(std::vector<int>& v, int i) {
    return v[i];          // ✅ v existe encore après l'appel — référence valide
}
```

> [!warning] Ne jamais référencer une variable locale
> Retourner une référence vers une variable locale (pile) produit exactement le même bug qu'en C avec un pointeur vers une variable locale : l'objet référencé n'existe plus dès le retour de la fonction, toute utilisation ultérieure est un comportement indéterminé (dangling reference). Le compilateur émet généralement un avertissement (`-Wreturn-local-addr` ou équivalent) — ne jamais l'ignorer.

## Cas particuliers

> [!info] Références rvalue — aperçu
> C++11 introduit un second type de référence, `T&&` (référence rvalue), au cœur du **move semantics** et des smart pointers. Hors du périmètre des bases — détaillé dans [[Mémoire moderne C++ — Index des fiches]].

## Prérequis & suite

- [[Bases C++ — Index des fiches]] ← retour à l'index du module
- [[Bases C++ 08 — Entrées & sorties (iostream)]] ← précédent
- [[Pointeurs — Index des fiches]] ← domaine C, pour approfondir le contraste référence/pointeur
- [[POO C++ — Index des fiches]] ← suite du domaine C++ : classes & objets
