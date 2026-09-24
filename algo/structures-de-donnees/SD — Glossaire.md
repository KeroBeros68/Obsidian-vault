#algorithmique #structures-de-données #glossaire #référence

| Terme | Définition |
|---|---|
| **ABR (BST)** | Arbre Binaire de Recherche — gauche < racine < droite |
| **adressage ouvert** | Gestion des collisions en cherchant la prochaine case libre |
| **algorithme de Floyd** | Détection de cycle dans une liste chaînée avec deux pointeurs (lent/rapide) |
| **arbre dégénéré** | ABR dont la hauteur est O(n) — insertions en ordre croissant |
| **arbre équilibré** | ABR dont la hauteur est garantie O(log n) — AVL, rouge-noir |
| **AST** | Abstract Syntax Tree — arbre typé représentant la structure grammaticale d'un code source |
| **ast.unparse()** | Regénérer du code Python depuis un AST (Python ≥ 3.9) |
| **Big-O** | Borne supérieure asymptotique — comportement dans le pire cas |
| **chaînage** | Gestion des collisions par liste à chaque case |
| **collision** | Deux clés différentes → même index dans le tableau de hachage |
| **complexité amortie** | Coût moyen sur n opérations — ex: O(1) amorti pour l'insertion tableau dynamique |
| **composante connexe** | Ensemble de nœuds reliés dans un graphe |
| **compression de chemin** | Optimisation Union-Find — aplatir vers la racine à chaque find |
| **decrease-key** | Modifier la priorité d'un élément dans un tas — non supporté par les implémentations standard |
| **deque** | Double-ended queue — insertions/suppressions O(1) des deux côtés |
| **facteur de charge** | n_éléments / capacité — déclenche le rehashing quand trop élevé |
| **FIFO** | First In First Out — file |
| **file (queue)** | Structure FIFO — enqueue en queue, dequeue en tête en O(1) |
| **file de priorité** | File où dequeue() retourne l'élément de priorité min (ou max) |
| **hashable** | Objet pouvant être clé de hash map — doit implémenter hash + égalité |
| **heap sort** | Tri par tas — O(n log n), en place, non stable |
| **heapify** | Construire un tas depuis un tableau en O(n) |
| **inorder** | Parcours ABR : gauche → racine → droite → valeurs triées |
| **lazy deletion** | Marquer un élément comme supprimé sans le retirer physiquement du tas |
| **LIFO** | Last In First Out — pile |
| **liste chaînée** | Nœuds liés par des pointeurs — insertion O(1) tête, accès O(n) |
| **liste doublement chaînée** | Liste chaînée avec pointeurs dans les deux sens |
| **LRU cache** | Least Recently Used — cache qui évince l'élément le moins récemment utilisé |
| **max-heap** | Tas où chaque parent ≥ ses enfants — racine = maximum |
| **min-heap** | Tas où chaque parent ≤ ses enfants — racine = minimum |
| **MST** | Minimum Spanning Tree — arbre couvrant minimal d'un graphe pondéré |
| **nœud AST** | Élément de l'arbre (Assign, BinOp, Call…) avec des enfants et des métadonnées (ligne, colonne) |
| **nœud sentinelle** | Nœud fictif en tête ou queue pour simplifier les opérations sur les bords |
| **parsing** | Analyse syntaxique — transformer une suite de tokens en AST |
| **patron transformateur** | Variante du visiteur qui retourne un nouveau nœud — permet de réécrire l'AST |
| **patron visiteur** | Design pattern pour parcourir un AST sans modifier sa structure |
| **pile (stack)** | Structure LIFO — push/pop au sommet en O(1) |
| **postorder** | Parcours : gauche → droite → racine |
| **preorder** | Parcours : racine → gauche → droite |
| **rehashing** | Redimensionner la table et réinsérer tous les éléments — O(n) ponctuel |
| **sift-down** | Descendre un nœud vers le bas du tas après extraction |
| **sift-up** | Remonter un nœud vers le haut du tas après insertion |
| **table de hachage** | Structure clé→valeur avec accès O(1) moyen via hash |
| **tas (heap)** | Arbre binaire presque complet respectant la propriété de tas |
| **trie** | Arbre de préfixes — partage les préfixes communs des chaînes |
| **union par rang** | Optimisation Union-Find — attacher le petit arbre sous le grand |
| **Union-Find (DSU)** | Structure pour ensembles disjoints avec find/union quasi-O(1) |
| **α (alpha)** | Fonction inverse d'Ackermann — complexité Union-Find optimisé ≈ O(1) |
