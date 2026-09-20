#cpp #stl #pièges #erreurs #debugging

## 🪤 Piège 1 — Capturer une variable locale par référence dans une lambda qui survit

```cpp
std::function<int()> creerCompteur() {
    int compteur = 0;
    return [&compteur]() { return ++compteur; };   // ❌ compteur détruit à la sortie de la fonction
}

auto f = creerCompteur();
f();   // comportement indéterminé — référence vers une variable qui n'existe plus
```

Capturer par valeur (`[compteur]`) ou par init-capture — voir [[STL Algorithmes 02 — Lambdas avancées]].

---

## 🪤 Piège 2 — `[this]` dans une lambda stockée au-delà de la vie de l'objet

```cpp
class Widget {
public:
    std::function<void()> obtenirCallback() {
        return [this]() { std::cout << valeur; };   // ⚠️ pointeur vers l'objet, pas une copie
    }
private:
    int valeur = 42;
};
```

Utiliser `[*this]` (C++17) si la lambda peut survivre à l'objet — voir [[STL Algorithmes 02 — Lambdas avancées]].

---

## 🪤 Piège 3 — Capturer un `unique_ptr` par valeur classique

```cpp
auto ptr = std::make_unique<int>(42);
auto f = [ptr]() { std::cout << *ptr; };   // ❌ erreur de compilation — unique_ptr non copiable
```

`[p = std::move(ptr)]` — voir [[STL Algorithmes 02 — Lambdas avancées]].

---

## 🪤 Piège 4 — Ignorer le coût de `std::function` dans un code sensible à la performance

```cpp
std::function<int(int)> f = [](int x) { return x * x; };   // allocation possible, indirection à chaque appel
```

Préférer un paramètre de template (`template<typename F> ...`) si le type de l'appelable est connu à la compilation — voir [[STL Algorithmes 03 — std::function]].

---

## 🪤 Piège 5 — `std::find` sur un `map`/`set` au lieu de `.find()`

```cpp
std::map<std::string, int> m = {{"a", 1}};
std::find(m.begin(), m.end(), std::make_pair(std::string("a"), 1));   // ⚠️ O(n), inutilement lent
m.find("a");                                                             // ✅ O(log n)
```

Voir [[STL Algorithmes 04 — Recherche & test]].

---

## 🪤 Piège 6 — Comparateur non strict (`<=` au lieu de `<`)

```cpp
std::sort(v.begin(), v.end(), [](int a, int b) { return a <= b; });   // ❌ comportement indéterminé
```

Toujours une comparaison stricte dans un comparateur — voir [[STL Algorithmes 05 — Tri & comparateurs]].

---

## 🪤 Piège 7 — `std::sort` sur un conteneur sans itérateurs random access

```cpp
std::list<int> l = {3, 1, 2};
std::sort(l.begin(), l.end());   // ❌ erreur de compilation
```

`l.sort()` à la place — voir [[STL Conteneurs 03 — std::list & std::deque]].

---

## 🪤 Piège 8 — Oublier le `.erase()` après `std::remove`

```cpp
std::vector<int> v = {1, 2, 3, 4};
std::remove(v.begin(), v.end(), 2);   // ⚠️ ne change pas v.size() — sans effet apparent si on s'arrête là
```

`v.erase(std::remove(...), v.end());` — voir [[STL Algorithmes 06 — Transformation & erase-remove idiom]].

---

## 🪤 Piège 9 — `std::copy_if` sur un conteneur vide sans `back_inserter`

```cpp
std::vector<int> resultat;   // vide, aucun emplacement à écrire
std::copy_if(v.begin(), v.end(), resultat.begin(), pred);   // ❌ comportement indéterminé — rien à écraser
```

`std::back_inserter(resultat)` — voir [[STL Algorithmes 06 — Transformation & erase-remove idiom]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Capture par référence d'une variable qui ne survit pas | Capturer par valeur ou init-capture |
| `[this]` dans une lambda qui survit à l'objet | `[*this]` (C++17) |
| Capturer un `unique_ptr` par valeur classique | `[p = std::move(ptr)]` |
| `std::function` dans un code critique en performance | Paramètre de template si le type est connu à la compilation |
| `std::find` sur un conteneur associatif | `.find()` propre au conteneur |
| Comparateur avec `<=` | Comparaison stricte (`<`) |
| `std::sort` sur `list` | `list::sort()` |
| `std::remove` sans `.erase()` | Idiome erase-remove complet |
| `std::copy_if` vers un conteneur vide | `std::back_inserter` |
