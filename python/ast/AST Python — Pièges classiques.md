#python #ast #pièges #erreurs #debugging

## 🪤 Piège 1 — Oublier `self.generic_visit(node)` dans un `NodeVisitor`

```python
class FunctionLister(ast.NodeVisitor):
    def visit_FunctionDef(self, node):
        print(node.name)
        # ❌ pas de generic_visit — les fonctions imbriquées ne sont jamais visitées

class FunctionLister(ast.NodeVisitor):
    def visit_FunctionDef(self, node):
        print(node.name)
        self.generic_visit(node)   # ✅ continue la descente dans les enfants
```

> [!warning] Symptôme
> Seuls les nœuds de premier niveau du type visité sont traités — une fonction définie à l'intérieur d'une autre fonction, ou une méthode dans une classe, n'apparaît jamais dans les résultats, sans aucune erreur ni avertissement.

---

## 🪤 Piège 2 — Oublier `ast.fix_missing_locations()` après une transformation

```python
class DoubleConstants(ast.NodeTransformer):
    def visit_Constant(self, node):
        return ast.Constant(value=node.value * 2)

tree = DoubleConstants().visit(ast.parse("x = 3"))
compile(tree, "<string>", "exec")   # ❌ ValueError: required field "lineno" missing

ast.fix_missing_locations(tree)      # ✅ avant tout compile()
compile(tree, "<string>", "exec")
```

Un nœud créé à la main (`ast.Constant(...)`) n'a pas de `lineno`/`col_offset` — `compile()` les exige sur tous les nœuds. `fix_missing_locations` les copie depuis le nœud parent, à appeler systématiquement après toute transformation créant de nouveaux nœuds.

---

## 🪤 Piège 3 — Oublier de retourner le nœud dans un `NodeTransformer`

```python
class RemoveComments(ast.NodeTransformer):
    def visit_Expr(self, node):
        if isinstance(node.value, ast.Constant):
            pass   # ❌ ne retourne rien → None implicite → le nœud est supprimé, pas ignoré

class RemoveComments(ast.NodeTransformer):
    def visit_Expr(self, node):
        if isinstance(node.value, ast.Constant):
            return node   # ✅ renvoyer le nœud inchangé pour le conserver
        return node
```

Dans un `NodeTransformer`, chaque `visit_*` doit retourner explicitement : le nœud (inchangé ou modifié) pour le garder, un nœud de remplacement, une liste de nœuds, ou `None` pour le supprimer. Oublier le `return` revient silencieusement à supprimer le nœud — `None` est la valeur de retour par défaut d'une fonction Python sans `return` explicite.

---

## 🪤 Piège 4 — Confondre le rôle de `NodeVisitor` et `NodeTransformer`

```python
class Logger(ast.NodeVisitor):           # ❌ NodeVisitor : visite seule, ne modifie jamais l'arbre
    def visit_Constant(self, node):
        return ast.Constant(value=0)      # la valeur de retour est ignorée, l'arbre original reste intact
```

`NodeVisitor.visit()` ignore toute valeur de retour des méthodes `visit_*` — seul `NodeTransformer.visit()` reconstruit l'arbre à partir de ces valeurs de retour. Utiliser `NodeVisitor` en espérant modifier l'arbre ne lève aucune erreur, mais ne change rien : l'arbre retourné par `ast.parse` reste identique.

---

## 🪤 Piège 5 — Attendre d'`ast.unparse()` une reconstruction identique à la source

```python
source = "x  =  1 +  2   # commentaire"
tree = ast.parse(source)
ast.unparse(tree)   # "x = 1 + 2" — espacement normalisé, commentaire perdu
```

L'AST ne conserve ni l'espacement original ni les commentaires (absents de la grammaire du langage) — `ast.unparse()` produit une représentation valide et équivalente, jamais une copie exacte caractère pour caractère de la source d'origine. Un outil qui doit préserver la mise en forme (un formatter non destructif) a besoin d'une bibliothèque dédiée (`libcst`), pas du module `ast` standard.

---

## Récapitulatif rapide

| Piège | Solution |
|-------|----------|
| `generic_visit` oublié | Toujours l'appeler en fin de méthode `visit_*`, sauf si la descente doit s'arrêter volontairement |
| `fix_missing_locations` oublié | L'appeler systématiquement avant tout `compile()` sur un arbre transformé |
| `return` oublié dans un `NodeTransformer` | Retourner explicitement le nœud, même inchangé, pour ne pas le supprimer |
| `NodeVisitor` utilisé pour modifier l'arbre | Utiliser `NodeTransformer`, seul à reconstruire l'arbre depuis les valeurs de retour |
| `unparse()` attendu identique à la source | Accepter la normalisation ; utiliser `libcst` si la mise en forme originale doit être préservée |
