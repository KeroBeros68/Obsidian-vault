#python #fastapi #pydantic #requêtes #réponses

## D'où vient chaque paramètre

FastAPI déduit la source d'un paramètre de sa déclaration, sans configuration :

| Déclaration | Source |
|---|---|
| Nom présent dans le chemin (`{serveur_id}`) | Chemin |
| Type simple (`int`, `str`, `bool`…) absent du chemin | Query string |
| Modèle Pydantic (`BaseModel`) | Corps JSON de la requête |

```python
from pydantic import BaseModel

class ServeurMaj(BaseModel):
    ip: str | None = None
    env: str | None = None

@app.put("/serveurs/{serveur_id}")
def maj_serveur(serveur_id: int, maj: ServeurMaj, notifier: bool = False):
    #            ↑ chemin         ↑ corps JSON    ↑ query string
    donnees = maj.model_dump(exclude_unset=True)   # seulement les champs envoyés
    ...
```

`exclude_unset=True` distingue un champ **absent** d'un champ envoyé à `null` : c'est ce qui permet une mise à jour partielle (voir [[Pydantic 05 — Sérialisation & désérialisation]]).

> [!warning] Pas de corps sur un GET
> La spécification HTTP ne définit pas le sens d'un corps sur une requête GET, et beaucoup de proxys ou de clients l'ignorent. Pour des critères de recherche, utiliser la query string.

## Le code de statut

`status_code` est un argument du **décorateur**, pas de la fonction. Les constantes de `fastapi.status` évitent les nombres magiques :

```python
from fastapi import status

@app.post("/serveurs", status_code=status.HTTP_201_CREATED)
def creer_serveur(serveur: Serveur) -> Serveur: ...

@app.delete("/serveurs/{serveur_id}", status_code=status.HTTP_204_NO_CONTENT)
def supprimer(serveur_id: int) -> None: ...
```

| Code | Usage typique |
|---|---|
| 200 OK | Lecture, mise à jour (défaut) |
| 201 Created | Création d'une ressource |
| 204 No Content | Suppression, sans corps de réponse |

## Le modèle de réponse

Le type de retour déclare la forme de la réponse. FastAPI s'en sert pour trois choses : **valider** la sortie, la **filtrer** et la **documenter**.

```python
@app.get("/serveurs/{serveur_id}")
def lire_serveur(serveur_id: int) -> Serveur:      # forme moderne : annotation de retour
    ...

@app.get("/serveurs/{serveur_id}", response_model=Serveur)   # forme équivalente
def lire_serveur(serveur_id: int):
    ...
```

Si les deux sont présents, `response_model` l'emporte. `response_model=None` désactive le mécanisme (utile pour renvoyer une `Response` brute).

> [!warning] Une sortie invalide est une erreur serveur
> Si la fonction renvoie un objet qui ne respecte pas le modèle de réponse, FastAPI ne répond pas 422 mais **500** : c'est un bug côté serveur, pas une erreur du client.

## Filtrer la sortie : modèles d'entrée et de sortie séparés

L'usage clé du modèle de réponse : ne jamais renvoyer un champ sensible par accident.

```python
class UtilisateurBase(BaseModel):
    username: str
    email: str

class UtilisateurEntree(UtilisateurBase):
    password: str

class UtilisateurSortie(UtilisateurBase):
    id: int

@app.post("/utilisateurs", status_code=201)
def creer(u: UtilisateurEntree) -> UtilisateurSortie:
    enregistre = db.inserer(u)          # contient password haché, id, etc.
    return enregistre                   # FastAPI ne garde que username, email, id
```

Le filtrage suit le **type déclaré**, pas l'objet réellement renvoyé : un objet plus riche est réduit aux champs du modèle de sortie. Le motif complet Entrée / Sortie / Mise à jour et les options `response_model_exclude*` sont détaillés dans [[Pydantic 16 — Pydantic + FastAPI]].

> [!tip] Renvoyer un objet ORM
> Pour renvoyer directement un objet SQLAlchemy plutôt qu'un dict, le modèle de sortie doit avoir `model_config = ConfigDict(from_attributes=True)` (voir [[Pydantic 14 — Pydantic + SQLAlchemy ORM]]).

## Prérequis & suite

- [[FastAPI — Index des fiches]] ← retour à l'index du module
- [[FastAPI 02 — Paramètres de chemin & de requête]] ← fiche précédente du module
- [[Pydantic 16 — Pydantic + FastAPI]] ← complément : motif Entrée/Sortie/Mise à jour, options de `response_model`
- [[FastAPI 04 — Erreurs & codes HTTP]] ← suite

Sources : [FastAPI — Request Body](https://fastapi.tiangolo.com/tutorial/body/) · [Response Model](https://fastapi.tiangolo.com/tutorial/response-model/) · [Response Status Code](https://fastapi.tiangolo.com/tutorial/response-status-code/)
