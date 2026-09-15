#cpp #stl #synthèse #choix

## Tableau comparatif complet

| Conteneur | Accès indexé | Recherche | Insertion/suppression | Ordre d'itération | Mémoire |
|---|---|---|---|---|---|
| `std::vector` | O(1) | O(n) | O(1) amorti en fin, O(n) ailleurs | Insertion | Contiguë |
| `std::array` | O(1) | O(n) | Taille fixe — pas d'insertion/suppression | Insertion | Contiguë, taille fixe |
| `std::deque` | O(1) | O(n) | O(1) aux extrémités, O(n) au milieu | Insertion | Par blocs |
| `std::list` | ❌ | O(n) | O(1) *(une fois positionné)* | Insertion | Nœuds séparés |
| `std::map` | ❌ *(par clé, O(log n))* | O(log n) | O(log n) | Trié par clé | Arbre |
| `std::unordered_map` | ❌ *(par clé, O(1) moyen)* | O(1) moyen | O(1) moyen | Non garanti | Table de hachage |
| `std::set` | ❌ | O(log n) | O(log n) | Trié | Arbre |
| `std::unordered_set` | ❌ | O(1) moyen | O(1) moyen | Non garanti | Table de hachage |

## Arbre de décision

```
Besoin d'associer une valeur à une clé ?
├── Oui → besoin d'un ordre trié à l'itération ?
│         ├── Oui → std::map
│         └── Non → std::unordered_map (plus rapide, si la clé est hachable)
│
└── Non → juste stocker/parcourir des valeurs ?
          ├── Besoin d'unicité (pas de doublons) ?
          │   ├── Oui, avec ordre trié → std::set
          │   └── Oui, sans besoin d'ordre → std::unordered_set
          │
          └── Doublons acceptés →
              ├── Taille fixe connue à la compilation → std::array
              ├── Insertion/suppression fréquente aux DEUX extrémités → std::deque
              ├── Insertion/suppression fréquente AU MILIEU, avec itérateurs qui doivent rester valides → std::list
              └── Cas par défaut → std::vector
```

> [!tip] `std::vector` par défaut, les autres par exception justifiée
> Reprise du conseil de [[STL Conteneurs 03 — std::list & std::deque]] : `vector` reste le choix par défaut dans l'immense majorité des cas, y compris certains où `list` semblerait théoriquement supérieur — sa contiguïté mémoire (localité de cache) compense souvent, en pratique mesurée, sa complexité asymptotique moins bonne pour l'insertion au milieu. Ne s'écarter de `vector` que pour un besoin précis identifié (clé/valeur, unicité, ordre, ou stabilité d'itérateurs) — jamais par anticipation d'un problème de performance non mesuré.

## Le piège du Big-O théorique vs la performance réelle

> [!warning] La complexité asymptotique ignore le coût constant et le cache
> `std::list` a une complexité O(1) pour l'insertion au milieu contre O(n) pour `std::vector` — sur le papier, `list` gagne. En pratique, `vector` doit déplacer des éléments (coût réel mais séquentiel, très favorable au cache processeur), tandis que `list` traverse des nœuds potentiellement dispersés partout en mémoire (défauts de cache à chaque saut de pointeur). Pour des éléments petits et des collections de taille modeste, `vector` l'emporte souvent en temps réel malgré sa complexité asymptotique moins bonne — mesurer avant d'optimiser sur la seule base de la notation Big-O.

## Prérequis & suite

- [[STL Conteneurs — Index des fiches]] ← retour à l'index du module
- [[STL Conteneurs 06 — std::pair & std::tuple]] ← précédent
- [[STL Algorithmes — Index des fiches]] ← suite logique du domaine C++
