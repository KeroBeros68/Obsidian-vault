#python #pydantic #glossaire #référence

|Terme|Définition|
|---|---|
|**AfterValidator**|Validateur appliqué après la coercition de type|
|**alias**|Nom alternatif d'un champ pour la (dé)sérialisation|
|**alias_generator**|Fonction auto-appliquée à tous les champs|
|**AliasChoices**|Alias qui accepte plusieurs noms alternatifs en entrée|
|**AliasPath**|Alias qui extrait une valeur depuis un chemin imbriqué|
|**BaseModel**|Classe de base — à hériter pour créer un modèle validé|
|**BaseSettings**|Sous-classe pour lire la config depuis l'environnement|
|**BeforeValidator**|Validateur appliqué avant la coercition de type|
|**coercition**|Conversion automatique de type : `"30"` → `30`|
|**computed_field**|Champ calculé inclus dans model_dump()|
|**ConfigDict**|Objet de configuration du comportement d'un modèle (v2)|
|**Discriminated Union**|Union différenciée par un champ commun|
|**extra**|Comportement pour les champs inconnus : ignore / allow / forbid|
|**Field()**|Ajoute contraintes et métadonnées à un champ|
|**field_serializer**|Sérialisation personnalisée d'un champ|
|**field_validator**|Validation personnalisée sur un champ|
|**from_attributes**|Crée depuis un objet ORM (attributs Python)|
|**frozen**|Rend l'objet immuable et hashable|
|**Literal**|Type restreignant à des valeurs fixes|
|**lru_cache**|Mise en cache des settings — charger une seule fois|
|**model_config**|Attribut de classe qui reçoit le ConfigDict|
|**model_construct()**|Crée SANS validation (données de confiance uniquement)|
|**model_copy()**|Copie avec modifications|
|**model_dump()**|Exporte en dict Python|
|**model_dump_json()**|Exporte en JSON string|
|**model_extra**|Champs non déclarés si extra="allow"|
|**model_fields_set**|Champs explicitement fournis à la création|
|**model_serializer**|Sérialisation personnalisée du modèle entier|
|**model_validate()**|Crée depuis un dict Python|
|**model_validate_json()**|Crée depuis une JSON string|
|**model_validator**|Validation du modèle entier (règles multi-champs)|
|**populate_by_name**|Accepte nom Python ET alias en entrée|
|**RootModel**|Modèle à valeur unique, sans champs nommés|
|**serialization_alias**|Alias utilisé uniquement en sortie|
|**strict**|Mode sans coercition — types exacts requis|
|**TypeAdapter**|Valide n'importe quel type Python sans créer de BaseModel|
|**validate_assignment**|Valide à chaque réassignation d'attribut|
|**validation_alias**|Alias utilisé uniquement en entrée|
|**ValidationError**|Exception levée quand les données ne respectent pas le schéma|
