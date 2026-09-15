#cpp #poo #copie #rule-of-three

## Copie implicite — comportement par défaut

```cpp
class Point {
public:
    int x, y;
};

Point p1{1, 2};
Point p2 = p1;      // copie — le compilateur génère un constructeur de copie implicite
p2.x = 99;
std::cout << p1.x;   // 1 — p1 inchangé, p2 est une copie indépendante
```

Sans rien écrire, le compilateur génère un **constructeur de copie** qui copie chaque membre un par un (copie superficielle / *shallow copy*). Suffisant tant que la classe ne gère pas elle-même une ressource externe.

## Le problème : copie superficielle d'un pointeur

```cpp
class Buffer {
public:
    int* data;

    Buffer(int taille) { data = new int[taille]; }
    ~Buffer() { delete[] data; }
};

Buffer b1(10);
Buffer b2 = b1;   // ⚠️ copie superficielle : b2.data pointe vers LE MÊME tableau que b1.data

// À la fin du programme :
// ~Buffer() de b2 appelle delete[] sur data
// ~Buffer() de b1 appelle delete[] sur le MÊME pointeur → double free ❌ (UB)
```

> [!warning] Double libération (double free)
> Copier un pointeur ne copie pas ce qu'il pointe : les deux objets finissent par pointer vers la même mémoire, et chacun tente de la libérer à sa destruction. C'est le piège central que les constructeurs de copie personnalisés existent pour résoudre — comparer avec le C, où le même bug apparaît en copiant une struct contenant un pointeur `malloc`é.

## Écrire son propre constructeur de copie

```cpp
class Buffer {
public:
    int* data;
    int taille;

    Buffer(int t) : taille(t) { data = new int[taille]; }

    Buffer(const Buffer& autre) : taille(autre.taille) {   // ✅ constructeur de copie
        data = new int[taille];                              // nouvelle allocation, indépendante
        for (int i = 0; i < taille; i++) data[i] = autre.data[i];
    }

    ~Buffer() { delete[] data; }
};

Buffer b1(10);
Buffer b2 = b1;   // ✅ b2.data pointe vers un tableau distinct — copie profonde (deep copy)
```

## L'opérateur d'affectation par copie

Le constructeur de copie s'applique à la **création** d'un nouvel objet (`Buffer b2 = b1;`). Affecter un objet déjà existant appelle un mécanisme distinct :

```cpp
Buffer b1(10);
Buffer b2(5);
b2 = b1;   // affectation — pas une construction, b2 existe déjà
```

```cpp
class Buffer {
public:
    int* data;
    int taille;

    Buffer& operator=(const Buffer& autre) {   // ✅ opérateur d'affectation par copie
        if (this == &autre) return *this;        // protection contre l'auto-affectation

        delete[] data;                             // libérer l'ancienne ressource
        taille = autre.taille;
        data = new int[taille];                     // allouer la nouvelle
        for (int i = 0; i < taille; i++) data[i] = autre.data[i];

        return *this;                                // permet le chaînage : a = b = c;
    }
};
```

> [!warning] Toujours vérifier l'auto-affectation
> ```cpp
> Buffer b(10);
> b = b;   // sans la vérification this == &autre : delete[] data détruit les données
>          // AVANT de les recopier depuis... elles-mêmes → corruption
> ```

## La règle des trois (Rule of Three)

> [!info] Règle des trois
> Si une classe définit explicitement l'une de ces trois méthodes, elle a presque toujours besoin des deux autres :
> - le destructeur (`~Buffer()`)
> - le constructeur de copie (`Buffer(const Buffer&)`)
> - l'opérateur d'affectation par copie (`operator=(const Buffer&)`)
>
> Raison : les trois existent ensemble typiquement parce que la classe gère une ressource (mémoire, fichier, verrou) qui a besoin d'une logique de copie explicite — en définir une seule sans les autres laisse presque toujours un bug de copie superficielle ou de double libération.

## Interdire la copie

```cpp
class Connexion {
public:
    Connexion(const Connexion&) = delete;             // ❌ copie interdite à la compilation
    Connexion& operator=(const Connexion&) = delete;   // ❌ affectation interdite
};

Connexion c1;
Connexion c2 = c1;   // ❌ erreur de compilation — explicite et voulue
```

Utile pour une ressource qui ne devrait jamais avoir deux propriétaires (une connexion réseau, un verrou) — préférable à laisser une copie superficielle silencieuse se produire.

## Cas particuliers

> [!tip] Règle des cinq — aperçu
> C++11 ajoute deux membres supplémentaires à cette liste : le constructeur de déplacement et l'opérateur d'affectation par déplacement (*move*), pour transférer une ressource sans la copier. Détaillé dans [[Mémoire moderne C++ — Index des fiches]] — la Rule of Three devient alors la Rule of Five.

## Prérequis & suite

- [[POO C++ — Index des fiches]] ← retour à l'index du module
- [[POO C++ 02 — Constructeurs & Destructeurs]] ← précédent
- [[Bases C++ 09 — Références]] ← prérequis (`const Buffer&` en paramètre)
- [[POO C++ 04 — Encapsulation]] ← suite logique
