#cpp #mémoire #move-semantics #rule-of-five

## Compléter l'exemple `Buffer` avec le déplacement

[[POO C++ 03 — Constructeur par copie & opérateur d'affectation]] a construit un constructeur de copie et un opérateur d'affectation par copie pour `Buffer`, qui gère un `int*` alloué dynamiquement. Ajoutons les versions par déplacement :

```cpp
class Buffer {
public:
    int* data;
    int taille;

    Buffer(int t) : taille(t) { data = new int[taille]; }

    // Constructeur de déplacement
    Buffer(Buffer&& autre) noexcept : data(autre.data), taille(autre.taille) {
        autre.data = nullptr;    // ✅ vide l'original — plus rien à détruire de son côté
        autre.taille = 0;
    }

    // Opérateur d'affectation par déplacement
    Buffer& operator=(Buffer&& autre) noexcept {
        if (this == &autre) return *this;

        delete[] data;             // libérer la ressource actuelle
        data = autre.data;          // voler le pointeur — pas de nouvelle allocation, pas de copie
        taille = autre.taille;
        autre.data = nullptr;        // vider l'original
        autre.taille = 0;

        return *this;
    }

    ~Buffer() { delete[] data; }
};

Buffer b1(1000);
Buffer b2 = std::move(b1);   // ✅ appelle le constructeur de déplacement — O(1), pas de copie de 1000 int
```

> [!info] La différence avec la copie tient en une ligne
> Comparer avec le constructeur de copie de [[POO C++ 03 — Constructeur par copie & opérateur d'affectation]] : la copie fait `new int[taille]` puis recopie chaque élément (O(n)) ; le déplacement se contente de récupérer le pointeur `data` déjà alloué (O(1)) et vide l'original pour éviter un double `delete[]` à la destruction des deux objets.

## Pourquoi `noexcept` compte

```cpp
std::vector<Buffer> v;
v.push_back(Buffer(100));
v.push_back(Buffer(200));   // le vector peut avoir besoin de réallouer et déplacer les éléments existants
```

> [!warning] Sans `noexcept`, les conteneurs standards préfèrent copier
> Quand un `std::vector` doit réallouer son buffer interne, il doit transférer les éléments existants vers le nouvel emplacement. S'il utilisait le déplacement et qu'une exception survenait à mi-chemin, il se retrouverait avec certains éléments déplacés (donc vidés dans l'ancien buffer) et d'autres non — un état incohérent impossible à annuler proprement. Pour garantir la sécurité en cas d'exception, `std::vector` n'utilise le constructeur de déplacement que s'il est marqué `noexcept` ; sinon, il retombe silencieusement sur la copie, plus lente mais annulable en cas d'échec. Marquer `noexcept` un constructeur de déplacement qui ne peut effectivement pas lever d'exception (le cas courant : juste copier des pointeurs) est donc important pour la performance réelle, pas seulement documentaire.

## Rule of Five — la Rule of Three complétée

> [!info] Rule of Five
> [[POO C++ 03 — Constructeur par copie & opérateur d'affectation]] a introduit la Rule of Three (destructeur, constructeur de copie, opérateur d'affectation par copie). Le move semantics y ajoute deux membres :
> 1. Destructeur
> 2. Constructeur de copie
> 3. Opérateur d'affectation par copie
> 4. **Constructeur de déplacement**
> 5. **Opérateur d'affectation par déplacement**
>
> Même logique qu'avant : une classe qui gère explicitement une ressource (et qui a donc besoin d'un destructeur personnalisé) a presque toujours besoin des quatre autres pour un comportement correct et performant en toutes circonstances.

```cpp
class Buffer {
public:
    Buffer(const Buffer&) = default;              // ou = delete, ou personnalisé
    Buffer& operator=(const Buffer&) = default;
    Buffer(Buffer&&) noexcept = default;
    Buffer& operator=(Buffer&&) noexcept = default;
    ~Buffer() = default;
};
```

## Rule of Zero — la meilleure Rule of Five est de ne pas l'écrire

```cpp
class Personne {
public:
    Personne(std::string n, std::vector<int> notes) : nom(n), notes(notes) {}
    // ❌ aucun destructeur, aucun constructeur/opérateur de copie ou déplacement écrit ici

private:
    std::string nom;         // gère déjà sa mémoire (RAII) — copie et déplacement corrects par défaut
    std::vector<int> notes;   // idem
};

Personne p1("Alice", {10, 15, 12});
Personne p2 = p1;              // ✅ copie automatique correcte — copie nom et notes membre à membre
Personne p3 = std::move(p1);    // ✅ déplacement automatique correct — déplace nom et notes membre à membre
```

> [!tip] Rule of Zero — composer avec des types RAII plutôt que gérer une ressource soi-même
> Si tous les membres d'une classe sont déjà des types RAII (`std::string`, `std::vector`, `std::unique_ptr`, voir [[Mémoire moderne C++ 01 — RAII]]), le compilateur génère automatiquement des constructeurs/opérateurs de copie et de déplacement corrects, membre par membre — aucun des cinq membres de la Rule of Five n'a besoin d'être écrit à la main. `Buffer` (avec son `int*` brut) n'a besoin d'écrire tout cela que parce qu'il gère directement une ressource ; en pratique, préférer `std::vector<int>` ou `std::unique_ptr<int[]>` à `int*` dans `Buffer` aurait évité tout ce module de code.

## Cas particuliers

> [!warning] Un constructeur de copie personnalisé désactive la génération implicite du déplacement
> Définir explicitement un constructeur de copie, un opérateur d'affectation par copie, ou un destructeur empêche le compilateur de générer implicitement les versions par déplacement — elles retombent silencieusement sur la copie si elles ne sont pas écrites. Si le déplacement est voulu en plus d'une de ces trois méthodes personnalisées, il faut l'écrire explicitement (ou `= default`).

## Prérequis & suite

- [[Mémoire moderne C++ — Index des fiches]] ← retour à l'index du module
- [[Mémoire moderne C++ 06 — Références rvalue & std::move]] ← précédent
- [[POO C++ 03 — Constructeur par copie & opérateur d'affectation]] ← prérequis (Rule of Three)
- [[Templates C++ — Index des fiches]] ← suite logique du domaine C++
