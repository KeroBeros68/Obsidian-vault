#cpp #mémoire #new #delete

## Syntaxe de base

```cpp
int* p = new int;        // alloue un int sur le tas, non initialisé
int* q = new int(42);     // alloue et initialise à 42
int* tab = new int[10];    // alloue un tableau de 10 int

delete p;        // libère un objet unique
delete q;
delete[] tab;      // libère un tableau — [] obligatoire, symétrique du new[]
```

`new`/`delete` remplacent `malloc`/`free` du C (voir [[Mémoire — Index des fiches]]) comme mécanisme d'allocation dynamique.

## Différence fondamentale avec `malloc`/`free`

```cpp
class Point {
public:
    Point() { std::cout << "construit\n"; }
    ~Point() { std::cout << "détruit\n"; }
    int x, y;
};

Point* p = new Point();   // alloue ET construit — affiche "construit"
delete p;                  // détruit ET libère — affiche "détruit"
```

> [!info] `new`/`delete` appellent constructeur et destructeur
> `malloc`/`free` ne font que réserver et libérer un bloc de mémoire brute — ils ne connaissent rien du type C++ (pas d'appel de constructeur ni de destructeur). `new Point()` alloue la mémoire *et* appelle `Point()` ; `delete p` appelle `~Point()` *puis* libère la mémoire. Mélanger les deux mondes (`malloc` un objet C++, ou `free` un pointeur obtenu par `new`) ne provoque jamais l'exécution du constructeur/destructeur — à éviter systématiquement.

## `new` lève une exception en cas d'échec

```cpp
int* p = malloc(sizeof(int));   // C : renvoie NULL en cas d'échec — à vérifier explicitement
if (p == NULL) { /* gérer l'erreur */ }

int* q = new int;   // C++ : lève std::bad_alloc en cas d'échec — jamais nullptr silencieusement
```

```cpp
try {
    int* q = new int[1000000000000];   // taille irréaliste
} catch (const std::bad_alloc& e) {
    std::cerr << "allocation échouée : " << e.what() << "\n";
}

int* q = new(std::nothrow) int;   // variante qui renvoie nullptr au lieu de lever — rarement utilisée
if (q == nullptr) { /* ... */ }
```

## Les pièges classiques

```cpp
int* p = new int(5);
// ... utilisation de p ...
// ❌ oubli du delete — fuite mémoire, jamais récupérée avant la fin du programme
```

```cpp
int* p = new int(5);
delete p;
delete p;   // ❌ double delete — comportement indéterminé, souvent un crash
```

```cpp
int* p = new int(5);
delete p;
std::cout << *p;   // ❌ p est un pointeur pendouillant (dangling) — la mémoire n'est plus valide
```

> [!tip] Mettre à `nullptr` après un `delete`
> ```cpp
> delete p;
> p = nullptr;   // ré-déréférencer p provoque désormais un crash net, pas une corruption silencieuse
> ```
> Ne protège pas contre un double `delete` sur deux pointeurs distincts vers la même adresse, mais élimine le cas le plus fréquent (relire ou re-libérer `p` par erreur juste après).

## `new`/`delete[]` doivent être appariés correctement

```cpp
int* tab = new int[10];
delete tab;     // ❌ comportement indéterminé — delete simple sur un tableau
delete[] tab;    // ✅
```

> [!warning] Aucune vérification par le compilateur
> Rien n'empêche syntaxiquement d'écrire `delete` au lieu de `delete[]` sur un tableau — c'est au programmeur de faire correspondre exactement la forme d'allocation et de libération. C'est précisément ce genre d'appariement manuel fragile que les conteneurs standards et les smart pointers suppriment.

## Pourquoi le C++ moderne évite `new`/`delete` explicites

> [!info] Vers RAII plutôt que la gestion manuelle
> Chaque risque ci-dessus (fuite, double delete, dangling pointer, `new[]`/`delete` mal apparié) disparaît si l'allocation est enveloppée dans un objet RAII (voir [[Mémoire moderne C++ 01 — RAII]]) qui appelle `delete` automatiquement dans son destructeur. C'est exactement le rôle de `std::unique_ptr` et `std::shared_ptr`, qui rendent l'appel explicite à `new`/`delete` rare en C++ moderne — voir [[Mémoire moderne C++ 03 — std::unique_ptr]].

## Prérequis & suite

- [[Mémoire moderne C++ — Index des fiches]] ← retour à l'index du module
- [[Mémoire moderne C++ 01 — RAII]] ← précédent
- [[Mémoire — Index des fiches]] ← domaine C, référence pour `malloc`/`free`
- [[Mémoire moderne C++ 03 — std::unique_ptr]] ← suite logique
