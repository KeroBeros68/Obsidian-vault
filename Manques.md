#manques #todo #prérequis

# Manques du vault — par priorité

Modules absents référencés dans des fiches existantes ou représentant une continuation naturelle des parcours couverts. Classés par impact sur la navigation et la compréhension.

**État du vault au 2026-12-01 :** 889 notes — Python (125 fiches), IA (139), DevOps (102), BDD (88), C++ (70), ML (4 fiches, nouveau domaine), Algo (40), C (48), Math (16), Linux (5), Regex (3)

> [!info] Mise à jour majeure
> Le vault a beaucoup grossi depuis le dernier état des lieux (2026-07-02, 357 fiches) : domaine `cpp/` créé et achevé (70 fiches, 10 modules dont [[STL Conteneurs 08 — Combiner des hachages (hash_combine)]] ajoutée après coup), domaine `linux/` démarré, domaine `bdd/` créé de toutes pièces, `devops/` étendu (documentation, transfert-fichiers, serveurs web), `ia/` fortement enrichi (LiteLLM, Ollama, PydanticAI, Qdrant, MCP, DSPy, constrained decoding...). Ce fichier a été entièrement revérifié par scan des liens morts et des mentions `[[Manques]]` réelles plutôt que remis à jour à la main.
>
> **Depuis la dernière mise à jour (2026-09-24) :** nouveau module [[Sockets — Index des fiches]] dans `c/` (10 fiches — socket(), TCP/UDP, IPv6, select/poll/epoll, non bloquant) ; nouveau domaine `algo/bruit-procedural/` ([[Bruit Procédural 01 — Perlin Noise]]) ; ajout de [[STL Conteneurs 08 — Combiner des hachages (hash_combine)]] ; fiche [[Probabilites 10 — Mise à l'échelle (min-max & standardisation)]] ; fiche [[Concurrence C++ 07 — Signaux & std::signal]] ; nouveau module [[Environnements — Index des fiches]] dans `python/` (Conda, Jupyter — 3 fiches, point de départ du futur domaine `ml/`). Aucun nouveau lien mort introduit par ces ajouts (vérifié par re-scan).
>
> **2026-12-16 (suite à l'audit des repos publics GitHub de l'utilisateur) :** nouveau module [[Équations polynomiales — Index des fiches]] dans `math/` (2 fiches — forme réduite/degré, discriminant & racines, motivé par `42-ComputorV1`) ; nouveau module [[Réseau C++ — Index des fiches]] dans `cpp/` (2 fiches — RAII appliqué aux sockets, exceptions vs codes d'erreur, motivé par `42-TAP`) ; fiche [[Supervisé 02 — Régression logistique]] dans `ml/supervise/` (motivée par `42-DSLR`).
>
> **2026-12-22/23 :** nouveau domaine `blockchain/` créé et achevé (motivé par `42-Tokenizer` — token ERC-20 + multisig sur Ethereum Sepolia) — 5 modules, 24 fiches : [[Blockchain Fondamentaux — Index des fiches]], [[Solidity — Index des fiches]], [[ERC-20 & OpenZeppelin — Index des fiches]], [[Multisig & Sécurité — Index des fiches]], [[Hardhat — Index des fiches]]. Le pattern proxy/upgradeable reste volontairement hors périmètre (voir P4).
>
> **2026-12-26 (suite au traitement du fichier `lien`) :** fiche [[Bases Python 11 — Gestionnaires de contexte (context managers)]] ajoutée dans `python/bases` (seul manque réel sur 19 liens vérifiés) ; nouveau module [[Stdlib Pratique — Index des fiches]] dans `python/` (5 fiches — fichiers, pathlib, JSON, YAML, logging) ; fiche [[Bases Python 12 — Pattern matching (match-case)]] ajoutée dans `python/bases`. `requests` et `jinja` (bibliothèques tierces) volontairement laissés de côté, voir P4.

---

## Priorité 2 — Liens morts actifs

Wikilinks qui pointent vers une note inexistante, présents dans au moins une fiche réelle (hors template et exemples de code).

### FastAPI
- **Liens morts dans :** Docker — Index (`[[Docker — Index des fiches]]`) ; Pydantic — Index ; Typing — Annotations de type — Index des fiches
- **Mentions via `[[Manques]]` dans :** asyncio — Index ; Déco — Index ; Secrets — Index (devops)
- **Contenu attendu :** routing ASGI, path/query params, request body (Pydantic), réponses typées, middleware, dépendances (`Depends`), authentification JWT, `HTTPException`, background tasks, lifespan
- **Parcours :** Typing → Pydantic → asyncio → **FastAPI** → SQLAlchemy → Secrets (intégration dans une app déployée)

### SQLAlchemy
- **Lien mort dans :** Pydantic — Index (`[[SQLAlchemy — Index des fiches]]`)
- **Mentions via `[[Manques]]` dans :** SQL — Index (bdd) ; BDD — Home
- **Contenu attendu :** modèles ORM (`DeclarativeBase`), sessions (`Session`, `AsyncSession`), requêtes (`select`, `where`, `join`), relations (`relationship`), migrations Alembic, intégration async
- **Parcours :** Bases Python → OOP → **SQLAlchemy** → Pydantic 14 (déjà couvre Pydantic+SQLAlchemy en aperçu) → FastAPI
- **Note :** [[Pydantic 14 — Pydantic + SQLAlchemy ORM]] couvre déjà l'intégration cross-outil — seul le module SQLAlchemy autonome (ORM pur) manque encore.

### Domaine Linux — modules hors Operations
- **Liens morts dans :** [[Linux — Home]] uniquement (21 liens : toutes les sous-catégories du domaine sauf Operations, qui est terminé)
- **Contexte :** [[Linux — Home]] présente une feuille de route complète en 5 sous-catégories (Fondamentaux, Exploitation, Maintenance, Sécurité, Dépannage) — seule **Opérations & SRE** (`linux/operations/`, 5 fiches + glossaire) est rédigée. Les 21 autres index de module listés (Découverte & Arborescence, Fichiers & Texte, Utilisateurs/Droits/Processus, Paquets & Réseau, Édition & Texte avancé, Transfert & Archivage, SSH, Processus & Sessions avancées, Observabilité, Gestion de paquets multi-distro, Systemd, Santé système, Stockage & Systèmes de fichiers, Journaux & Rotation, Réseau & Accès, Audit & Conformité, Durcissement Comptes & Privilèges, Permissions avancées & ACL, Firewall, Noyau & Démarrage sécurisé, Sécuriser les services, Audit système auditd, SELinux & AppArmor, Méthodologie de dépannage) restent des liens morts volontaires.
- **Parcours :** voir directement [[Linux — Home]] pour le détail complet du plan et l'ordre recommandé.

### stdatomic C11
- **Lien mort dans :** Posix — Index (`[[stdatomic — Index des fiches]]`)
- **Mention via `[[Manques]]` dans :** — (plus mentionné dans Pthread — Index actuellement)
- **Contenu attendu :** `_Atomic`, opérations atomiques (`atomic_fetch_add`, `atomic_compare_exchange_strong`), memory ordering (`seq_cst`, `relaxed`, `acquire/release`), CAS, lock-free data structures
- **Parcours :** Pthread → **stdatomic** → Kernel Linux
- **Note :** le domaine `cpp/concurrence/` couvre déjà `std::atomic` côté C++ ([[Concurrence C++ 04 — std::atomic]]) — l'équivalent C reste non couvert.

### Kernel Linux — Synchronisation
- **Lien mort dans :** Posix — Index (`[[Kernel Linux — Synchronisation]]`)
- **Contenu attendu :** `futex`, `clone(2)`, `io_uring`, namespaces, cgroups, appels système bas niveau — niveau programmation kernel/système
- **Parcours :** Posix → Pthread → stdatomic → **Kernel Linux**
- **Note :** `epoll` est désormais couvert côté sockets dans [[Sockets 09 — poll & epoll]] — ne pas dupliquer, seul un éventuel approfondissement bas niveau (au-delà de l'API epoll standard) resterait à couvrir ici.

---

## Priorité 3 — Continuations logiques, réclamées par plusieurs fiches

Pas de lien mort littéral, mais mentionnées via `[[Manques]]` dans plusieurs fiches indépendantes — signal fort d'un vrai manque ressenti à l'usage.

### Kubernetes
- **Mentionné via `[[Manques]]` dans (7) :** DevOps — Home ; Docker — Index ; Secrets — Index ; Secrets 03 — Docker secrets & Compose ; Conteneurs — OCI ; Conteneurs — Moteurs ; Conteneurs — Généralités
- **Contenu attendu :** pods, services, deployments, ConfigMap/Secret, PersistentVolume, Ingress, Helm, kubectl, namespaces, HorizontalPodAutoscaler
- **Parcours :** Docker → **Kubernetes**

### smolagents & OpenAI Agents SDK
- **Mentionné via `[[Manques]]` dans (4) :** Agents — Index ; Agents 07 — LangChain et LangGraph (tableau panorama) ; Agents 10 — Sandboxing (×2, sandboxing smolagents cité en détail sans être couvert) ; MCP 06 — MCP et agents IA
- **Contenu attendu :** smolagents — agent qui écrit du code Python exécutable plutôt que du JSON, `CodeAgent`, sandboxing (`executor_type` docker/e2b/modal) ; OpenAI Agents SDK — SDK officiel OpenAI
- **Parcours :** Agents 01-10 → PydanticAI → **smolagents / OpenAI Agents SDK**

### CI/CD (Pipelines DevOps)
- **Mentionné via `[[Manques]]` dans (2) :** DevOps — Home ; Secrets — Index
- **Contenu attendu :** GitHub Actions, GitLab CI, pipeline (build → test → push → deploy), cache de build, déclencheurs, artefacts, secrets CI
- **Parcours :** Docker → Secrets 05 (déjà couvre les secrets EN CI/CD) → **CI/CD** → Kubernetes

### phpMyAdmin, pgAdmin, DBeaver
- **Mentionné via `[[Manques]]` dans (3) :** BDD — Home ; Adminer — Index ; Adminer 06 — Adminer vs phpMyAdmin
- **Contexte :** Adminer est couvert en détail (6 fiches) et comparé aux trois autres, jamais développés
- **Parcours :** Adminer → **phpMyAdmin / pgAdmin / DBeaver**

### vsftpd & ProFTPD
- **Mentionné via `[[Manques]]` dans (3) :** DevOps — Home ; FTP — Index ; Pure-FTPd — Index
- **Contexte :** Pure-FTPd est l'implémentation FTP couverte ; ce sont les deux autres serveurs FTP majeurs cités comme alternatives
- **Parcours :** FTP (généralités) → Pure-FTPd → **vsftpd / ProFTPD**

### PostgreSQL
- **Mentionné via `[[Manques]]` dans (2) :** BDD — Home ; SQLite — Index
- **Contexte :** SQLite est couvert, PostgreSQL cité comme alternative de migration par la source
- **Parcours :** SQLite → **PostgreSQL** → SQLAlchemy

### MongoDB
- **Mentionné via `[[Manques]]` dans :** BDD — Home
- **Contenu attendu :** base NoSQL orientée documents — aucune base non-relationnelle couverte pour l'instant dans `bdd/`
- **Parcours :** BDD relationnelles → **MongoDB** (NoSQL)

### Letta (MemGPT)
- **Mentionné via `[[Manques]]` dans :** Agents 04 — Mémoire et état
- **Contexte :** Mem0 couvert en profondeur (config, `add`/`search`, persistance Qdrant) ; Letta va plus loin (framework d'agents construit autour de la mémoire, gestion hiérarchique façon OS)
- **Parcours :** Agents 04 (Mem0) → **Letta**

### Chainlit
- **Mentionné via `[[Manques]]` dans :** Agents — Index
- **Contenu attendu :** interface de chat Python pour exposer un agent, séparation logique/interface, authentification, streaming
- **Parcours :** Agents 01-10 → **Chainlit**

### Flux dans les réseaux
- **Mentionné via `[[Manques]]` dans :** Graphes — Index
- **Contenu attendu :** flot maximum, coupe minimale, Ford-Fulkerson, Edmonds-Karp, Dinic, matching bipartite
- **Parcours :** Graphes → **Flux dans les réseaux**

### MySQL — Sécurisation avancée & sauvegarde/restauration complète
- **Mentionné via `[[Manques]]` dans (3) :** MySQL 10 — Prise en main CLI ; MySQL 11 — Configuration ; MySQL — Pièges classiques (toutes citent un « guide Sécurisation » non existant)
- **Contenu attendu :** TLS, rôles, moindre privilège, `mysqldump` avancé, `mysqlsh`, PITR via binlog — dimensionnement fin (buffer pool, connexions, slow query log) déjà partiellement couvert par MySQL 11
- **Parcours :** MySQL 10-20 → **Sécurisation & Sauvegarde avancées**

### Domaine `ml/` — suite (non supervisé, deep learning, classification avancée)
- **Contexte :** les 7 pages identifiées dans `lien` (cours MLOps de stephane-robert.info) sont désormais toutes traitées — [[Environnements — Index des fiches]] (`python/`), [[ML Fondamentaux — Index des fiches]] et [[Supervisé — Index des fiches]] (`ml/`). [[Supervisé 02 — Régression logistique]] ajoutée après coup (2026-12), motivée par le repo `42-DSLR` de l'utilisateur. Les suites ci-dessous sont les continuations naturelles, pas encore sourcées.
- **Mentionné via `[[Manques]]` dans :** Supervisé — Index des fiches ; ML — Home
- **Contenu attendu :**
  - `ml/supervise/` : k-NN, arbres/forêts aléatoires, métriques précision/rappel/F1 détaillées — la régression logistique (classification binaire de base) est désormais couverte
  - `ml/non-supervise/` : clustering (k-means, méthode du coude, coefficient de silhouette) — pages de la source pas encore publiées au 2026-10-17
  - `ml/deep-learning/` : réseaux de neurones, PyTorch — idem, modules optionnels pas encore publiés
- **Parcours :** [[Supervisé — Index des fiches]] → **k-NN / arbres** → **ml/non-supervise** → **ml/deep-learning**
- **Note :** `ml/supervise/` n'a toujours pas de `Pièges classiques` — dette de migration connue, pas de rattrapage planifié (voir `_template_categorie.md`).

---

## Priorité 4 — Mentions ponctuelles

Guides annoncés par une source mais non couverts, cités dans une seule fiche — utiles mais non bloquants.

| Module | Mentionné dans | Contenu attendu |
|---|---|---|
| **LlamaIndex** | Cité comparativement dans 15+ fiches `ia/rag`, `ia/langchain`, `ia/agents`, `ia/llmops` — jamais flaggé comme manque actif | Second framework RAG/agents, `VectorStoreIndex`, `QueryEngine`, orienté données |
| **LiteLLM — suite avancée** | LiteLLM — Index ; LiteLLM 05 | Appels asynchrones, embeddings, routeur de production (fallbacks, caching, monitoring) |
| **Ollama — intégration Python & dépannage** | Ollama — Index ; Ollama 05 | API REST/SDK, sorties structurées, tool calling, vision, comparatif backends (llama.cpp, vLLM, TGI) |
| **RAG — Trafilatura & nettoyage texte** | RAG — Index | Extraction de contenu web en amont de l'indexation |
| **Podman & containerd** | Conteneurs — Moteurs | Moteurs alternatifs à Docker, comparés mais non détaillés |
| **Supply chain sécurité images Docker** | Conteneurs — OCI | Scan de vulnérabilités, SBOM, signatures d'images |
| **`datetime` en Python** | Bases Python 10 | Création, arithmétique, fuseaux horaires |
| **Makefile & build C** | Bash — Index (devops) | Règles, variables (`CC`/`CFLAGS`), phony targets, `.a`/`.so` |
| **Programmation dynamique** | Home.md (parcours transversal, pas de lien mort actif) | Mémoïsation, bottom-up, sac à dos, LCS, edit distance |
| **I/O fichiers en C (`FILE*`)** | Aucune mention active actuellement | `fopen`/`fclose`, `fread`/`fwrite`, `FILE*` vs `int fd` |
| **Calcul différentiel** | Aucune mention active actuellement | Dérivées, gradient, jacobien — prérequis `ml/deep-learning` |
| **Simplex / Value / Worley noise** | Bruit Procédural — Index | Alternatives au bruit de Perlin, citées en aperçu dans [[Bruit Procédural 01 — Perlin Noise]] |
| **Équations polynomiales — degré ≥ 3** | Équations polynomiales — Index ; Équations polynomiales 02 | Résolution par factorisation (racine évidente, division polynomiale), motivée par le bonus du repo `42-ComputorV1` |
| **Nombres complexes — arithmétique générale** | Équations polynomiales — Index ; Équations polynomiales 02 | Forme algébrique/trigonométrique, module/argument, opérations — ici seule la racine carrée d'un négatif est introduite, pas l'arithmétique complexe complète |
| **Pattern proxy / contrat upgradeable** | Multisig & Sécurité — Index ; Multisig & Sécurité 04 | Proxies UUPS/Transparent, séparation adresse publique/implémentation, pièges de collision de slots de storage — volontairement hors périmètre du module `blockchain/multisig-securite` |
| **`requests` (bibliothèque Python)** | Stdlib Pratique — Index | `get`/`post`, `Response`, sessions, exceptions — tierce partie, volontairement hors périmètre de `python/stdlib-pratique` |
| **Jinja (templating)** | Stdlib Pratique — Index | Syntaxe `{{ }}`/`{% %}`, héritage de templates, filtres — tierce partie, aucune mention ailleurs dans le vault |

---

## Récapitulatif

| Module | Priorité | Signal |
|---|---|---|
| FastAPI | 🟠 P2 | 3 liens morts + 3 mentions |
| SQLAlchemy | 🟠 P2 | 1 lien mort + 2 mentions |
| Domaine Linux (hors Operations) | 🟠 P2 | 21 liens morts (Linux — Home) |
| stdatomic C11 | 🟠 P2 | 1 lien mort |
| Kernel Linux — Synchronisation | 🟠 P2 | 1 lien mort |
| Kubernetes | 🟡 P3 | 7 mentions |
| smolagents / OpenAI Agents SDK | 🟡 P3 | 4 mentions |
| CI/CD | 🟡 P3 | 2 mentions |
| phpMyAdmin / pgAdmin / DBeaver | 🟡 P3 | 3 mentions |
| vsftpd / ProFTPD | 🟡 P3 | 3 mentions |
| PostgreSQL | 🟡 P3 | 2 mentions |
| MongoDB | 🟡 P3 | 1 mention |
| Letta (MemGPT) | 🟡 P3 | 1 mention |
| Chainlit | 🟡 P3 | 1 mention |
| Flux dans les réseaux | 🟡 P3 | 1 mention |
| MySQL sécurisation & sauvegarde avancées | 🟡 P3 | 3 mentions (« guide Sécurisation ») |
| Domaine `ml/` — non supervisé, deep learning, classification avancée | 🟡 P3 | 2 mentions (Supervisé — Index, ML — Home) |
| LlamaIndex | 🔵 P4 | Cité 15+ fois, jamais flaggé comme manque |
| LiteLLM suite avancée | 🔵 P4 | 2 mentions |
| Ollama intégration Python | 🔵 P4 | 2 mentions |
| RAG — Trafilatura | 🔵 P4 | 1 mention |
| Podman & containerd | 🔵 P4 | 1 mention |
| Supply chain sécurité Docker | 🔵 P4 | 1 mention |
| `datetime` Python | 🔵 P4 | 1 mention |
| Makefile & build C | 🔵 P4 | 1 mention |
| Programmation dynamique | 🔵 P4 | Parcours Home.md uniquement |
| I/O fichiers en C | 🔵 P4 | Aucune mention active |
| Calcul différentiel | 🔵 P4 | Aucune mention active |
| Simplex / Value / Worley noise | 🔵 P4 | Cités en aperçu dans Bruit Procédural 01 |
| Équations polynomiales — degré ≥ 3 | 🔵 P4 | 2 mentions (Équations polynomiales — Index, fiche 02) |
| Nombres complexes — arithmétique générale | 🔵 P4 | 2 mentions (Équations polynomiales — Index, fiche 02) |
| Pattern proxy / contrat upgradeable | 🔵 P4 | 2 mentions (Multisig & Sécurité — Index, fiche 04) |
| `requests` (bibliothèque Python) | 🔵 P4 | 1 mention (Stdlib Pratique — Index) |
| Jinja (templating) | 🔵 P4 | 1 mention (Stdlib Pratique — Index) |
