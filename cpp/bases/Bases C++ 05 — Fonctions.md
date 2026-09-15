#cpp #bases #fonctions

## Anatomie, récursivité, `main` — identique au C

Déclaration/définition/appel, absence de valeur de retour (`void`), récursivité, variantes de `main` (`int main()` / `int main(int argc, char* argv[])`) : voir [[Bases 05 — Fonctions]] pour le détail — rien ne change en C++ sur ces points.

```cpp
int addition(int a, int b) {
    return a + b;
}

int resultat = addition(3, 4);   // 7
```

## Surcharge de fonctions (overloading)

Contrairement au C, plusieurs fonctions C++ peuvent partager le **même nom** si leurs paramètres diffèrent en type ou en nombre — le compilateur choisit la bonne version selon les arguments fournis à l'appel.

```cpp
int addition(int a, int b) { return a + b; }
double addition(double a, double b) { return a + b; }
int addition(int a, int b, int c) { return a + b + c; }

addition(2, 3);        // appelle la version (int, int)
addition(2.5, 3.5);    // appelle la version (double, double)
addition(1, 2, 3);     // appelle la version à trois paramètres
```

> [!info] Comment le compilateur choisit
> La résolution de surcharge se fait à la **compilation**, en fonction du nombre et du type des arguments à l'appel — pas à l'exécution. Si aucune version ne correspond exactement, le compilateur tente des conversions implicites (`int` → `double`...) ; en cas d'ambiguïté (plusieurs conversions également valides), c'est une erreur de compilation, pas un choix arbitraire.

> [!warning] La surcharge ne se fait pas sur le type de retour
> ```cpp
> int f();
> double f();   // ❌ erreur — le type de retour seul ne suffit pas à distinguer deux fonctions
> ```
> Deux fonctions doivent différer par leur **liste de paramètres** pour coexister.

## Paramètres par défaut

```cpp
void afficher(std::string message, int repetitions = 1) {
    for (int i = 0; i < repetitions; i++) {
        std::cout << message << "\n";
    }
}

afficher("bonjour");        // repetitions = 1 (valeur par défaut)
afficher("bonjour", 3);     // repetitions = 3
```

> [!warning] Les paramètres par défaut doivent être en fin de liste
> ```cpp
> void f(int a = 1, int b);        // ❌ erreur de compilation
> void f(int a, int b = 1);        // ✅
> void f(int a = 1, int b = 2);    // ✅
> ```
> Une fois qu'un paramètre a une valeur par défaut, tous les suivants doivent en avoir une aussi — sinon un appel `f(5)` serait ambigu sur ce qu'il faut faire du paramètre manquant du milieu.

## Passage par référence — aperçu

Le C n'a que le passage par valeur (copie) ou par pointeur (adresse explicite, `&x` / `*p`). Le C++ ajoute le **passage par référence**, qui modifie l'original sans manipuler d'adresse explicitement :

```cpp
void doubler(int& n) {   // & ici = référence, pas "adresse de"
    n *= 2;
}

int x = 5;
doubler(x);              // pas de &x à l'appel — contrairement à un pointeur C
std::cout << x;           // 10 ✅
```

> [!info] Détail complet dans une fiche dédiée
> Les références (`&` en position de type) sont un pilier du C++ absent du C — syntaxe, différences avec les pointeurs, référence vs référence constante (`const T&`) : voir [[Bases C++ 09 — Références]].

## Fonctions `inline`

```cpp
inline int carre(int n) {
    return n * n;
}
```

Suggère au compilateur de remplacer l'appel par le corps de la fonction directement dans le code appelant, pour économiser le coût d'un appel de fonction sur des fonctions très courtes et très appelées. Le compilateur reste libre d'ignorer cette suggestion (et le fait souvent de lui-même sans `inline`, via ses propres optimisations).

> [!tip] Ne pas confondre avec la performance garantie
> `inline` sert surtout aujourd'hui à autoriser la définition d'une fonction dans un en-tête inclus par plusieurs fichiers `.cpp` sans provoquer d'erreur de "symbole défini plusieurs fois" à l'édition de liens — l'optimisation d'appel est une conséquence possible, pas la raison principale d'usage en C++ moderne.

## Prérequis & suite

- [[Bases C++ — Index des fiches]] ← retour à l'index du module
- [[Bases 05 — Fonctions]] ← version C, référence pour le socle commun
- [[Bases C++ 04 — Conditions & boucles]] ← précédent
- [[Bases C++ 09 — Références]] ← approfondissement du passage par référence
- [[Bases C++ 06 — Tableaux & std::string]] ← suite logique
