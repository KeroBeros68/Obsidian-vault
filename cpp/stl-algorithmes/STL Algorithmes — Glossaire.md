#cpp #stl #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **lambda** | Fonction anonyme définie sur place (`[capture](params) { corps }`), implémentée par le compilateur comme un foncteur. Voir [[STL Algorithmes 01 — Lambdas]]. |
| **liste de capture** | Partie `[...]` d'une lambda décidant quelles variables externes sont accessibles dans son corps, et comment (valeur ou référence). |
| **`mutable`** | Mot-clé retirant le `const` implicite d'une lambda, autorisant la modification de ses captures par valeur. Voir [[STL Algorithmes 02 — Lambdas avancées]]. |
| **init-capture** | Capture C++14 définissant une nouvelle variable membre de la lambda via une expression arbitraire (`[p = std::move(ptr)]`). |
| **lambda générique** | Lambda dont un ou plusieurs paramètres sont `auto`, générant un `operator()` sous forme de template. |
| **`std::function`** | Enveloppe à signature fixe pouvant stocker n'importe quel appelable (lambda, fonction, foncteur) de cette signature. Voir [[STL Algorithmes 03 — std::function]]. |
| **type erasure** | Technique masquant le type concret d'un objet derrière une interface uniforme — principe derrière `std::function`. |
| **prédicat** | Fonction/lambda retournant un `bool`, utilisée pour tester ou filtrer des éléments (`find_if`, `all_of`, `remove_if`...). |
| **comparateur** | Fonction/lambda à deux paramètres définissant un ordre entre éléments, utilisée par `std::sort` et apparentés. Voir [[STL Algorithmes 05 — Tri & comparateurs]]. |
| **ordre strict faible** | Propriété qu'un comparateur valide doit respecter : renvoyer `false` sur deux éléments égaux (jamais `<=`). |
| **tri stable** | Tri préservant l'ordre relatif des éléments considérés égaux par le comparateur (`std::stable_sort`). |
| **itérateur de sortie** | Itérateur destiné uniquement à l'écriture, utilisé comme destination par `std::copy`/`std::transform`. |
| **`std::back_inserter`** | Adaptateur transformant `push_back` en itérateur de sortie, pour remplir un conteneur initialement vide. Voir [[STL Algorithmes 06 — Transformation & erase-remove idiom]]. |
| **idiome erase-remove** | Pattern `conteneur.erase(std::remove(...), conteneur.end())` — seule façon de réellement supprimer des éléments après un `std::remove`, qui ne redimensionne jamais le conteneur lui-même. |
| **`std::erase`/`std::erase_if`** | Fonctions libres C++20 encapsulant directement l'idiome erase-remove pour les conteneurs standards. |
