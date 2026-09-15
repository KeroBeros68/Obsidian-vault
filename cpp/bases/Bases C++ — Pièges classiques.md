#cpp #bases #pièges #erreurs #debugging

## 🪤 Piège 1 — `using namespace std;` dans un en-tête

```cpp
// mon_en_tete.hpp
using namespace std;   // ❌ se propage à tout fichier qui inclut cet en-tête

// mon_en_tete.hpp
std::cout;              // ✅ ou using std::cout; ciblé, dans un .cpp seulement
```

> [!warning] Collisions de noms silencieuses
> Un `using namespace std;` dans un en-tête largement inclus peut faire entrer en collision un identifiant du projet avec un nom de `std` (ex. une fonction `count`), avec des erreurs de compilation difficiles à localiser. Voir [[Bases C++ 01 — Compilation & structure d'un programme]].

---

## 🪤 Piège 2 — Narrowing silencieux avec `=`

```cpp
int a{3.14};    // ❌ erreur de compilation — narrowing refusé
int b = 3.14;   // ⚠️ compile, b vaut 3 — perte silencieuse de précision
```

Préférer systématiquement l'initialisation uniforme `{}` — voir [[Bases C++ 02 — Variables, types & auto]].

---

## 🪤 Piège 3 — `NULL`/`0` ambigu avec une fonction surchargée

```cpp
void f(int x)  { std::cout << "int\n"; }
void f(char* p) { std::cout << "char*\n"; }

f(NULL);   // ⚠️ selon l'implémentation, peut être ambigu ou appeler f(int)
f(nullptr); // ✅ appelle sans ambiguïté f(char*)
```

`NULL` est souvent juste `0`, un entier — voir [[Bases C++ 02 — Variables, types & auto]] et [[Bases C++ 05 — Fonctions]].

---

## 🪤 Piège 4 — Surcharger uniquement sur le type de retour

```cpp
int f();
double f();   // ❌ erreur de compilation — ne compile pas
```

La surcharge exige une différence dans la liste de paramètres, jamais seulement dans le retour — voir [[Bases C++ 05 — Fonctions]].

---

## 🪤 Piège 5 — Comparer une `std::string` en pensant comparer des adresses

```cpp
std::string a = "hello";
std::string b = "hello";

if (a == b) { ... }   // ✅ compare le contenu — contrairement au C avec char*
```

Ici ce n'est pas un piège en soi (`==` fait ce qu'on attend), mais le piège inverse existe lors d'un portage C → C++ : croire que `==` sur des `std::string` compare des adresses comme en C, et ajouter un `strcmp`-like inutile. Voir [[Bases C++ 06 — Tableaux & std::string]].

---

## 🪤 Piège 6 — `c_str()` conservé après modification de la chaîne

```cpp
std::string s = "bonjour";
const char* c = s.c_str();
s += " monde";           // s peut être réallouée en mémoire
std::cout << c;           // ❌ comportement indéterminé — c peut être invalide
```

Ne jamais conserver le pointeur de `c_str()` au-delà d'une modification ou de la destruction de la `std::string`. Voir [[Bases C++ 06 — Tableaux & std::string]].

---

## 🪤 Piège 7 — Retourner une référence vers une variable locale

```cpp
int& creer() {
    int local = 42;
    return local;   // ❌ UB — local n'existe plus au retour de la fonction
}
```

Même bug que retourner un pointeur vers une variable locale en C — voir [[Bases C++ 09 — Références]].

---

## 🪤 Piège 8 — `std::cin >>` suivi de `std::getline`

```cpp
int n;
std::cin >> n;
std::string ligne;
std::getline(std::cin, ligne);   // ❌ récupère juste le '\n' laissé par >>, ligne est vide

std::cin.ignore();                 // ✅ consomme le '\n' restant avant le getline
```

Voir [[Bases C++ 08 — Entrées & sorties (iostream)]].

---

## 🪤 Piège 9 — Copier par accident dans un range-based `for`

```cpp
std::vector<std::string> noms = {"Alice", "Bob"};

for (auto n : noms) {        // ⚠️ copie chaque std::string à chaque itération
    n += "!";                 // modifie la copie locale, pas l'élément du vecteur
}

for (auto& n : noms) {        // ✅ référence — modifie réellement l'élément
    n += "!";
}
```

Voir [[Bases C++ 04 — Conditions & boucles]] — préférer `const auto&` (lecture) ou `auto&` (modification) à `auto` seul dès que le type copié n'est pas trivial (`int`, `bool`...).

---

## 🪤 Piège 10 — Paramètres par défaut mal ordonnés

```cpp
void f(int a = 1, int b);        // ❌ erreur de compilation
void f(int a, int b = 1);        // ✅
```

Voir [[Bases C++ 05 — Fonctions]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `using namespace std;` dans un `.hpp` | Le confiner à un `.cpp`, ou `using std::x;` ciblé |
| Narrowing avec `=` | Initialisation uniforme `{}` |
| `NULL` ambigu avec une surcharge | `nullptr` |
| Surcharge sur le type de retour seul | Différencier par les paramètres |
| `c_str()` conservé après modification | Ne jamais le garder au-delà d'une modif/destruction de la chaîne |
| Référence vers variable locale retournée | Ne jamais référencer une variable de pile locale |
| `cin >>` puis `getline` sur une ligne vide | `std::cin.ignore()` entre les deux |
| Copie implicite dans un range-based `for` | `const auto&` ou `auto&` selon le besoin |
| Paramètres par défaut avant un paramètre obligatoire | Toujours en fin de liste |
