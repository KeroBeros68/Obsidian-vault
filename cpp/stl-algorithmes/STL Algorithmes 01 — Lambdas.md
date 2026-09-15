#cpp #stl #lambdas

## Syntaxe de base

```cpp
auto addition = [](int a, int b) {
    return a + b;
};

addition(3, 4);   // 7
```

Une lambda est une fonction anonyme définie sur place : `[capture](paramètres) { corps }`. Le type de retour est déduit automatiquement du `return` — pas besoin de l'écrire dans la plupart des cas.

```cpp
auto f = [](int a, int b) -> double {   // type de retour explicite (trailing return type)
    return a / b;                          // division entière suivie d'une conversion vers double
};
```

> [!info] Une lambda est un foncteur généré par le compilateur
> [[POO C++ 08 — Surcharge d'opérateurs]] a introduit le foncteur (objet dont la classe définit `operator()`). Une lambda est exactement cela : le compilateur génère en coulisse une classe anonyme avec un `operator() const` correspondant au corps de la lambda — `addition` ci-dessus n'est pas d'un type nommable directement, d'où l'usage systématique d'`auto` pour le stocker.

## La liste de capture `[...]`

Le corps d'une lambda ne voit par défaut aucune variable de la portée englobante — la liste de capture décide explicitement ce qui est accessible à l'intérieur.

```cpp
int seuil = 10;

auto sansCapture = [](int x) { return x > seuil; };   // ❌ erreur de compilation — seuil non capturé
auto avecCapture = [seuil](int x) { return x > seuil; };   // ✅ seuil capturé par valeur
```

## Les quatre formes de capture

```cpp
int a = 1, b = 2;

[]() { };                    // rien capturé
[=]() { return a + b; };      // TOUT capturé PAR VALEUR (copie de a et b)
[&]() { a++; b++; };           // TOUT capturé PAR RÉFÉRENCE (modifie les originaux)
[a]() { return a; };            // seulement a, par valeur
[&a]() { a++; };                 // seulement a, par référence
[a, &b]() { return a + b; };      // a par valeur, b par référence — mélange possible
```

| Capture | Effet |
|---|---|
| `[]` | Aucune variable externe accessible |
| `[=]` | Toutes les variables utilisées, capturées par copie |
| `[&]` | Toutes les variables utilisées, capturées par référence |
| `[x]` | Seulement `x`, par copie |
| `[&x]` | Seulement `x`, par référence |
| `[=, &x]` | Tout par copie, sauf `x` par référence |

> [!tip] Préférer une capture nommée explicite à `[=]`/`[&]`
> `[a, &b]` documente précisément ce que la lambda utilise et comment ; `[=]`/`[&]` capturent silencieusement tout ce que le corps référence, y compris des variables ajoutées plus tard par erreur — voir [[STL Algorithmes — Pièges classiques]] pour le risque concret d'une capture par référence sur une variable locale qui ne survit pas à la lambda.

## Une lambda comme argument de fonction

```cpp
std::vector<int> v = {5, 2, 8, 1, 9};

std::sort(v.begin(), v.end(), [](int a, int b) {
    return a > b;   // tri décroissant — comparateur personnalisé
});
// v = {9, 8, 5, 2, 1}
```

Le cas d'usage le plus fréquent d'une lambda : fournir un comportement personnalisé (comparateur, prédicat, transformation) directement à un algorithme de `<algorithm>` sans définir de fonction séparée — détaillé dans [[STL Algorithmes 05 — Tri & comparateurs]] et les fiches suivantes.

## Prérequis & suite

- [[STL Algorithmes — Index des fiches]] ← retour à l'index du module
- [[POO C++ 08 — Surcharge d'opérateurs]] ← prérequis (foncteur, `operator()`)
- [[STL Algorithmes 02 — Lambdas avancées]] ← suite logique
