#cpp #héritage #dynamic_cast #rtti

## Upcasting — implicite et toujours sûr

```cpp
Chien rex;
Animal* a = &rex;   // ✅ upcasting implicite — un Chien EST-UN Animal
```

Convertir un pointeur/référence de dérivée vers base ne nécessite aucun cast : c'est toujours valide, déjà utilisé dans tout le module (voir [[Héritage & Polymorphisme 01 — Héritage simple]]).

## Downcasting — la conversion inverse, jamais implicite

```cpp
Animal* a = new Chien();
Chien* c = a;                    // ❌ erreur de compilation — pas de conversion implicite base → dérivée
Chien* c = (Chien*)a;             // ⚠️ cast C-style — compile, mais aucune vérification
Chien* c = static_cast<Chien*>(a); // ⚠️ compile, aucune vérification non plus
```

> [!warning] `static_cast` ne vérifie rien à l'exécution
> ```cpp
> Animal* a = new Chat();            // a pointe en réalité vers un Chat
> Chien* c = static_cast<Chien*>(a);  // ⚠️ compile — mais a ne pointe PAS vers un Chien
> c->aboyer();                        // ❌ comportement indéterminé — accès à un objet du mauvais type
> ```
> `static_cast` (voir [[Bases C++ 02 — Variables, types & auto]]) fait confiance au programmeur : il suppose que la conversion est correcte et ne fait aucune vérification à l'exécution. Si l'hypothèse est fausse, c'est un comportement indéterminé, pas une erreur détectée.

## `dynamic_cast` — downcasting vérifié à l'exécution

```cpp
Animal* a = new Chien();

Chien* c = dynamic_cast<Chien*>(a);
if (c != nullptr) {          // ✅ vérifier avant d'utiliser
    c->aboyer();
}

Animal* a2 = new Chat();
Chat* mauvais = dynamic_cast<Chien*>(a2);   // renvoie nullptr — a2 n'est pas un Chien
```

`dynamic_cast` consulte les informations de type conservées à l'exécution (RTTI — *Run-Time Type Information*) pour vérifier que la conversion est réellement valide. Sur un pointeur, il renvoie `nullptr` en cas d'échec plutôt que de produire un comportement indéterminé.

> [!warning] `dynamic_cast` exige un type polymorphe
> `dynamic_cast` ne fonctionne que si la classe de base a au moins une méthode `virtual` (typiquement le destructeur virtuel — voir [[Héritage & Polymorphisme 06 — Destructeur virtuel]]) : c'est la vtable qui porte les informations RTTI nécessaires. Sans `virtual` dans `Animal`, `dynamic_cast<Chien*>(a)` est une erreur de compilation.

## `dynamic_cast` sur une référence — lève une exception

```cpp
Animal& a = *(new Chat());

try {
    Chien& c = dynamic_cast<Chien&>(a);   // ❌ lève std::bad_cast — pas de "référence nulle" possible
} catch (const std::bad_cast& e) {
    std::cerr << "conversion invalide\n";
}
```

Une référence ne peut pas être nulle (voir [[Bases C++ 09 — Références]]) — `dynamic_cast` sur une référence invalide lève donc `std::bad_cast` plutôt que de renvoyer une valeur sentinelle.

## `typeid` — inspecter le type dynamique

```cpp
#include <typeinfo>

Animal* a = new Chien();
std::cout << typeid(*a).name();   // nom du type dynamique réel (souvent décoré, dépend du compilateur)

if (typeid(*a) == typeid(Chien)) {
    std::cout << "c'est bien un Chien\n";
}
```

## Cas particuliers

> [!tip] Un besoin fréquent de `dynamic_cast` signale souvent un problème de conception
> ```cpp
> for (Animal* a : animaux) {
>     if (Chien* c = dynamic_cast<Chien*>(a)) { c->aboyer(); }
>     else if (Chat* ch = dynamic_cast<Chat*>(a)) { ch->miauler(); }
> }
> // vs.
> for (Animal* a : animaux) {
>     a->parler();   // ✅ une seule méthode virtuelle, pas de cast du tout
> }
> ```
> Si le code teste systématiquement le type réel pour appeler une méthode spécifique, c'est en général le signe qu'une méthode virtuelle dans la classe de base (voir [[Héritage & Polymorphisme 03 — Fonctions virtuelles & polymorphisme]]) résoudrait le problème plus proprement, sans cast ni coût RTTI à l'exécution. `dynamic_cast` reste légitime pour des cas ponctuels où le type précis change réellement le traitement au-delà de ce qu'une interface commune peut exprimer.

## Prérequis & suite

- [[Héritage & Polymorphisme — Index des fiches]] ← retour à l'index du module
- [[Héritage & Polymorphisme 07 — Héritage multiple & problème du diamant]] ← précédent
- [[Héritage & Polymorphisme 06 — Destructeur virtuel]] ← prérequis (type polymorphe requis pour `dynamic_cast`)
- [[Mémoire moderne C++ — Index des fiches]] ← suite logique du domaine C++
