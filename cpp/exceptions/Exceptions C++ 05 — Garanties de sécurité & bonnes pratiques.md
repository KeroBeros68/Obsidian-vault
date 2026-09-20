#cpp #exceptions #garanties #bonnes-pratiques

## Les trois niveaux de garantie d'exception

> [!info] Garantie *no-throw*
> L'opération est garantie de réussir, jamais d'exception — typiquement une fonction `noexcept` (voir [[Exceptions C++ 04 — noexcept]]). Le niveau le plus fort.

> [!info] Garantie forte (*strong guarantee*)
> Si une exception survient, l'état du programme est **inchangé** — comme si l'opération n'avait jamais été tentée (sémantique transactionnelle : tout ou rien). `std::vector::push_back` (voir [[STL Conteneurs 01 — std::vector]]) offre cette garantie : si une réallocation échoue en cours de route, le `vector` d'origine reste intact et valide.

> [!info] Garantie de base (*basic guarantee*)
> Si une exception survient, aucune fuite de ressource ne se produit et les invariants de l'objet restent respectés (voir [[POO C++ 04 — Encapsulation]]) — mais l'objet peut se trouver dans un état différent de celui d'avant l'opération, sans être pour autant invalide. Le minimum acceptable pour tout code exception-safe.

> [!warning] Aucune garantie
> À éviter absolument : une exception laisse le programme dans un état incohérent (ressource fuitée, invariant violé). RAII (voir [[Exceptions C++ 03 — RAII & exceptions]]) rend ce niveau évitable dans l'immense majorité des cas, sans effort particulier.

## Toujours attraper par référence constante

```cpp
try {
    throw FichierIntrouvable("data.txt");   // voir Exceptions C++ 02
} catch (std::exception e) {          // ❌ par VALEUR — object slicing
    std::cerr << e.what() << "\n";       // appelle std::exception::what(), pas FichierIntrouvable::what()
}
```

```cpp
try {
    throw FichierIntrouvable("data.txt");
} catch (const std::exception& e) {   // ✅ par référence constante
    std::cerr << e.what() << "\n";        // appelle la bonne version, via liaison dynamique
}
```

> [!warning] Attraper par valeur tranche l'exception dérivée
> Exactement le même object slicing que [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]] appliqué à une exception : `catch (std::exception e)` copie seulement la partie `std::exception` de l'objet lancé, perdant tout ce que `FichierIntrouvable` y ajoutait. `const std::exception&` (voir [[Bases C++ 09 — Références]]) évite la copie ET préserve le polymorphisme — le réflexe à adopter systématiquement.

## Ne jamais laisser une exception s'échapper d'un destructeur

```cpp
class Fichier {
public:
    ~Fichier() {
        try {
            fermer();   // fermer() peut lever
        } catch (...) {
            // logger l'erreur ici — jamais la laisser sortir du destructeur
        }
    }
};
```

Rappel de [[Exceptions C++ 03 — RAII & exceptions]] : une exception qui s'échappe d'un destructeur pendant un déroulement de pile déjà en cours appelle `std::terminate()` immédiatement. Toute opération risquée dans un destructeur doit être encapsulée dans son propre `try`/`catch` interne.

## Ne pas utiliser les exceptions pour un flux de contrôle normal

```cpp
// ❌ détourné de son usage — une entrée utilisateur invalide n'est pas "exceptionnelle"
try {
    int age = analyserAge(saisieUtilisateur);
} catch (const std::invalid_argument&) {
    age = 0;
}

// ✅ un code de retour ou std::optional suffit pour un cas attendu et fréquent
std::optional<int> age = analyserAge(saisieUtilisateur);
if (!age) { /* gérer l'absence de valeur */ }
```

> [!tip] Réserver les exceptions aux erreurs réellement exceptionnelles
> Lever une exception a un coût réel à l'exécution (déroulement de pile, recherche du `catch` correspondant) — négligeable pour une erreur rare, mais significatif si utilisé pour une condition attendue et fréquente (fin d'itération, validation d'entrée utilisateur courante). Les exceptions modélisent des situations où l'appelant ne peut raisonnablement pas continuer sans une décision explicite — pas un simple retour de fonction alternatif.

## Prérequis & suite

- [[Exceptions C++ — Index des fiches]] ← retour à l'index du module
- [[Exceptions C++ 04 — noexcept]] ← précédent
- [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]] ← prérequis (object slicing appliqué ici aux exceptions)
- [[C++ Moderne — Index des fiches]] ← suite logique du domaine C++
