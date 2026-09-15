#cpp #poo #static

## Attribut statique — partagé entre tous les objets

Un membre `static` n'existe qu'en **un seul exemplaire**, partagé par tous les objets de la classe — contrairement à un membre normal, dupliqué dans chaque objet.

```cpp
class Compteur {
public:
    Compteur() { nombreInstances++; }   // incrémenté à chaque construction

    static int nombreInstances;          // déclaration — une seule donnée pour toute la classe
};

int Compteur::nombreInstances = 0;   // ✅ définition obligatoire hors classe (avant C++17)

Compteur a, b, c;
std::cout << Compteur::nombreInstances;   // 3 — accessible via la classe, pas besoin d'objet
std::cout << a.nombreInstances;             // 3 aussi — accessible via un objet, mais partagé
```

```
a.nombreInstances ─┐
b.nombreInstances ─┼─→ [ 3 ]   ← un seul emplacement mémoire pour les trois objets
c.nombreInstances ─┘
```

> [!warning] Définition obligatoire hors classe (avant C++17)
> `static int nombreInstances;` dans la classe n'est qu'une **déclaration**. Sans la ligne `int Compteur::nombreInstances = 0;` dans un fichier `.cpp`, l'édition de liens échoue avec une erreur de symbole non défini.

## `inline static` — définition directe (C++17)

```cpp
class Compteur {
public:
    Compteur() { nombreInstances++; }
    inline static int nombreInstances = 0;   // ✅ déclaration + définition en une ligne
};
```

`inline` sur un membre statique (C++17) autorise sa définition directement dans la classe, même si l'en-tête est inclus par plusieurs fichiers `.cpp` — évite la définition séparée requise auparavant.

## Méthode statique — pas d'objet requis

```cpp
class Calculatrice {
public:
    static int carre(int n) {   // pas de "this" implicite, pas d'accès aux membres non-static
        return n * n;
    }
};

int r = Calculatrice::carre(5);   // ✅ appel via la classe, sans créer d'objet
```

> [!info] Différence avec une méthode normale
> Une méthode statique n'a pas de pointeur `this` (voir [[POO C++ 06 — this]]) : elle ne peut accéder qu'à des membres eux-mêmes `static`, jamais aux membres d'un objet particulier, faute d'objet à désigner. Elle se comporte comme une fonction libre simplement rattachée au namespace de la classe.

```cpp
class Calculatrice {
public:
    static int carre(int n) { return n * n; }
    int valeur;

    int doubleValeur() {
        return valeur * 2;      // ✅ méthode normale — this->valeur, this implicite
    }
    static int erreur() {
        return valeur * 2;      // ❌ erreur de compilation — valeur nécessite un objet
    }
};
```

## Cas d'usage typiques

- **Compteur d'instances** (exemple ci-dessus) : suivre combien d'objets existent.
- **Constante partagée par la classe** : `static constexpr double PI = 3.14159;`
- **Fonction utilitaire liée au type** sans avoir besoin d'un objet : `Calculatrice::carre(5)`, `std::string::npos` (une constante statique de la bibliothèque standard, voir [[Bases C++ 06 — Tableaux & std::string]]).

## Cas particuliers

> [!warning] Ne pas confondre avec `static` en dehors d'une classe
> Le mot-clé `static` a plusieurs sens distincts en C++, hérités en partie du C : `static` sur une variable locale la fait persister entre les appels de fonction (identique au C, voir [[Bases — Glossaire]]) ; `static` sur une variable globale ou une fonction limite sa visibilité au fichier ; `static` sur un membre de classe (ce que couvre cette fiche) le partage entre tous les objets. Trois comportements différents pour un seul mot-clé, à distinguer par le contexte.

## Prérequis & suite

- [[POO C++ — Index des fiches]] ← retour à l'index du module
- [[POO C++ 04 — Encapsulation]] ← précédent
- [[POO C++ 06 — this]] ← suite logique (contraste méthode statique / méthode normale)
