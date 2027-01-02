#python #sqlalchemy #glossaire #référence

| Terme | Définition |
|-------|-----------|
| **Alembic** | Outil de migrations de schéma pour SQLAlchemy : scripts versionnés `upgrade`/`downgrade`, autogénération à partir des modèles. Voir [[SQLAlchemy 08 — Migrations avec Alembic]]. |
| **AsyncSession** | Version asynchrone de la `Session` : ses méthodes qui parlent à la base s'attendent avec `await`. Une par tâche concurrente. |
| **autoflush** | Comportement par défaut de la session : flush automatique avant chaque requête, pour que la requête voie les objets ajoutés juste avant. |
| **back_populates** | Argument de `relationship()` qui relie les deux côtés d'une relation bidirectionnelle : modifier l'un met l'autre à jour en mémoire. |
| **Cascade** | Règle qui propage une opération de session (ajout, suppression…) d'un objet parent vers ses objets liés. `all, delete-orphan` supprime aussi les enfants retirés de la collection. |
| **Core** | Couche basse de SQLAlchemy : tables (`Table`), expressions SQL, connexions. L'ORM est construit au-dessus. |
| **DeclarativeBase** | Classe de base des modèles en style 2.0 ; toutes ses sous-classes sont enregistrées dans `Base.metadata`. |
| **DetachedInstanceError** | Erreur levée quand on charge un attribut expiré ou une relation paresseuse sur un objet dont la session est fermée. |
| **Engine** | Point d'accès à une base : URL de connexion, dialecte, pool de connexions. Créé une fois par application. |
| **expire_on_commit** | Réglage de la session (vrai par défaut) : après un commit, les attributs des objets sont relus en base au prochain accès. |
| **Flush** | Envoi des `INSERT`/`UPDATE`/`DELETE` en attente dans la transaction en cours, sans la valider. |
| **Identity map** | Registre de la session qui garantit un seul objet Python par clé primaire : deux requêtes sur la même ligne renvoient le même objet. |
| **joinedload** | Option de chargement qui ramène une relation par un `LEFT OUTER JOIN` dans la même requête ; adaptée aux relations plusieurs-à-un. |
| **Lazy loading** | Chargement paresseux : la relation n'est lue qu'au premier accès à l'attribut, par une requête séparée. Stratégie par défaut (`lazy="select"`). |
| **Mapped** | Annotation `Mapped[T]` qui déclare un attribut mappé et son type ; `None` dans `T` rend la colonne nullable. |
| **mapped_column** | Fonction qui précise une colonne mappée : clé primaire, longueur, index, valeur par défaut, clé étrangère. |
| **Migration** | Script versionné qui fait passer le schéma d'une version à la suivante et sait revenir en arrière. |
| **MissingGreenlet** | Erreur de SQLAlchemy asynchrone quand une requête implicite (chargement paresseux, attribut expiré) est tentée sans `await`. |
| **N+1** | Anti-motif : une requête pour une liste de N objets, puis une requête par objet pour une relation. Se corrige par `selectinload` ou `joinedload`. |
| **ORM** | *Object-Relational Mapper* : fait correspondre classes et tables, objets et lignes, attributs et colonnes. |
| **passive_deletes** | Argument de `relationship()` qui laisse la base supprimer les enfants (`ON DELETE CASCADE`) au lieu de les charger pour les supprimer un par un. |
| **raiseload** | Option (ou `lazy="raise"`) qui fait échouer tout chargement paresseux ; sert à détecter les N+1. |
| **relationship** | Attribut Python (pas une colonne) qui donne accès aux objets liés par une clé étrangère. |
| **render_as_batch** | Option d'Alembic qui génère des blocs `batch_alter_table` recréant la table ; indispensable avec SQLite. |
| **selectinload** | Option de chargement qui ramène une collection par une seconde requête `WHERE ... IN (...)` ; stratégie conseillée pour les collections. |
| **Session** | Unité de travail de l'ORM : suit les objets, fait les flush, valide ou annule la transaction. Une par requête ou tâche. |
| **sessionmaker** | Fabrique de sessions préconfigurées (engine, `expire_on_commit`…) ; sa variante asynchrone est `async_sessionmaker`. |
| **Table d'association** | Table qui ne contient que deux clés étrangères et réalise une relation plusieurs-à-plusieurs ; passée à `relationship(secondary=...)`. |
