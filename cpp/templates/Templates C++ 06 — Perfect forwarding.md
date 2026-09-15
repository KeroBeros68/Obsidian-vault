#cpp #templates #forwarding #rvalue

## Le problème : une fonction générique qui transmet ses arguments

```cpp
template<typename T>
void wrapper(T&& arg) {
    fonctionCible(arg);   // ⚠️ arg a un nom → toujours traité comme une lvalue ici
}
```

[[Mémoire moderne C++ 06 — Références rvalue & std::move]] a montré qu'une référence rvalue **nommée** redevient une lvalue à l'intérieur du corps de la fonction. Problème pour une fonction générique qui ne fait que retransmettre ses arguments à une autre fonction : elle perd systématiquement l'information « c'était une rvalue » — même si l'appelant a passé une véritable valeur temporaire.

## Référence universelle (*forwarding reference*) — un `T&&` spécial

```cpp
template<typename T>
void wrapper(T&& arg) { /* ... */ }   // T&& ICI, dans un contexte de déduction de template

int x = 5;
wrapper(x);    // T déduit à int&  → T&& devient int& && → se réduit à int&   (lvalue)
wrapper(10);    // T déduit à int   → T&& reste int&&                          (rvalue)
```

> [!info] `T&&` n'est une vraie référence rvalue QUE hors contexte de déduction
> [[Mémoire moderne C++ 06 — Références rvalue & std::move]] utilisait `T&&` dans une fonction à type **fixe** (`void f(int&& x)`) — une vraie référence rvalue, qui ne se lie qu'à des rvalues. Ici, `T` est lui-même un paramètre de template en cours de déduction : `T&&` devient une **référence universelle**, qui se lie à une lvalue *ou* une rvalue selon ce qui est déduit pour `T`. La distinction ne tient qu'à ce contexte précis (`template<typename T> f(T&&)`, ou `auto&&`) — un `T&&` où `T` n'est pas en cours de déduction (comme un membre de classe) est une référence rvalue ordinaire.

## Règles d'effondrement de références (*reference collapsing*)

| Déduit comme | `T&&` devient |
|---|---|
| `T = U&` (lvalue passée) | `U& && → U&` |
| `T = U` (rvalue passée) | `U&& && → U&&` |

> [!info] Seul `&& &&` reste `&&`
> Le compilateur ne permet pas de « référence vers référence » à proprement parler : quand la déduction produit une référence sur une référence, une règle d'effondrement s'applique — `& &`, `& &&` et `&& &` deviennent tous `&`, seul `&& &&` reste `&&`. C'est ce mécanisme, invisible dans le code source, qui fait qu'une référence universelle se comporte différemment selon la catégorie de valeur de l'argument.

## `std::forward` — préserver la catégorie de valeur

```cpp
template<typename T>
void wrapper(T&& arg) {
    fonctionCible(std::forward<T>(arg));   // ✅ transmet arg EXACTEMENT comme il a été reçu
}

int x = 5;
wrapper(x);    // fonctionCible reçoit une lvalue — comme x l'était
wrapper(10);    // fonctionCible reçoit une rvalue — comme 10 l'était
```

> [!info] `std::forward` vs `std::move`
> `std::move` (voir [[Mémoire moderne C++ 06 — Références rvalue & std::move]]) convertit **toujours** en rvalue, sans condition. `std::forward<T>(arg)` ne convertit en rvalue que **si `T` a été déduit comme un type non-référence** (donc si l'argument d'origine était une rvalue) — sinon, il laisse `arg` en lvalue. C'est cette transmission conditionnelle, fidèle à ce que l'appelant a réellement fourni, qui donne son nom au *perfect forwarding*.

## Le cas d'usage central : les fonctions de construction génériques

```cpp
template<typename T, typename... Args>
std::unique_ptr<T> monMakeUnique(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));   // reprend Templates C++ 05
}

class Personne {
public:
    Personne(std::string nom, int age) { /* ... */ }
};

std::string s = "Alice";
monMakeUnique<Personne>(s, 30);          // s transmise comme lvalue → copiée dans le constructeur
monMakeUnique<Personne>(std::string("Bob"), 25);  // rvalue transmise telle quelle → déplacée, pas copiée
```

> [!tip] Sans `std::forward`, tout redevient une copie
> Sans `std::forward<Args>(args)...`, chaque argument du pack serait transmis comme une lvalue (voir la règle du nom qui redevient lvalue, en haut de cette fiche) — même un `std::string("Bob")` temporaire perdrait sa nature de rvalue en traversant `monMakeUnique`, et le constructeur de `Personne` recevrait une copie au lieu d'un déplacement (voir [[Mémoire moderne C++ 07 — Constructeur & affectation par déplacement]]). C'est exactement ce que fait `std::vector::emplace_back` en interne, détaillé dans [[STL Conteneurs — Index des fiches]].

## Prérequis & suite

- [[Templates C++ — Index des fiches]] ← retour à l'index du module
- [[Templates C++ 05 — Variadic templates]] ← précédent
- [[Mémoire moderne C++ 06 — Références rvalue & std::move]] ← prérequis direct
- [[Templates C++ 07 — Concepts (C++20)]] ← suite logique, dernière fiche du module
