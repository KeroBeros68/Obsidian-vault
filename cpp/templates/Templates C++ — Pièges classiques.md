#cpp #templates #pièges #erreurs #debugging

## 🪤 Piège 1 — Déduction ambiguë entre types différents

```cpp
template<typename T>
T maxi(T a, T b) { return a > b ? a : b; }

maxi(3, 7.5);   // ❌ erreur — T ne peut pas être déduit à la fois comme int et double
```

Caster explicitement ou préciser `<double>` — voir [[Templates C++ 01 — Function templates]].

---

## 🪤 Piège 2 — Séparer déclaration et définition dans des fichiers différents

```cpp
// boite.hpp
template<typename T> class Boite { public: T get() const; };

// boite.cpp
template<typename T> T Boite<T>::get() const { return valeur; }   // ❌ jamais vu par les .cpp qui incluent boite.hpp
```

La définition complète doit rester dans l'en-tête — voir [[Templates C++ 01 — Function templates]].

---

## 🪤 Piège 3 — Oublier `template<typename T>` devant une méthode définie hors classe

```cpp
template<typename T>
class Boite { public: T get() const; };

T Boite<T>::get() const { return valeur; }   // ❌ erreur — template<typename T> manquant devant
```

Voir [[Templates C++ 02 — Class templates]].

---

## 🪤 Piège 4 — Croire que `Boite<int>` et `Boite<double>` partagent un état statique

```cpp
template<typename T>
class Compteur { public: static int nombre; };

Compteur<int> a, b;
Compteur<double> c;
// Compteur<int>::nombre et Compteur<double>::nombre sont deux compteurs INDÉPENDANTS
```

Voir [[Templates C++ 02 — Class templates]].

---

## 🪤 Piège 5 — Tenter une spécialisation partielle de fonction

```cpp
template<typename T>
T maxi(T a, T b) { /* ... */ }

template<typename T>
T maxi(T* a, T* b) { /* ... */ }   // ⚠️ ce n'est pas une spécialisation partielle — c'est une surcharge distincte
```

Les function templates n'acceptent que la spécialisation totale — voir [[Templates C++ 03 — Spécialisation]].

---

## 🪤 Piège 6 — Paramètre non-type non constant

```cpp
int n = 5;
Tableau<int, n> t;   // ❌ erreur si n n'est pas constexpr
```

Voir [[Templates C++ 04 — Paramètres non-type & templates à plusieurs paramètres]].

---

## 🪤 Piège 7 — Oublier le cas de base dans un variadic template récursif

```cpp
template<typename T, typename... Reste>
void afficher(T premier, Reste... reste) {
    std::cout << premier << " ";
    afficher(reste...);   // ❌ pas de version afficher() sans paramètre → erreur quand le pack est vide
}
```

Définir la surcharge à zéro paramètre, ou préférer une fold expression — voir [[Templates C++ 05 — Variadic templates]].

---

## 🪤 Piège 8 — `T&&` sans déduction n'est pas une référence universelle

```cpp
void f(std::string&& x) { /* ... */ }   // référence rvalue ORDINAIRE — T n'est pas déduit ici

template<typename T>
void g(T&& x) { /* ... */ }              // référence UNIVERSELLE — T est déduit
```

Ne pas confondre les deux formes — voir [[Templates C++ 06 — Perfect forwarding]].

---

## 🪤 Piège 9 — Transmettre sans `std::forward`

```cpp
template<typename T>
void wrapper(T&& arg) {
    cible(arg);   // ⚠️ arg est toujours une lvalue ici, même si l'appelant a passé une rvalue
}
```

`cible(std::forward<T>(arg));` pour préserver la catégorie de valeur — voir [[Templates C++ 06 — Perfect forwarding]].

---

## 🪤 Piège 10 — Utiliser `std::move` au lieu de `std::forward` dans une fonction générique

```cpp
template<typename T>
void wrapper(T&& arg) {
    cible(std::move(arg));   // ⚠️ convertit TOUJOURS en rvalue, même si l'appelant a passé une lvalue
}
```

`std::move` force systématiquement le déplacement ; seul `std::forward<T>` respecte la catégorie d'origine — voir [[Templates C++ 06 — Perfect forwarding]].

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Déduction ambiguë entre types différents | Caster ou préciser le type explicitement |
| Définition d'un template dans un `.cpp` séparé | Tout garder dans l'en-tête |
| `template<typename T>` oublié avant une méthode hors classe | Le répéter systématiquement |
| Membre statique supposé partagé entre instanciations | Chaque instanciation a son propre membre statique |
| Spécialisation partielle de fonction | Utiliser une surcharge à la place |
| Paramètre non-type non constant | S'assurer qu'il est `constexpr` |
| Variadic récursif sans cas de base | Ajouter la surcharge vide, ou une fold expression |
| `T&&` confondu avec une référence rvalue ordinaire | Vérifier si `T` est en cours de déduction |
| Oubli de `std::forward` | L'ajouter pour préserver lvalue/rvalue |
| `std::move` utilisé à la place de `std::forward` | `std::forward<T>` dans une fonction générique |
