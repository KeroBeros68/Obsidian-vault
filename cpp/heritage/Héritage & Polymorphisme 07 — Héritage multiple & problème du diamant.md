#cpp #héritage #multiple #diamant

## Héritage multiple — syntaxe

Contrairement à beaucoup d'autres langages orientés objet, le C++ autorise une classe à hériter directement de **plusieurs** classes de base.

```cpp
class Volant {
public:
    void voler() const { std::cout << "vole\n"; }
};

class Nageur {
public:
    void nager() const { std::cout << "nage\n"; }
};

class Canard : public Volant, public Nageur {   // hérite des deux
};

Canard c;
c.voler();   // vole
c.nager();   // nage
```

Sans relation entre `Volant` et `Nageur`, ce cas ne pose aucun problème : `Canard` combine simplement les deux capacités (souvent appelé pattern *mixin*).

## Le problème du diamant

Le problème apparaît quand **deux bases intermédiaires partagent elles-mêmes une base commune** :

```cpp
class Appareil {
public:
    std::string numeroSerie;
};

class Telephone : public Appareil { };
class Appareil_Photo : public Appareil { };

class SmartphoneAppareilPhoto : public Telephone, public Appareil_Photo { };
```

```
        Appareil
        /      \
  Telephone   Appareil_Photo
        \      /
  SmartphoneAppareilPhoto
```

```cpp
SmartphoneAppareilPhoto s;
s.numeroSerie = "ABC123";   // ❌ erreur de compilation — ambigu
```

> [!warning] Deux copies distinctes de `Appareil`
> `SmartphoneAppareilPhoto` contient en réalité **deux sous-objets `Appareil` séparés** — un hérité via `Telephone`, un autre via `Appareil_Photo`, chacun avec son propre `numeroSerie`. `s.numeroSerie` est ambigu car le compilateur ne sait pas lequel des deux est visé ; il faut désambiguïser explicitement : `s.Telephone::numeroSerie` ou `s.Appareil_Photo::numeroSerie`.

## La solution : héritage virtuel

```cpp
class Appareil {
public:
    std::string numeroSerie;
};

class Telephone : public virtual Appareil { };        // virtual ici
class Appareil_Photo : public virtual Appareil { };    // et ici

class SmartphoneAppareilPhoto : public Telephone, public Appareil_Photo { };

SmartphoneAppareilPhoto s;
s.numeroSerie = "ABC123";   // ✅ un seul sous-objet Appareil, partagé
```

```
        Appareil (unique, partagé)
        /      \
  Telephone   Appareil_Photo
        \      /
  SmartphoneAppareilPhoto
```

`public virtual Appareil` demande au compilateur de ne créer **qu'un seul** sous-objet `Appareil`, partagé par toutes les classes qui héritent virtuellement de lui dans la hiérarchie — le diamant est résolu, `numeroSerie` redevient non ambigu.

> [!warning] Construction plus complexe avec l'héritage virtuel
> Avec un héritage virtuel, c'est la classe la **plus dérivée** (`SmartphoneAppareilPhoto`) qui devient responsable d'appeler directement le constructeur de la base virtuelle (`Appareil`), même si elle n'en hérite pas directement — sinon un constructeur par défaut implicite est utilisé. Une subtilité de plus qui s'ajoute à l'ordre de construction déjà vu en [[Héritage & Polymorphisme 01 — Héritage simple]].

## Cas particuliers

> [!tip] Éviter le diamant plutôt que le résoudre
> L'héritage virtuel résout un problème qu'il est le plus souvent préférable de ne pas créer. Dans la pratique courante, l'héritage multiple reste utile pour des mixins indépendants sans base commune (comme `Volant`/`Nageur` ci-dessus, ou l'implémentation de plusieurs interfaces abstraites — voir [[Héritage & Polymorphisme 04 — Classes abstraites & interfaces]]), mais une hiérarchie en diamant signale souvent qu'une conception par **composition** (un `Telephone` et un `Appareil_Photo` qui *contiennent* chacun un `Appareil`, plutôt que d'en hériter) serait plus simple à raisonner.

## Prérequis & suite

- [[Héritage & Polymorphisme — Index des fiches]] ← retour à l'index du module
- [[Héritage & Polymorphisme 06 — Destructeur virtuel]] ← précédent
- [[Héritage & Polymorphisme 01 — Héritage simple]] ← prérequis (ordre de construction)
- [[Héritage & Polymorphisme 08 — Downcasting & dynamic_cast]] ← suite logique, dernière fiche du module
