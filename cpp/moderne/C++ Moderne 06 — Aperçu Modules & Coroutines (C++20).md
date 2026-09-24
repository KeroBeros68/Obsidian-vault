#cpp #moderne #modules #coroutines #cpp20 #aperçu

> [!info] Fiche d'aperçu, pas d'approfondissement
> Modules et coroutines sont deux fonctionnalités C++20 denses, dont la maîtrise complète dépasse le cadre d'une seule fiche — l'objectif ici est de comprendre le problème que chacune résout et à quoi s'attendre en les rencontrant dans du code, pas de les pratiquer en profondeur.

## Modules — remplacer `#include` par une compilation d'interface

```cpp
// mathutils.cppm — définition du module
export module mathutils;

export int carre(int n) {   // export rend cette fonction visible depuis l'extérieur
    return n * n;
}

int aideInterne(int n) {     // non exportée — invisible en dehors du module, sans "static" à ajouter
    return n + 1;
}
```

```cpp
// main.cpp — utilisation
import mathutils;

int main() {
    std::cout << carre(5);   // ✅ 25
}
```

> [!info] Le problème que `#include` pose
> Chaque `#include` (voir [[Bases C++ 01 — Compilation & structure d'un programme]]) copie-colle textuellement le contenu d'un en-tête dans chaque fichier `.cpp` qui l'inclut — ce même texte est reparsé, retraduit, à chaque unité de compilation, ce qui ralentit fortement les gros projets. Les macros du préprocesseur (`#define`) fuient aussi sans aucune limite entre fichiers. Un module est compilé **une seule fois** sous une forme binaire intermédiaire, puis simplement importé — plus rapide à grande échelle, et `export` contrôle explicitement ce qui est visible, contrairement à un en-tête où tout ce qui n'est pas `static`/dans un espace de noms anonyme est exposé par défaut.

> [!warning] Adoption encore partielle en pratique
> Le support des modules varie selon le compilateur et le système de build utilisés — un projet C++20 récent peut très bien continuer à utiliser `#include` exclusivement. À reconnaître dans du code rencontré, sans attendre que ce soit la norme dominante à court terme.

## Coroutines — des fonctions qui peuvent se suspendre

```cpp
#include <coroutine>

Generateur compter(int debut, int fin) {
    for (int i = debut; i <= fin; i++) {
        co_yield i;   // suspend la fonction ICI, renvoie i, reprendra à cette ligne au prochain appel
    }
}

for (int n : compter(1, 5)) {   // 1, 2, 3, 4, 5 — un par un, à la demande
    std::cout << n << " ";
}
```

> [!info] Une fonction normale s'exécute jusqu'au bout ou pas du tout
> `co_yield` (et `co_await`, `co_return`) permet à une fonction de **suspendre** son exécution en cours de route, de renvoyer une valeur intermédiaire, puis de **reprendre exactement où elle s'était arrêtée** au prochain appel — impossible avec une fonction ordinaire, qui s'exécute entièrement avant de rendre la main. Le principe rappelle les vues paresseuses de [[C++ Moderne 05 — Ranges (C++20)]] : produire une valeur seulement quand elle est effectivement demandée, sans calculer toute la séquence à l'avance.

```cpp
Tache<int> recupererDonnees() {
    int resultat = co_await appelReseauAsynchrone();   // suspend jusqu'à la réponse, sans bloquer le thread
    co_return resultat * 2;
}
```

> [!warning] Une machinerie interne complexe, généralement fournie par une bibliothèque
> Écrire le type de retour d'une coroutine (`Generateur`, `Tache` ci-dessus) demande de définir soi-même un `promise_type` respectant un protocole précis — une mécanique bas niveau rarement écrite à la main en pratique. La plupart des usages réels s'appuient sur des types déjà fournis par une bibliothèque (`std::generator` en C++23, ou des bibliothèques tierces pour l'asynchrone) plutôt que d'implémenter cette machinerie directement.

## Où ces sujets mènent ensuite

> [!tip] Hors du périmètre couvert ici
> Les coroutines trouvent leur usage le plus concret en programmation asynchrone/concurrente — sujet du futur module [[Concurrence C++ — Index des fiches]] (non couvert pour l'instant, voir [[C++ — Home]]). Considérer cette fiche comme une carte du terrain plutôt qu'un guide de mise en œuvre : de quoi reconnaître ces constructions dans du code C++20 et savoir ce qu'elles résolvent, avant d'aller plus loin le jour où le besoin s'en fera sentir.

## Prérequis & suite

- [[C++ Moderne — Index des fiches]] ← retour à l'index du module
- [[C++ Moderne 05 — Ranges (C++20)]] ← précédent
- [[C++ — Home]] ← retour à l'accueil du domaine, vue d'ensemble complète
