#cpp #bases #io #iostream

## `std::cout` — afficher

```cpp
#include <iostream>

std::cout << "Bonjour\n";
std::cout << "x = " << x << "\n";              // pas de spécificateur de format
std::cout << "x = " << x << ", y = " << y << "\n";  // chaînage avec <<
```

> [!info] Différence fondamentale avec `printf`
> `<<` est un opérateur surchargé (voir [[Bases C++ 03 — Opérateurs & expressions]]) : chaque type sait comment s'afficher lui-même, il n'y a pas de spécificateur `%d`/`%s`/`%f` à faire correspondre manuellement au type de la variable — source classique d'erreurs en C (`%d` sur un `long`, par exemple) qui disparaît en C++.

```cpp
std::cout << "Fin de ligne\n";        // ✅ recommandé — simple caractère
std::cout << "Fin de ligne" << std::endl;  // fonctionne aussi, mais vide le buffer (flush)
```

> [!tip] `"\n"` plutôt que `std::endl`
> `std::endl` force un flush du buffer de sortie à chaque appel, ce qui a un coût en performance si répété dans une boucle. `"\n"` se contente d'insérer le caractère — le flush a de toute façon lieu à la fin du programme ou quand le buffer est plein.

## Manipulateurs de formatage (`<iomanip>`)

```cpp
#include <iomanip>

std::cout << std::fixed << std::setprecision(2) << 3.14159 << "\n";  // 3.14
std::cout << std::setw(10) << 42 << "\n";           // "        42" — aligné à droite sur 10
std::cout << std::left << std::setw(10) << 42 << "|\n";  // "42        |" — aligné à gauche
std::cout << std::setfill('0') << std::setw(5) << 42 << "\n";  // "00042"
std::cout << std::hex << 255 << "\n";                // ff
std::cout << std::dec << 255 << "\n";                // 255 — revenir à la base décimale
```

| Équivalent `printf` | Manipulateur `iostream` |
|---|---|
| `%.2f` | `std::fixed << std::setprecision(2)` |
| `%10d` | `std::setw(10)` |
| `%-10d` | `std::left << std::setw(10)` |
| `%05d` | `std::setfill('0') << std::setw(5)` |
| `%x` | `std::hex` |
| `%o` | `std::oct` |

> [!warning] Les manipulateurs persistent
> Contrairement à un format `printf` qui ne s'applique qu'à un seul appel, `std::hex` ou `std::setprecision` restent actifs pour tous les affichages suivants sur ce flux, jusqu'à être explicitement changés (`std::dec` pour revenir à la base décimale, par exemple).

## `std::cin` — lire depuis l'entrée standard

```cpp
int n;
std::cin >> n;              // lit un entier — pas d'adresse à passer, contrairement à scanf(&n)

double d;
std::cin >> d;               // lit un double — pas de distinction %f/%lf à retenir

std::string mot;
std::cin >> mot;             // lit un mot (s'arrête au premier espace/saut de ligne)
```

> [!info] Pas de risque de dépassement de tampon
> `std::cin >> mot` sur une `std::string` redimensionne automatiquement la chaîne selon la longueur lue — contrairement à `scanf("%s", buf)` en C, il n'y a pas de taille de tampon à borner manuellement (voir [[Bases 08 — Entrées & sorties standard]] pour le piège correspondant en C).

```cpp
int a, b;
std::cin >> a >> b;    // lit deux valeurs séparées par un espace ou un saut de ligne
```

## `std::getline` — lire une ligne entière

```cpp
#include <string>

std::string ligne;
std::getline(std::cin, ligne);   // lit jusqu'au '\n', qui n'est pas inclus dans ligne
```

> [!warning] Mélanger `>>` et `getline`
> ```cpp
> int n;
> std::cin >> n;              // laisse le '\n' final dans le flux
> std::string ligne;
> std::getline(std::cin, ligne);  // ⚠️ lit une ligne vide — récupère juste le '\n' restant
>
> std::cin.ignore();           // ✅ consomme le '\n' restant avant le getline
> std::getline(std::cin, ligne);
> ```
> Même piège de fond qu'en C avec `scanf` suivi de `fgets` (voir [[Bases 08 — Entrées & sorties standard]]) — `>>` laisse le séparateur dans le flux, `getline` le prend tel quel.

## `std::cerr` — messages d'erreur

```cpp
std::cerr << "Erreur : fichier introuvable\n";   // flux d'erreur, non bufferisé par défaut
```

Équivalent de `fprintf(stderr, ...)` en C — voir [[Bases 08 — Entrées & sorties standard]].

## Vérifier le succès d'une lecture

```cpp
int n;
if (std::cin >> n) {
    std::cout << "lu : " << n << "\n";
} else {
    std::cerr << "entrée invalide\n";
}
```

`std::cin >> n` retourne le flux lui-même, convertible en booléen : `false` si la lecture a échoué (format invalide, fin de fichier) — pas besoin de comparer une valeur de retour à un code d'erreur comme avec `scanf`.

## Prérequis & suite

- [[Bases C++ — Index des fiches]] ← retour à l'index du module
- [[Bases 08 — Entrées & sorties standard]] ← version C (`printf`/`scanf`), référence pour le contraste
- [[Bases C++ 07 — Structures (struct)]] ← précédent
- [[Bases C++ 09 — Références]] ← dernière fiche du module
