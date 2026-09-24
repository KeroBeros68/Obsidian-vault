#cpp #concurrence #atomic #lock-free

## Le coût d'un mutex pour une simple incrémentation

```cpp
std::mutex mtx;
int compteur = 0;

void incrementer() {
    std::lock_guard<std::mutex> verrou(mtx);   // voir Concurrence C++ 02
    compteur++;
}
```

Pour une opération aussi simple qu'incrémenter un entier, verrouiller/déverrouiller un mutex à chaque appel a un coût disproportionné par rapport à l'opération elle-même.

## `std::atomic<T>` — des opérations garanties indivisibles

```cpp
#include <atomic>

std::atomic<int> compteur{0};

void incrementer() {
    compteur++;   // ✅ atomique — aucun mutex nécessaire
}
```

`std::atomic<int>` garantit que `++`, `--`, l'affectation et la lecture sont exécutés comme des opérations indivisibles au niveau matériel — plusieurs threads peuvent y accéder simultanément sans jamais produire le résultat incohérent vu en [[Concurrence C++ 02 — std::mutex & std::lock_guard]], sans passer par un verrouillage explicite.

## Opérations disponibles

```cpp
std::atomic<int> a{0};

a.store(5);          // écriture atomique
int x = a.load();      // lecture atomique
a.fetch_add(3);         // ajoute 3, retourne l'ANCIENNE valeur — équivalent à a += 3
a++;                     // opérateurs usuels également surchargés — voir Bases C++ 03
```

```cpp
int attendu = 5;
bool succes = a.compare_exchange_strong(attendu, 10);
// si a == attendu (5), remplace a par 10 et retourne true
// sinon, met attendu à jour avec la valeur RÉELLE de a, et retourne false
```

> [!info] `compare_exchange` — la brique de base du lock-free
> Le *compare-and-swap* (CAS) est l'opération atomique fondamentale sur laquelle reposent la plupart des structures de données sans verrou (*lock-free*) : « si la valeur est toujours celle que j'attends, je la remplace ; sinon, dis-moi ce qu'elle est réellement ». Écrire une structure lock-free correcte avec `compare_exchange` reste un sujet avancé, hors du périmètre détaillé ici — retenir le principe et son rôle.

## Ce que `std::atomic` ne résout PAS

```cpp
std::atomic<int> solde{100};
std::atomic<int> historique{0};

void retirer(int montant) {
    solde -= montant;         // ✅ atomique individuellement...
    historique++;               // ✅ ... mais PAS ensemble — un thread peut lire un état incohérent
                                   // entre les deux opérations (solde déjà modifié, historique pas encore)
}
```

> [!warning] `atomic` protège une variable, pas un invariant entre plusieurs variables
> Rendre `solde` et `historique` chacun atomique ne garantit rien sur leur cohérence **mutuelle** — un autre thread peut observer `solde` déjà décrémenté mais `historique` pas encore incrémenté. Dès qu'un invariant relie plusieurs variables, un `std::mutex` (voir [[Concurrence C++ 02 — std::mutex & std::lock_guard]]) protégeant l'ensemble reste nécessaire ; `std::atomic` ne convient qu'à une variable isolée dont les opérations individuelles suffisent.

## Performance : rapide, pas gratuit

> [!tip] `atomic` plutôt qu'un mutex pour un compteur/drapeau isolé
> Une opération atomique se traduit en une instruction processeur dédiée (souvent préfixée `lock` sur x86), nettement moins coûteuse qu'un verrouillage de mutex complet (qui peut impliquer une mise en sommeil du thread par l'OS en cas de contention). Pour un compteur partagé, un drapeau d'arrêt (`std::atomic<bool> arreter`), ou une statistique simple, `atomic` est le choix par défaut — pas pour protéger un ensemble d'opérations liées entre elles.

## Prérequis & suite

- [[Concurrence C++ — Index des fiches]] ← retour à l'index du module
- [[Concurrence C++ 03 — std::unique_lock & std::scoped_lock]] ← précédent
- [[Concurrence C++ 02 — std::mutex & std::lock_guard]] ← prérequis (contraste de coût et de portée)
- [[Concurrence C++ 05 — std::future, std::promise & std::async]] ← suite logique
