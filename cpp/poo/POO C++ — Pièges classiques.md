#cpp #poo #pièges #erreurs #debugging

## 🪤 Piège 1 — Objet sans constructeur, membres indéterminés

```cpp
class Point { public: int x, y; };
Point p;              // ⚠️ x et y non initialisés — comme une struct C
p.afficher();          // valeurs imprévisibles
```

Définir un constructeur (ou des valeurs par défaut sur les membres) garantit un état initial valide — voir [[POO C++ 02 — Constructeurs & Destructeurs]].

---

## 🪤 Piège 2 — Le constructeur par défaut disparaît silencieusement

```cpp
class Personne {
public:
    Personne(std::string n) : nom(n) {}
    std::string nom;
};

Personne p;   // ❌ erreur de compilation — aucun constructeur par défaut disponible
```

Dès qu'un constructeur est défini, celui par défaut n'est plus généré automatiquement — voir [[POO C++ 02 — Constructeurs & Destructeurs]].

---

## 🪤 Piège 3 — Copie superficielle d'une ressource possédée

```cpp
class Buffer {
public:
    int* data;
    Buffer(int t) { data = new int[t]; }
    ~Buffer() { delete[] data; }
};

Buffer b1(10);
Buffer b2 = b1;   // ❌ copie le pointeur, pas le tableau — double free à la destruction
```

Écrire un constructeur de copie qui alloue sa propre mémoire — voir [[POO C++ 03 — Constructeur par copie & opérateur d'affectation]].

---

## 🪤 Piège 4 — Auto-affectation non protégée

```cpp
Buffer& operator=(const Buffer& autre) {
    delete[] data;                    // ❌ si autre == *this, on détruit les données
    data = new int[autre.taille];      // AVANT de les recopier depuis elles-mêmes
    // ...
}

b = b;   // corruption silencieuse
```

Toujours vérifier `if (this == &autre) return *this;` en tête d'`operator=` — voir [[POO C++ 03 — Constructeur par copie & opérateur d'affectation]].

---

## 🪤 Piège 5 — Getter/setter sans validation

```cpp
class Personne {
public:
    void setAge(int a) { age = a; }   // ⚠️ aucune vérification
    int getAge() const { return age; }
private:
    int age;
};

p.setAge(-50);   // accepté silencieusement — équivaut à un membre public
```

Un accesseur/mutateur qui n'ajoute aucune validation n'apporte rien par rapport à un membre `public` — voir [[POO C++ 04 — Encapsulation]].

---

## 🪤 Piège 6 — Définition manquante d'un membre statique

```cpp
class Compteur {
public:
    static int total;   // déclaration seule
};

// ❌ erreur d'édition de liens si aucune ligne :
// int Compteur::total = 0;
```

Voir [[POO C++ 05 — Membres statiques]] — sauf `inline static` (C++17), la définition hors classe est obligatoire.

---

## 🪤 Piège 7 — Accéder à un membre non-static depuis une méthode statique

```cpp
class Calculatrice {
public:
    int valeur;
    static int f() { return valeur; }   // ❌ erreur — valeur nécessite un objet, static n'a pas de this
};
```

Voir [[POO C++ 05 — Membres statiques]] et [[POO C++ 06 — this]].

---

## 🪤 Piège 8 — `operator+` qui retourne une référence

```cpp
Vecteur2D& operator+(const Vecteur2D& autre) const {
    Vecteur2D resultat(x + autre.x, y + autre.y);
    return resultat;   // ❌ référence vers un objet local détruit à la sortie
}
```

`operator+`/`operator-`... doivent retourner **par valeur**, pas par référence — voir [[POO C++ 08 — Surcharge d'opérateurs]].

---

## 🪤 Piège 9 — Croire que `friend` est symétrique ou héritée

```cpp
class Moteur { friend class Voiture; /* ... */ };
class Voiture { /* accès aux membres privés de Moteur ✅ */ };
class VoitureSport : public Voiture { /* ❌ n'hérite PAS de l'amitié de Voiture avec Moteur */ };
```

Voir [[POO C++ 07 — friend]] — l'amitié n'est ni symétrique, ni héritée, ni transitive.

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| Objet sans constructeur | Définir un constructeur ou des valeurs par défaut |
| Constructeur par défaut disparu | `NomClasse() = default;` si nécessaire |
| Copie superficielle d'un pointeur possédé | Constructeur de copie qui alloue sa propre mémoire |
| Auto-affectation non protégée | `if (this == &autre) return *this;` |
| Getter/setter sans validation | Ajouter une vérification réelle, sinon autant être `public` |
| Membre statique jamais défini hors classe | Ligne `Type Classe::membre = valeur;` ou `inline static` |
| Accès à un membre non-static depuis `static` | Passer l'objet en paramètre, ou rendre la méthode non-static |
| `operator+` retournant une référence | Retourner par valeur |
| Supposer `friend` symétrique/héritée | Redéclarer l'amitié explicitement à chaque classe qui en a besoin |
