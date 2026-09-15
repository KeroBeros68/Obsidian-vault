#cpp #mémoire #raii

## Le principe

**RAII** (*Resource Acquisition Is Initialization*) : lier la durée de vie d'une ressource (mémoire, fichier, verrou, connexion réseau) à celle d'un objet. La ressource est acquise dans le constructeur, libérée dans le destructeur — déjà entrevu en [[POO C++ 02 — Constructeurs & Destructeurs]].

```cpp
class GestionnaireFichier {
public:
    GestionnaireFichier(const std::string& chemin) {
        fichier = fopen(chemin.c_str(), "r");
    }
    ~GestionnaireFichier() {
        if (fichier) fclose(fichier);   // libération garantie, quoi qu'il arrive
    }

private:
    FILE* fichier;
};

void lire(const std::string& chemin) {
    GestionnaireFichier f(chemin);
    // ... utiliser f ...
}   // ← fclose() appelé ici automatiquement, à la sortie du bloc
```

## Pourquoi c'est central en C++ : pas de `finally`

Beaucoup de langages exposent un bloc `finally` garantissant l'exécution d'un nettoyage même en cas d'exception. Le C++ n'en a pas — RAII joue exactement ce rôle, via le mécanisme de **déroulement de pile** (stack unwinding).

```cpp
void traiter() {
    GestionnaireFichier f("data.txt");
    verifierDonnees();   // lève une exception si les données sont invalides
    ecrireResultat(f);
}   // jamais atteint si verifierDonnees() lève — et pourtant ~GestionnaireFichier() s'exécute quand même
```

> [!info] Le destructeur s'exécute même quand une exception traverse la portée
> Quand une exception est levée, le C++ détruit automatiquement tous les objets locaux déjà construits dans les portées qu'elle traverse, dans l'ordre inverse de leur construction — exactement comme une sortie de bloc normale (voir [[Héritage & Polymorphisme 01 — Héritage simple]] pour l'ordre de destruction). `~GestionnaireFichier()` s'exécute donc, et le fichier est fermé, même si `verifierDonnees()` lève une exception avant `ecrireResultat`.

## Le contraste avec la gestion manuelle (C, ou C++ sans RAII)

```c
// Pattern C classique : "goto cleanup"
FILE* f = fopen("data.txt", "r");
if (!f) return -1;

int* buffer = malloc(1024 * sizeof(int));
if (!buffer) { fclose(f); return -1; }          // ⚠️ chaque point de sortie doit tout libérer

if (erreur()) { free(buffer); fclose(f); return -1; }   // ⚠️ répété à chaque cas d'erreur

free(buffer);
fclose(f);
```

> [!warning] Un chemin de sortie oublié = une fuite
> Sans RAII, chaque `return`, chaque `goto`, chaque exception potentielle est un endroit où libérer manuellement toutes les ressources déjà acquises — un seul oubli, et c'est une fuite (mémoire, descripteur de fichier, verrou jamais relâché). RAII élimine cette classe entière de bugs : la libération est écrite **une seule fois**, dans le destructeur, et s'applique automatiquement à tous les chemins de sortie possibles.

## RAII dans la bibliothèque standard

La plupart des types de la bibliothèque standard sont déjà conçus autour de RAII — leur usage habituel n'a jamais nécessité de libération manuelle :

| Type | Ressource gérée |
|---|---|
| `std::string` | Buffer de caractères — voir [[Bases C++ 06 — Tableaux & std::string]] |
| `std::vector` | Tableau dynamique — voir [[STL Conteneurs — Index des fiches]] |
| `std::fstream` | Descripteur de fichier |
| `std::lock_guard` | Verrou (mutex) — acquis à la construction, relâché à la destruction |
| `std::unique_ptr` / `std::shared_ptr` | Mémoire allouée dynamiquement — voir les fiches suivantes de ce module |

> [!tip] Écrire du C++ moderne, c'est rarement gérer une ressource « à la main »
> La quasi-totalité de la gestion de ressources en C++ moderne consiste à utiliser un type RAII existant (`std::vector`, `std::unique_ptr`...) plutôt qu'à écrire son propre `new`/`delete` ou `fopen`/`fclose` explicite — voir [[Mémoire moderne C++ 02 — new & delete]] pour ce que RAII vient précisément remplacer.

## Prérequis & suite

- [[Mémoire moderne C++ — Index des fiches]] ← retour à l'index du module
- [[POO C++ 02 — Constructeurs & Destructeurs]] ← prérequis (mécanique constructeur/destructeur)
- [[Mémoire moderne C++ 02 — new & delete]] ← suite logique
