#cpp #mémoire #rvalue #move-semantics

## lvalue et rvalue

- **lvalue** : une expression qui désigne un emplacement mémoire persistant, avec un nom — une variable.
- **rvalue** : une expression temporaire, sans nom, qui disparaît à la fin de l'instruction — un littéral, un résultat de calcul, un objet retourné par valeur.

```cpp
int x = 5;        // x est une lvalue
int y = x + 1;     // x + 1 est une rvalue — résultat temporaire, x seul reste une lvalue
std::string s = "bonjour" + std::string(" monde");   // le résultat de + est une rvalue temporaire
```

## Référence rvalue — `T&&`

Une référence lvalue classique (`T&`, voir [[Bases C++ 09 — Références]]) ne peut pas se lier à une rvalue directement (sauf `const T&`, qui prolonge sa durée de vie). C++11 introduit un second type de référence, qui se lie spécifiquement aux rvalues :

```cpp
void f(int& x)   { std::cout << "lvalue\n"; }
void f(int&& x)   { std::cout << "rvalue\n"; }

int a = 5;
f(a);         // "lvalue" — a est une variable nommée
f(10);         // "rvalue" — 10 est un littéral temporaire
f(a + 1);      // "rvalue" — résultat temporaire
```

> [!info] À quoi ça sert
> Distinguer lvalue et rvalue à la compilation permet d'écrire un code différent selon que la source est une variable qu'il faut préserver, ou une valeur temporaire de toute façon vouée à disparaître — et donc dont on peut « voler » les ressources internes sans conséquence. C'est le fondement du **move semantics**, détaillé pour les classes utilisateur dans [[Mémoire moderne C++ 07 — Constructeur & affectation par déplacement]].

## Le problème que le déplacement résout

```cpp
std::vector<int> gros(1'000'000, 0);
std::vector<int> copie = gros;                  // copie profonde — O(n), duplique tout le buffer
std::vector<int> deplace = std::move(gros);      // ✅ O(1) — vole juste le pointeur interne de gros
```

```
Copie   : [gros: buffer A] ──copie 1M éléments──> [copie: buffer B]   (O(n))
Move    : [gros: buffer A] ──vole le pointeur───> [deplace: buffer A]  (O(1))
          [gros: devient vide]
```

> [!info] Ce qu'un déplacement fait réellement
> Déplacer un `std::vector` (ou `std::string`, `std::unique_ptr`...) consiste à copier son pointeur interne vers le buffer, puis à vider l'original — au lieu de dupliquer tout le contenu pointé. Sans coût de copie, uniquement pour les types qui gèrent une ressource externe (buffer alloué, descripteur...) ; un `int` ou un `double` n'a rien à « déplacer », leur copie est déjà aussi rapide qu'un déplacement.

## `std::move` ne déplace rien lui-même

```cpp
std::string s1 = "bonjour";
std::string s2 = std::move(s1);   // appelle le constructeur de déplacement de std::string

std::cout << s2;   // "bonjour"
std::cout << s1;   // ⚠️ chaîne vide (ou état non spécifié) — s1 a été "vidée" par le déplacement
```

> [!warning] `std::move` est juste un cast, pas une action
> `std::move(s1)` ne fait rien d'autre que convertir `s1` (une lvalue) en référence rvalue, ce qui rend éligible la surcharge « déplacement » plutôt que « copie » au moment de l'appel suivant. C'est le constructeur/opérateur de déplacement de `std::string` (voir [[Mémoire moderne C++ 07 — Constructeur & affectation par déplacement]]) qui effectue réellement le vol de ressource — `std::move` se contente de l'autoriser.

## État « moved-from »

> [!warning] Ne pas utiliser un objet après `std::move`, sauf pour le réassigner ou le détruire
> Après `std::move(s1)`, `s1` est dans un état valide mais non spécifié (généralement vide pour `std::string`/`std::vector`, mais ce n'est pas garanti pour tout type). Le seul usage sûr d'un objet "moved-from" est de lui réassigner une nouvelle valeur ou de le laisser être détruit normalement — lire sa valeur ou compter dessus pour une logique est un bug potentiel, même si ça ne provoque pas de plantage immédiat.

## Une référence rvalue nommée est elle-même une lvalue

```cpp
void traiter(std::string&& s) {   // s est une référence rvalue...
    std::string copie = s;          // ⚠️ copie, PAS déplacement — s a un nom, donc c'est une lvalue ici !
    std::string deplace = std::move(s);   // ✅ déplacement — il faut re-caster explicitement
}
```

> [!info] Subtilité fréquente
> Une fois qu'une référence rvalue a un nom (le paramètre `s`), elle se comporte comme une lvalue ordinaire dans le reste du corps de la fonction — il faut de nouveau `std::move(s)` pour la traiter comme une rvalue. Ce mécanisme est à la base du *perfect forwarding*, hors du périmètre de ce module — voir [[Templates C++ — Index des fiches]].

## Prérequis & suite

- [[Mémoire moderne C++ — Index des fiches]] ← retour à l'index du module
- [[Mémoire moderne C++ 05 — std::weak_ptr]] ← précédent
- [[Bases C++ 09 — Références]] ← prérequis (référence lvalue, `const&`)
- [[Mémoire moderne C++ 07 — Constructeur & affectation par déplacement]] ← suite logique
