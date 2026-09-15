#cpp #templates #class-templates

## Le problème : une classe par type stocké

```cpp
class BoiteInt { public: int valeur; };
class BoiteDouble { public: double valeur; };
```

Même limite que pour les fonctions ([[Templates C++ 01 — Function templates]]) : une classe entière à dupliquer pour chaque type stocké.

## `template` sur une classe

```cpp
template<typename T>
class Boite {
public:
    Boite(T v) : valeur(v) {}

    T get() const { return valeur; }
    void set(T v) { valeur = v; }

private:
    T valeur;
};

Boite<int> b1(42);            // ✅ le type doit être précisé explicitement, contrairement à une fonction
Boite<std::string> b2("hi");
Boite<double> b3(3.14);

std::cout << b1.get();   // 42
```

> [!info] Pas de déduction implicite comme pour une fonction (avant C++17)
> Contrairement à [[Templates C++ 01 — Function templates]], le compilateur ne peut pas déduire `T` du seul argument passé au constructeur pour une classe — `Boite<int>` doit être écrit explicitement. C++17 introduit la **CTAD** (*Class Template Argument Deduction*), qui permet `Boite b1(42);` sans préciser `<int>` dans les cas simples — pratique, mais l'écriture explicite reste la plus claire et la plus portable entre standards.

## Méthodes définies en dehors de la classe

```cpp
template<typename T>
class Boite {
public:
    Boite(T v);
    T get() const;
private:
    T valeur;
};

template<typename T>              // répéter template<typename T> avant chaque définition
Boite<T>::Boite(T v) : valeur(v) {}

template<typename T>
T Boite<T>::get() const { return valeur; }
```

> [!warning] `template<typename T>` doit être répété devant chaque définition
> Contrairement à une classe ordinaire où `NomClasse::methode` suffit (voir [[POO C++ 01 — Classes & Objets]]), chaque méthode d'une classe template définie hors de la classe nécessite son propre `template<typename T>` juste avant, et `Boite<T>::` (avec le `<T>`) au lieu de simplement `Boite::`.

## Instanciation paresseuse des méthodes

```cpp
template<typename T>
class Boite {
public:
    T get() const { return valeur; }
    void trierEnPlace() { std::sort(valeur.begin(), valeur.end()); }   // suppose que T a begin()/end()
private:
    T valeur;
};

Boite<int> b(42);
b.get();   // ✅ compile — get() est instanciée
// trierEnPlace() n'est jamais appelée, jamais instanciée → aucune erreur, même si int n'a ni begin() ni end()
```

> [!info] Seules les méthodes réellement appelées sont compilées
> Une classe template ne génère du code que pour les méthodes effectivement utilisées avec un `T` donné — contrairement à une classe ordinaire dont toutes les méthodes sont vérifiées dès la compilation de la classe. Une méthode jamais appelée pour un `T` qui ne la supporterait pas ne provoque aucune erreur tant qu'elle reste inutilisée pour ce type précis.

## Plusieurs paramètres de type — l'exemple `std::pair`

```cpp
template<typename T1, typename T2>
class Paire {
public:
    Paire(T1 premier, T2 second) : premier(premier), second(second) {}

    T1 premier;
    T2 second;
};

Paire<std::string, int> p("Alice", 30);
std::cout << p.premier << ", " << p.second;   // Alice, 30
```

`std::pair<T1, T2>` de la bibliothèque standard suit exactement ce principe — détaillé quand utile dans [[STL Conteneurs — Index des fiches]].

## Membres statiques d'une classe template

```cpp
template<typename T>
class Compteur {
public:
    Compteur() { nombre++; }
    static int nombre;
};

template<typename T>
int Compteur<T>::nombre = 0;   // une définition par instanciation utilisée

Compteur<int> a, b;
Compteur<double> c;

std::cout << Compteur<int>::nombre;      // 2
std::cout << Compteur<double>::nombre;   // 1 — compteur INDÉPENDANT de Compteur<int>
```

> [!info] Un membre statique par instanciation, pas un seul pour toutes
> Contrairement à [[POO C++ 05 — Membres statiques]] où un membre statique est unique pour toute la classe, `Compteur<int>` et `Compteur<double>` sont en réalité deux classes **distinctes** générées par le compilateur — chacune a donc son propre membre statique `nombre`, totalement indépendant de l'autre.

## Prérequis & suite

- [[Templates C++ — Index des fiches]] ← retour à l'index du module
- [[Templates C++ 01 — Function templates]] ← précédent
- [[POO C++ 05 — Membres statiques]] ← prérequis (contraste sur le membre statique)
- [[Templates C++ 03 — Spécialisation]] ← suite logique
