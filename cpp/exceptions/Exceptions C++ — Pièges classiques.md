#cpp #exceptions #pièges #erreurs #debugging

## 🪤 Piège 1 — Ordre des `catch` du plus général au plus spécifique

```cpp
try {
    throw std::out_of_range("x");
} catch (const std::exception& e) {   // ⚠️ capture tout en premier
    std::cerr << "générique\n";
} catch (const std::out_of_range& e) {   // ❌ jamais atteint — code mort
    std::cerr << "spécifique\n";
}
```

Toujours du plus spécifique au plus général — voir [[Exceptions C++ 01 — try, catch & throw]].

---

## 🪤 Piège 2 — `throw e;` au lieu de `throw;` dans un `catch`

```cpp
try {
    fonctionRisquee();
} catch (const std::exception& e) {
    throw e;   // ⚠️ relance une COPIE, potentiellement tronquée (object slicing)
}
```

`throw;` sans argument préserve le type d'origine — voir [[Exceptions C++ 01 — try, catch & throw]].

---

## 🪤 Piège 3 — Attraper par valeur

```cpp
catch (std::exception e) { std::cerr << e.what(); }   // ❌ slicing — perd la partie dérivée
catch (const std::exception& e) { std::cerr << e.what(); }   // ✅
```

Voir [[Exceptions C++ 05 — Garanties de sécurité & bonnes pratiques]].

---

## 🪤 Piège 4 — Exception non attrapée qui termine le programme

```cpp
void f() { throw std::runtime_error("x"); }
int main() { f(); }   // ❌ pas de try/catch — std::terminate()
```

Toujours attraper au moins au niveau approprié de l'application — voir [[Exceptions C++ 01 — try, catch & throw]].

---

## 🪤 Piège 5 — Rompre la promesse `noexcept`

```cpp
void f() noexcept { throw std::runtime_error("x"); }   // ❌ std::terminate() immédiat, pas de catch possible
```

Ne marquer `noexcept` que ce qui est réellement garanti sans exception — voir [[Exceptions C++ 04 — noexcept]].

---

## 🪤 Piège 6 — Exception s'échappant d'un destructeur

```cpp
class Fichier {
public:
    ~Fichier() { fermer(); }   // ❌ si fermer() lève pendant un déroulement de pile → std::terminate()
};
```

Encapsuler dans un `try`/`catch` local au destructeur — voir [[Exceptions C++ 03 — RAII & exceptions]] et [[Exceptions C++ 05 — Garanties de sécurité & bonnes pratiques]].

---

## 🪤 Piège 7 — `new`/`delete` manuel entre deux allocations

```cpp
Ressource* a = new Ressource();
Ressource* b = new Ressource();   // ⚠️ si ceci lève, a fuit
delete a; delete b;
```

Smart pointers (`unique_ptr`/`shared_ptr`) — voir [[Exceptions C++ 03 — RAII & exceptions]].

---

## 🪤 Piège 8 — Exceptions utilisées comme flux de contrôle normal

```cpp
try {
    int age = analyserAge(saisie);   // ⚠️ lève à chaque saisie invalide, cas fréquent et attendu
} catch (...) { age = 0; }
```

`std::optional`/code de retour pour un cas attendu et fréquent — voir [[Exceptions C++ 05 — Garanties de sécurité & bonnes pratiques]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `catch` générique avant spécifique | Ordonner du plus spécifique au plus général |
| `throw e;` dans un `catch` | `throw;` pour préserver le type d'origine |
| Attraper par valeur | `const Type&` systématiquement |
| Exception jamais attrapée | `try`/`catch` à un niveau approprié |
| Promesse `noexcept` rompue | Ne l'utiliser que si réellement garanti |
| Exception s'échappant d'un destructeur | `try`/`catch` interne au destructeur |
| `new`/`delete` manuel entre deux allocations | Smart pointers |
| Exceptions pour un flux de contrôle attendu | `std::optional`/code de retour |
