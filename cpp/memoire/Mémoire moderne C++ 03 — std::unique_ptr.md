#cpp #mémoire #unique_ptr #smart-pointers

## `std::unique_ptr` — RAII appliqué à `new`/`delete`

```cpp
#include <memory>

std::unique_ptr<int> p = std::make_unique<int>(42);   // ✅ forme recommandée (C++14)
std::cout << *p << "\n";                                // 42 — déréférencement comme un pointeur brut

// p est automatiquement détruit (delete implicite) à la fin de la portée — pas de delete à écrire
```

`unique_ptr` enveloppe un pointeur brut (voir [[Mémoire moderne C++ 02 — new & delete]]) dans un objet RAII (voir [[Mémoire moderne C++ 01 — RAII]]) : son destructeur appelle `delete` automatiquement. Utilisé correctement, il élimine complètement le risque de fuite ou d'oubli de `delete`.

```cpp
class Personne {
public:
    Personne(std::string n) : nom(n) {}
    void afficher() const { std::cout << nom << "\n"; }
private:
    std::string nom;
};

std::unique_ptr<Personne> p = std::make_unique<Personne>("Alice");
p->afficher();      // -> fonctionne comme sur un pointeur brut
(*p).afficher();     // équivalent, rarement utilisé
```

## Propriété exclusive — pas de copie possible

```cpp
std::unique_ptr<int> a = std::make_unique<int>(10);
std::unique_ptr<int> b = a;   // ❌ erreur de compilation — le constructeur de copie est supprimé
```

> [!info] `unique_ptr` interdit délibérément la copie
> Comme évoqué en [[POO C++ 03 — Constructeur par copie & opérateur d'affectation]] avec `= delete`, `unique_ptr` supprime son constructeur de copie et son opérateur d'affectation par copie : deux `unique_ptr` ne peuvent jamais posséder le même objet en même temps. C'est la garantie centrale du type — la propriété est **exclusive**, jamais partagée.

## Transférer la propriété avec `std::move`

```cpp
std::unique_ptr<int> a = std::make_unique<int>(10);
std::unique_ptr<int> b = std::move(a);   // ✅ transfère la propriété — a devient vide (nullptr)

std::cout << (a == nullptr);   // true — a ne possède plus rien
std::cout << *b;                 // 10 — b possède désormais la ressource
```

`std::move` ne copie rien : il transfère la propriété d'un `unique_ptr` à un autre. Le mécanisme exact (référence rvalue) est détaillé dans [[Mémoire moderne C++ 06 — Références rvalue & std::move]] — retenir ici que c'est la seule façon de faire circuler un `unique_ptr`.

## Passer un `unique_ptr` en paramètre

```cpp
void consommer(std::unique_ptr<Personne> p) {   // prend possession — appelant doit std::move
    p->afficher();
}   // p détruit ici

void observer(const Personne& p) {                // ✅ ne prend pas possession — juste un accès
    p.afficher();
}

std::unique_ptr<Personne> p = std::make_unique<Personne>("Bob");
observer(*p);              // ✅ accès sans transfert — p reste valide après l'appel
consommer(std::move(p));    // ✅ transfert explicite — p devient vide après cet appel
```

> [!tip] Ne pas prendre un `unique_ptr` en paramètre si la fonction n'a pas besoin d'en être propriétaire
> La plupart des fonctions n'ont besoin que d'utiliser l'objet, pas de décider de sa durée de vie — préférer `const Personne&` (ou `Personne*` si `nullptr` est un cas valide) en paramètre, et ne réserver `std::unique_ptr<Personne>` en paramètre par valeur qu'aux fonctions qui doivent explicitement prendre ou transférer la propriété.

## Accès au pointeur brut sans transfert : `get()`

```cpp
std::unique_ptr<Personne> p = std::make_unique<Personne>("Alice");

Personne* brut = p.get();   // ✅ observe le pointeur, ne transfère pas la propriété
// p reste responsable de la destruction — ne jamais faire delete brut manuellement
```

> [!warning] Ne jamais `delete` le résultat de `get()`
> `get()` renvoie le pointeur brut géré, sans transférer la responsabilité de sa destruction. Le supprimer manuellement provoquerait un double `delete` quand `p` sera lui-même détruit — voir [[Mémoire moderne C++ 02 — new & delete]].

## `reset()` et `release()`

```cpp
std::unique_ptr<int> p = std::make_unique<int>(10);

p.reset();                          // détruit l'objet actuel, p devient vide
p.reset(new int(20));                // détruit l'ancien, prend possession du nouveau

int* brut = p.release();             // ⚠️ p abandonne la propriété SANS détruire l'objet — responsabilité manuelle désormais
delete brut;                          // à la charge de l'appelant maintenant
```

## `unique_ptr` sur un tableau

```cpp
std::unique_ptr<int[]> tab = std::make_unique<int[]>(10);   // appelle delete[] automatiquement
tab[0] = 42;                                                  // accès indexé comme un tableau
```

## Cas particuliers

> [!tip] Coût nul par rapport à un pointeur brut
> `unique_ptr` n'ajoute (sans destructeur personnalisé) aucune donnée supplémentaire par rapport au pointeur brut qu'il enveloppe, et aucune opération atomique — contrairement à `shared_ptr` (voir [[Mémoire moderne C++ 04 — std::shared_ptr]]). Le réflexe par défaut en C++ moderne : `unique_ptr` sauf besoin explicite de partage de propriété.

## Prérequis & suite

- [[Mémoire moderne C++ — Index des fiches]] ← retour à l'index du module
- [[Mémoire moderne C++ 02 — new & delete]] ← précédent
- [[POO C++ 03 — Constructeur par copie & opérateur d'affectation]] ← prérequis (`= delete`, non-copiabilité)
- [[Mémoire moderne C++ 04 — std::shared_ptr]] ← suite logique
