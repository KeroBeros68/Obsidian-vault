#python #stdlib-pratique #pathlib #fichiers

## `Path` plutôt que des chaînes de caractères

Manipuler un chemin comme une simple chaîne (`"dossier" + "/" + "fichier.txt"`) oblige à gérer soi-même les séparateurs, qui diffèrent entre systèmes (`/` vs `\`). `pathlib.Path` représente un chemin comme un objet, avec ses propres opérations — déjà entrevu brièvement en [[Bases Python 06 — Modules & imports]], approfondi ici.

```python
from pathlib import Path

p = Path("dossier") / "sous-dossier" / "fichier.txt"
# PosixPath('dossier/sous-dossier/fichier.txt') sur Linux/macOS
# WindowsPath('dossier\\sous-dossier\\fichier.txt') sur Windows — même code, bon séparateur
```

L'opérateur `/` surchargé construit le chemin en respectant automatiquement le séparateur du système d'exécution.

## Composants d'un chemin

```python
p = Path("/home/alice/rapport.final.txt")

p.name       # "rapport.final.txt" — nom complet du fichier
p.stem       # "rapport.final"     — nom sans la dernière extension
p.suffix     # ".txt"              — dernière extension
p.suffixes   # [".final", ".txt"]  — toutes les extensions
p.parent     # Path("/home/alice") — dossier contenant le fichier
p.parts      # ("/", "home", "alice", "rapport.final.txt")
```

## Interroger le système de fichiers

```python
p = Path("data.txt")

p.exists()    # True/False
p.is_file()   # True si fichier régulier
p.is_dir()    # True si dossier
p.stat()      # métadonnées (taille, dates...) — p.stat().st_size
```

> [!tip] Vérifier avant d'agir, ou agir et gérer l'exception
> `p.exists()` renseigne avant coup, mais une condition de course reste possible entre la vérification et l'action (le fichier peut disparaître entre les deux). Pour une opération critique, le style EAFP (voir [[Bases Python 07 — Gestion d'erreurs]]) — tenter l'opération et capturer `FileNotFoundError` — reste plus robuste que vérifier puis agir.

## Lire et écrire sans passer par `open()`

```python
contenu = Path("data.txt").read_text(encoding="utf-8")
Path("sortie.txt").write_text("résultat\n", encoding="utf-8")

donnees = Path("image.png").read_bytes()
Path("copie.png").write_bytes(donnees)
```

Ces raccourcis ouvrent, lisent ou écrivent, puis ferment le fichier en un seul appel — pratiques pour un accès simple, sans intérêt dès qu'un traitement ligne par ligne est nécessaire (voir [[Stdlib Pratique 01 — Fichiers, lecture & écriture]], qui reste la bonne approche pour un gros fichier).

## Créer des dossiers et parcourir une arborescence

```python
Path("a/b/c").mkdir(parents=True, exist_ok=True)
# parents=True  : crée aussi les dossiers intermédiaires manquants
# exist_ok=True : ne lève pas d'erreur si le dossier existe déjà
```

```python
for element in Path(".").iterdir():
    print(element)                # contenu direct du dossier, pas récursif

for fichier in Path(".").glob("*.py"):
    print(fichier)                # tous les .py du dossier courant

for fichier in Path(".").rglob("*.py"):
    print(fichier)                # idem, récursivement dans les sous-dossiers
```

> [!warning] `mkdir()` sans `parents=True` échoue si le dossier parent n'existe pas
> ```python
> Path("a/b/c").mkdir()   # ❌ FileNotFoundError si "a/b" n'existe pas encore
> Path("a/b/c").mkdir(parents=True, exist_ok=True)   # ✅
> ```

## Chemins absolus et répertoires spéciaux

```python
Path("data.txt").resolve()   # chemin absolu, symlinks résolus
Path.cwd()                    # répertoire de travail courant
Path.home()                   # dossier personnel de l'utilisateur
```

## Prérequis & suite

- [[Stdlib Pratique — Index des fiches]] ← retour à l'index du module
- [[Stdlib Pratique 01 — Fichiers, lecture & écriture]] ← fiche précédente du module : `open()` et le traitement ligne par ligne
- [[Bases Python 06 — Modules & imports]] ← prérequis : premier aperçu de `pathlib` au sein des modules standard courants
- [[Stdlib Pratique 03 — JSON, sérialisation & désérialisation]] ← suite

Sources : [Manipuler des chemins avec pathlib — Stéphane Robert](https://www.stephane-robert.info/docs/developper/programmation/python/pathlib/)
