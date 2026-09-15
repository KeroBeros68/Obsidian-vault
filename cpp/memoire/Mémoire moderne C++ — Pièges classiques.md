#cpp #mémoire #pièges #erreurs #debugging

## 🪤 Piège 1 — Oubli de `delete` (fuite mémoire)

```cpp
void f() {
    int* p = new int(42);
    // pas de delete p; — fuite à chaque appel de f()
}
```

Préférer un `unique_ptr`/`shared_ptr`, qui libère automatiquement — voir [[Mémoire moderne C++ 03 — std::unique_ptr]].

---

## 🪤 Piège 2 — Double `delete`

```cpp
int* p = new int(5);
delete p;
delete p;   // ❌ comportement indéterminé
```

Mettre `p = nullptr;` après un `delete` limite ce risque — voir [[Mémoire moderne C++ 02 — new & delete]].

---

## 🪤 Piège 3 — `delete` au lieu de `delete[]`

```cpp
int* tab = new int[10];
delete tab;     // ❌ comportement indéterminé
delete[] tab;    // ✅
```

Voir [[Mémoire moderne C++ 02 — new & delete]].

---

## 🪤 Piège 4 — `delete` manuel sur le résultat de `get()`

```cpp
std::unique_ptr<int> p = std::make_unique<int>(42);
int* brut = p.get();
delete brut;   // ❌ double free garanti quand p sera détruit
```

`get()` n'accorde jamais la propriété — voir [[Mémoire moderne C++ 03 — std::unique_ptr]].

---

## 🪤 Piège 5 — Copier un `unique_ptr` au lieu de le déplacer

```cpp
std::unique_ptr<int> a = std::make_unique<int>(10);
std::unique_ptr<int> b = a;   // ❌ erreur de compilation
```

`std::move(a)` pour transférer explicitement — voir [[Mémoire moderne C++ 03 — std::unique_ptr]].

---

## 🪤 Piège 6 — Cycle de `shared_ptr`

```cpp
struct Noeud { std::shared_ptr<Noeud> suivant; };
auto a = std::make_shared<Noeud>();
auto b = std::make_shared<Noeud>();
a->suivant = b;
b->suivant = a;   // ❌ fuite — le compteur des deux ne descend jamais à zéro
```

Un des deux sens de la relation doit être un `weak_ptr` — voir [[Mémoire moderne C++ 05 — std::weak_ptr]].

---

## 🪤 Piège 7 — Déréférencer un `weak_ptr` sans `lock()`

```cpp
std::weak_ptr<int> w = a;
int x = *w;   // ❌ erreur de compilation — pas d'operator* sur weak_ptr
```

Toujours passer par `lock()` — voir [[Mémoire moderne C++ 05 — std::weak_ptr]].

---

## 🪤 Piège 8 — Utiliser un objet après `std::move`

```cpp
std::string s1 = "bonjour";
std::string s2 = std::move(s1);
std::cout << s1.length();   // ⚠️ s1 est dans un état non spécifié — résultat imprévisible
```

Ne réutiliser un objet "moved-from" que pour le réassigner ou le laisser être détruit — voir [[Mémoire moderne C++ 06 — Références rvalue & std::move]].

---

## 🪤 Piège 9 — Oublier `noexcept` sur un constructeur de déplacement

```cpp
class Buffer {
public:
    Buffer(Buffer&& autre) { /* ... */ }   // ⚠️ pas noexcept
};

std::vector<Buffer> v;
// lors d'une réallocation, std::vector retombe sur la COPIE, plus lente, faute de garantie noexcept
```

Marquer `noexcept` un constructeur de déplacement qui ne peut pas lever — voir [[Mémoire moderne C++ 07 — Constructeur & affectation par déplacement]].

---

## 🪤 Piège 10 — Une référence rvalue nommée n'est pas une rvalue

```cpp
void f(std::string&& s) {
    std::string copie = s;   // ⚠️ copie — s a un nom, donc c'est une lvalue ici
}
```

`std::move(s)` de nouveau nécessaire pour forcer le déplacement — voir [[Mémoire moderne C++ 06 — Références rvalue & std::move]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Oubli de `delete` | `unique_ptr`/`shared_ptr` |
| Double `delete` | Mettre à `nullptr` après libération, ou smart pointer |
| `delete` au lieu de `delete[]` | Faire correspondre exactement `new[]`/`delete[]` |
| `delete` sur le résultat de `get()` | Ne jamais le faire — `get()` n'accorde pas la propriété |
| Copier un `unique_ptr` | `std::move()` pour transférer |
| Cycle de `shared_ptr` | `weak_ptr` sur un des deux sens de la relation |
| Déréférencer un `weak_ptr` directement | Passer par `lock()` |
| Utiliser un objet après `std::move` | Le réassigner ou le laisser être détruit uniquement |
| Constructeur de déplacement sans `noexcept` | L'ajouter s'il ne peut pas lever d'exception |
| Référence rvalue nommée traitée comme une rvalue | Re-caster avec `std::move()` |
