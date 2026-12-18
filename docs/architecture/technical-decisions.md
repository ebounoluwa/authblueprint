# AuthBlueprint — Registre des décisions techniques (ADR)

**Version documentaire :** 1.2 (document) · baseline active 3.0  
**Statut :** décisions consolidées du cadrage MVP, harmonisées avec les spécifications CLI v1.0  
**Convention :** les décisions ci-dessous sont validées sauf mention explicite « reporté » ou « à préciser ». Les décisions 1.1 complètent ou remplacent les formulations antérieures contradictoires.

> **Périmètre.** Ce registre conserve les décisions produit et techniques du cadrage MVP et du code généré. L'architecture **interne de la CLI** (couches, ports, planification, exécution) et ses contrats normatifs sont définis par les spécifications CLI v1.0 ; les renvois ci-dessous pointent vers les décisions complémentaires D1 à D15. En cas de divergence sur le comportement de la CLI, la [spécification CLI v1.0](../specifications/cli-specification-v1.0.md) prévaut ; pour la matrice supportée, [compatibility.md](../product/compatibility.md) fait autorité.

## ADR-001 — Générateur de code, pas de service runtime hébergé

- **Contexte :** éviter une dépendance à une plateforme AuthBlueprint en production.
- **Décision :** AuthBlueprint est une CLI npm qui génère du code source dans le projet cible.
- **Justification :** propriété du code, auditabilité, indépendance opérationnelle.
- **Alternatives étudiées :** service SaaS d'authentification ; bibliothèque runtime propriétaire.
- **Alternatives écartées :** elles créeraient une dépendance d'exécution et réduiraient la maîtrise du développeur.
- **Conséquences :** les fonctionnalités sont implémentées dans le dépôt cible ; AuthBlueprint n'est pas requis au runtime.

## ADR-002 — Génération incrémentale

- **Contexte :** permettre l'ajout progressif de fonctionnalités.
- **Décision :** générer uniquement la fonctionnalité demandée et les prérequis manquants.
- **Justification :** limiter le bruit et préserver l'architecture existante.
- **Alternative écartée :** générer systématiquement tout le système d'authentification.
- **Conséquences :** le manifeste doit suivre les composants, dépendances et prérequis générés.
- **Renvoi CLI :** les champs du manifeste, le plan de changement et le cycle transactionnel sont précisés par la [spécification CLI v1.0](../specifications/cli-specification-v1.0.md) (§8) et par D10 à D12 des [décisions d'architecture CLI v1.0](../specifications/cli-architecture-decisions-v1.0.md).

## ADR-003 — Protection des fichiers

- **Contexte :** les développeurs peuvent modifier le code généré.
- **Décision :** aucune écriture destructive ou écrasement silencieux ; aperçu et confirmation selon l'état du fichier.
- **Justification :** le code appartient au projet cible.
- **Alternatives écartées :** remplacement automatique ; recréation automatique des fichiers supprimés.
- **Conséquences :** suivi d'empreintes, manifeste local et stratégie de diff nécessaires.
- **Renvoi CLI :** les règles détaillées de protection, de revalidation avant écriture et de résolution sans merge automatique sont définies dans la [spécification CLI v1.0](../specifications/cli-specification-v1.0.md) (§8 et §13.7-13.8) et dans D11-D12 des [décisions d'architecture CLI v1.0](../specifications/cli-architecture-decisions-v1.0.md).

## ADR-004 — Runtime et socle technique du MVP

- **Contexte :** définir une base reproductible.
- **Décision :** Node.js 22 LTS minimum ; Express 5 pour les nouveaux projets ; Express 4 et 5 pris en charge pour les projets existants ; Prisma 7 pour les nouveaux projets ; Prisma 6 et 7 pris en charge pour les projets existants ; PostgreSQL 15+.
- **Justification :** socle moderne tout en évitant d'imposer une migration aux projets existants.
- **Alternatives écartées :** imposer les versions les plus récentes à tous les projets.
- **Conséquences :** détection des versions et avertissements pour les versions non prises en charge.

## ADR-005 — PostgreSQL comme seul moteur officiellement supporté au MVP

- **Contexte :** limiter la matrice de compatibilité initiale.
- **Décision :** PostgreSQL 15+ uniquement pour le support officiel MVP.
- **Justification :** réduire la complexité des schémas, migrations et tests.
- **Alternatives étudiées :** MySQL/MariaDB, SQLite, SQL Server, MongoDB.
- **Conséquences :** architecture extensible, mais aucun support officiel de ces moteurs dans le MVP.

## ADR-006 — Gestionnaires de paquets

- **Contexte :** intégrer la CLI dans divers projets Node.
- **Décision :** npm, pnpm et Yarn pris en charge ; détection par lockfile ; npm par défaut dans un dossier vide ; demander confirmation si plusieurs lockfiles sont présents.
- **Justification :** respecter l'outillage existant.
- **Alternative écartée :** imposer npm partout.
- **Conséquences :** la CLI doit détecter les lockfiles et éviter de modifier arbitrairement le gestionnaire.
- **Précision :** l'ADR-025 conserve le détail opérationnel de cette décision ; l'implémentation des adaptateurs et la résolution des lockfiles sont alignées sur D13 des [décisions d'architecture CLI v1.0](../specifications/cli-architecture-decisions-v1.0.md).

## ADR-007 — Architectures Layered et Feature-based

- **Contexte :** les équipes organisent leurs applications différemment.
- **Décision :** prendre en charge les deux organisations avec responsabilités logiques constantes.
- **Justification :** flexibilité sans perte de cohérence.
- **Alternative écartée :** imposer une seule structure.
- **Conséquences :** chemins personnalisables et templates adaptés.

## ADR-008 — Validation Joi

- **Contexte :** uniformiser la validation des entrées.
- **Décision :** Joi avec `convert: true`, `abortEarly: true`, `stripUnknown: false`. Le middleware transmet la première erreur à `next(errors.validationError(...))` et ne construit pas la réponse HTTP.
- **Justification :** séparation claire entre validation et frontière HTTP.
- **Alternatives étudiées :** construire une réponse directement dans le middleware ; agréger toutes les erreurs de champs dans `data.validationErrors`.
- **Alternatives écartées :** réponse locale qui contourne le gestionnaire central ; agrégation multi-erreurs non retenue pour le MVP.
- **Conséquences :** le middleware global normalise et sérialise l'erreur. Le middleware doit limiter `source` à `body`, `params` ou `query`.

## ADR-009 — Enveloppe uniforme des réponses HTTP

- **Contexte :** simplifier les clients web et mobiles.
- **Décision :** enveloppe succès `{ success, statusCode, message, data }`, tous les champs présents ; `message` obligatoire ; `data` peut être `null`. Enveloppe erreur `{ success:false, statusCode, message, data:null }`, avec `debug` uniquement en développement.
- **Justification :** contrat stable et prévisible.
- **Alternatives étudiées :** message facultatif ; `details` ou `validationErrors` dans l'enveloppe principale.
- **Alternatives écartées :** elles introduiraient des variantes de contrat non retenues.
- **Conséquences :** ne pas utiliser HTTP 204 avec un corps JSON ; utiliser 200 avec `data:null` si nécessaire.

## ADR-010 — Statuts HTTP sémantiques

- **Contexte :** assurer une intégration conforme aux clients HTTP et outils d'observabilité.
- **Décision :** `POST /register` et `POST /resend-otp` retournent `202 Accepted` avec une réponse publique générique identique. Les autres opérations utilisent des statuts HTTP cohérents avec leur résultat, sans révéler l'existence ou l'état d'un compte.
- **Justification :** respect de la sémantique HTTP et prévention de l'énumération de comptes.
- **Alternative écartée :** `201` sur inscription et réponses distinctes selon l'existence du compte.
- **Conséquences :** `statusCode` dans le JSON doit correspondre au statut HTTP effectif ; les réponses de register/resend sont définies dans [`../product/mvp.md`](../product/mvp.md).

## ADR-011 — Préfixe et versionnement des routes

- **Contexte :** organiser les endpoints et permettre leur évolution.
- **Décision :** `/api/v1/auth/...` par défaut, configurable.
- **Justification :** distinguer l'API et préparer les versions futures.
- **Alternative écartée :** `/auth/...` non versionné.
- **Conséquences :** le préfixe doit être centralisé dans la configuration et les chemins de cookie doivent suivre la route effective.

## ADR-012 — Nommage des fichiers

- **Contexte :** rendre les responsabilités visibles et cohérentes.
- **Décision :** dossiers de couche au pluriel ; fichiers au format `nomFonctionnel.nomCouche.js`, couche au singulier.
- **Exemples :** `controllers/auth.controller.js`, `services/auth.service.js`.
- **Alternative écartée :** `authController.js` ou suffixes de couche au pluriel.
- **Conséquences :** tous les templates doivent respecter la même règle.

## ADR-013 — Langage et modules par défaut

- **Contexte :** initialiser les dossiers vides simplement.
- **Décision :** JavaScript + CommonJS par défaut. TypeScript et ESM restent disponibles et les conventions existantes sont détectées.
- **Justification :** démarrage simple sans compilation obligatoire.
- **Alternative écartée :** imposer TypeScript/ESM à chaque nouveau projet.
- **Conséquences :** les templates CommonJS doivent rester compatibles avec les dépendances retenues, notamment `jose` via import dynamique si nécessaire.

## ADR-014 — Configuration centralisée

- **Contexte :** éviter les lectures dispersées et les erreurs tardives.
- **Décision :** un module central lit `process.env`, valide les variables au démarrage et expose la configuration ; aucune couche métier ne lit directement `process.env`.
- **Justification :** cohérence, testabilité et échec précoce.
- **Alternative écartée :** accès direct aux variables dans chaque module.
- **Conséquences :** `.env.example` documenté et secrets réels exclus du dépôt.

## ADR-015 — Logger Pino

- **Contexte :** disposer de logs structurés et exploitables.
- **Décision :** Pino par défaut, centralisé dans `src/lib/logger.js`.
- **Justification :** performances et logs JSON structurés.
- **Alternative écartée :** usage de `console` comme logger applicatif.
- **Conséquences :** niveau configurable, masquage des données sensibles et pas de `console.log` applicatif.

## ADR-016 — Argon2id pour les mots de passe

- **Contexte :** choisir un algorithme de hachage adapté aux mots de passe.
- **Décision :** bibliothèque `argon2`, variante Argon2id.
- **Justification :** fonction de hachage de mot de passe conçue pour résister aux attaques matérielles.
- **Alternative écartée :** hachage rapide généraliste.
- **Conséquences :** paramètres par défaut fixés par l'ADR-031 (`memoryCost=19456`, `timeCost=2`, `parallelism=1`), centralisés et configurables ; chaque hash conserve les paramètres nécessaires à sa vérification.

## ADR-017 — JWT HS256 et secrets distincts

- **Contexte :** émettre access et refresh tokens.
- **Décision :** `jose`, HS256, secrets distincts par défaut, générés indépendamment avec `crypto.randomBytes(64)` pour un nouveau projet.
- **Justification :** séparation des domaines de signature et secrets à forte entropie.
- **Alternatives étudiées :** secret partagé ; autres algorithmes.
- **Alternative écartée par défaut :** secret partagé, qui n'est possible que sur choix explicite.
- **Conséquences :** mapping logique des clés pour les projets existants ; import dynamique de `jose` en CommonJS si requis par la version retenue.

## ADR-018 — Durées et refresh sans rotation

- **Contexte :** définir le cycle de vie initial des jetons.
- **Décision :** access 15 min, refresh 7 jours ; refresh émet uniquement un nouvel access token ; pas de rotation ni sliding expiration.
- **Justification :** simplicité du MVP et comportement prévisible.
- **Alternative écartée :** rotation et expiration glissante.
- **Conséquences :** réauthentification nécessaire après expiration du refresh token.

## ADR-019 — Sessions persistées et tokenVersion

- **Contexte :** préparer la révocation future sans stocker les JWT.
- **Décision :** ne pas stocker les JWT ; créer une `UserSession` à chaque connexion ; ajouter `tokenVersion` à `User`, initialisé à 0 ; vérifier en base l'utilisateur, la session, leur association, l'expiration, `revokedAt` et `tokenVersion` dans le middleware access et l'endpoint refresh.
- **Justification :** contrôle effectif de la validité des sessions et préparation de l'invalidation globale.
- **Alternatives étudiées :** aucun état de session ; stockage des JWT ; vérification limitée au refresh.
- **Conséquences :** vérification DB à chaque requête protégée. Le champ `revokedAt` est contrôlé mais la fonctionnalité qui le renseigne (logout/révocation) reste hors MVP. `lastUsedAt` est conservé sans mise à jour systématique à chaque requête. L'incrémentation de `tokenVersion` pour invalidation globale peut rester une fonctionnalité ultérieure.
- **Renvoi actif :** le comportement détaillé est précisé dans le [MVP](../product/mvp.md) (§6.5) ; les spécifications CLI v1.0 ne modifient pas cette décision.

## ADR-020 — Transport des jetons

- **Contexte :** différencier les contraintes web et mobile.
- **Décision :** stratégie explicitement configurable. Web : access token en JSON, refresh token cookie HttpOnly ; mobile : les deux jetons en JSON. Access token dans `Authorization: Bearer`.
- **Justification :** adapter le transport sans déduire le client de façon implicite.
- **Alternative écartée :** même transport imposé à tous les clients.
- **Conséquences :** configuration et tests spécifiques à chaque mode.

## ADR-021 — CSRF par contrôle Origin au MVP

- **Contexte :** protéger les opérations utilisant le cookie refresh.
- **Décision :** vérifier strictement l'en-tête `Origin` sur les requêtes sensibles, notamment `/refresh`, par rapport à une liste d'origines autorisées ; pas de double-submit cookie dans le MVP.
- **Justification :** stratégie initiale explicite et centralisée.
- **Alternative étudiée :** double-submit cookie.
- **Alternative non retenue :** double-submit cookie reporté.
- **Conséquences :** pour le web avec cookie refresh, Origin doit être présent et correspondre exactement à la liste autorisée ; pour mobile avec refresh JSON, son absence seule n’entraîne pas de refus. Configurer précisément les origines ; ne pas considérer SameSite/Origin comme protection universelle.

## ADR-022 — Normalisation des e-mails

- **Contexte :** obtenir une recherche et une unicité cohérentes.
- **Décision :** trim et lowercase de l'adresse entière avant stockage et comparaison ; aucune canonicalisation spécifique fournisseur.
- **Justification :** règle uniforme sans altérer les identifiants selon des hypothèses propres à un fournisseur.
- **Alternative écartée :** suppression des points ou suffixes `+`.
- **Conséquences :** unicité DB sur la valeur normalisée.

## ADR-023 — Modèles initiaux User, EmailVerification et UserSession

- **Contexte :** établir le schéma de départ.
- **Décision :** modèles initiaux définis dans [`../product/mvp.md`](../product/mvp.md). Ils restent modifiables pendant le développement, avec migrations et mise à jour documentaire.
- **Justification :** disposer d'une base concrète sans figer prématurément le domaine.
- **Alternative écartée :** traiter les modèles initiaux comme immuables.
- **Conséquences :** toute évolution structurelle doit être explicite et migrée.

## ADR-024 — SMTP comme premier adaptateur e-mail

- **Contexte :** envoyer les OTP sans coupler le domaine à un fournisseur.
- **Décision :** SMTP via une couche `integrations`, paramètres configurables par environnement.
- **Justification :** protocole largement disponible et abstraction du fournisseur.
- **Alternative écartée :** dépendance directe à un fournisseur propriétaire.
- **Conséquences :** interface d'adaptateur et variables SMTP à documenter dans [`../product/configuration.md`](../product/configuration.md).

## ADR-025 — Détection du gestionnaire de paquets

- **Contexte :** respecter les outils du projet cible.
- **Décision :** npm, pnpm et Yarn sont pris en charge ; détection via lockfiles ; npm pour dossier vide ; clarification si plusieurs lockfiles de gestionnaires différents sont présents.
- **Justification :** ne pas imposer un gestionnaire à un projet existant.
- **Alternative écartée :** conversion automatique vers npm.
- **Conséquences :** commandes d'installation et de scripts adaptées au gestionnaire détecté.
- **Harmonisation :** cette décision précise l'ADR-006 sans la contredire. Les responsabilités des adaptateurs, les ports et l'absence d'installation ou de substitution automatique sont définies par D13 des [décisions d'architecture CLI v1.0](../specifications/cli-architecture-decisions-v1.0.md) et par la [spécification des détecteurs](../specifications/project-context-detectors-spec-v1.0.md).

## ADR-026 — Détection et adaptation de projets existants

- **Contexte :** intégrer AuthBlueprint sans migration arbitraire.
- **Décision :** prendre en charge Express 4/5 existant et Prisma 6/7 existant ; avertir si version non supportée ; ne pas imposer de migration.
- **Justification :** préserver la stabilité du projet.
- **Alternative écartée :** forcer les versions du nouveau projet.
- **Conséquences :** compatibilité des templates à tester sur les matrices prises en charge.
- **Harmonisation :** la détection de projet est centralisée, en lecture seule et fondée sur des indices hiérarchisés ; les ambiguïtés sont représentées et ne sont jamais résolues arbitrairement. Voir D6, D7 et D9 des [décisions d'architecture CLI v1.0](../specifications/cli-architecture-decisions-v1.0.md), la [spécification ProjectContext](../specifications/project-context-spec-v1.0.md) et la [spécification des détecteurs](../specifications/project-context-detectors-spec-v1.0.md). La matrice de versions de référence reste [compatibility.md](../product/compatibility.md).

## ADR-027 — Points reportés ou à préciser

Les sujets suivants ne sont pas des décisions validées et restent explicitement reportés ou à préciser :
- stratégie technique détaillée de contrainte/transaction/lock garantissant l'atomicité d'un OTP actif unique ; le résultat fonctionnel (un seul OTP actif par utilisateur et usage) est validé ;
- conventions détaillées de pagination et format des dates pour d'éventuelles routes futures ;
- mise à jour de `lastUsedAt` : champ conservé, aucune mise à jour à chaque requête n'est exigée au MVP ; la stratégie de mise à jour reste reportée ;
- incrémentation de `tokenVersion` pour une future invalidation globale : le contrôle de `tokenVersion` est actif, mais l'incrémentation appartient à une fonctionnalité ultérieure.

Points auparavant reportés et désormais couverts par les spécifications CLI v1.0 :
- **Manifeste et compatibilité de schéma :** le manifeste est versionné séparément de la CLI ; un schéma inconnu ou incompatible interrompt l'opération et aucune migration implicite n'est effectuée ([spécification CLI v1.0](../specifications/cli-specification-v1.0.md) §8 et §13.6).
- **Transactions et génération :** le cycle `plan -> preview -> authorize -> stage -> apply -> verify -> commit`, le rollback et la récupération sont régis par la spécification CLI v1.0 (§13.7), D10 à D12 et D15 des [décisions d'architecture CLI v1.0](../specifications/cli-architecture-decisions-v1.0.md).
- **Résolution des conflits de fichiers :** aucun merge textuel automatique ; en cas de fichier modifié manuellement, conserver, exporter un template de comparaison ou remplacer explicitement après sauvegarde ([spécification CLI v1.0](../specifications/cli-specification-v1.0.md) §13.8). La migration de schéma du manifeste reste hors périmètre v1.0 et devra être explicitement documentée dans une version ultérieure.

Les paramètres Argon2id, Jest, la politique Origin web/mobile, l'anti-énumération de register/resend et les contrôles access/refresh ne sont plus des questions ouvertes : ils sont décidés dans les ADR complémentaires ci-dessous et dans les documents produit actifs.

## ADR-028 — Anti-énumération et réponses register/resend

- **Contexte :** empêcher de déduire l'existence ou l'état d'un compte via l'inscription et le renvoi OTP.
- **Décision :** `POST /register` et `POST /resend-otp` retournent toujours `202` et la même enveloppe : `success=true`, `statusCode=202`, message `Si cette adresse peut être utilisée, un e-mail vous sera envoyé.`, `data=null`.
- **Justification :** réponse observable identique, quel que soit l'état du compte.
- **Alternative écartée :** statuts/messages différents selon compte existant, vérifié ou OTP envoyé.
- **Conséquences :** le traitement interne peut différer ; aucune information d'existence/état n'est exposée. Les autres endpoints d'authentification doivent aussi éviter les signaux d'énumération.

## ADR-029 — Services comme orchestrateurs stricts

- **Contexte :** empêcher la dispersion des décisions métier dans les services.
- **Décision :** interdiction stricte des `if`, `else` et `switch` utilisés pour prendre une décision métier dans les services. Les services orchestrent les composants responsables ; l'orchestration séquentielle reste permise.
- **Justification :** responsabilités explicites et règles métier localisées.
- **Alternative écartée :** autoriser librement les branches métier dans les services.
- **Conséquences :** déléguer les branches métier à `rules`, `helpers` ou composants adaptés. Les contrôles purement techniques ne doivent pas servir à contourner la règle.

## ADR-030 — Contrôle de session et tokenVersion dans access middleware

- **Contexte :** assurer la révocation/invalidation effective des jetons via état DB.
- **Décision :** le middleware access vérifie à chaque requête protégée la signature, expiration, type, claims, existence utilisateur, égalité `tokenVersion`, existence et association de session, `revokedAt` nul et session non expirée. L'endpoint refresh applique les vérifications correspondantes.
- **Justification :** un JWT valide cryptographiquement ne suffit pas si la session ou la version utilisateur n'est plus valide.
- **Alternative écartée :** contrôle de session uniquement au refresh ou vérification purement cryptographique.
- **Conséquences :** accès DB à chaque requête protégée ; `revokedAt` est prêt et contrôlé, même si logout/révocation effective est hors MVP.

## ADR-031 — Paramètres Argon2id

- **Contexte :** fixer un profil de hachage initial reproductible.
- **Décision :** `memoryCost=19456`, `timeCost=2`, `parallelism=1`, centralisés et configurables.
- **Justification :** profil par défaut documenté et cohérent entre générations.
- **Alternative écartée :** paramètres non définis ou dispersés dans le code.
- **Conséquences :** conserver les paramètres avec chaque hash pour permettre la vérification après évolution de configuration.

## ADR-032 — Jest comme framework de tests par défaut

- **Contexte :** choisir un framework initial pour les tests générés.
- **Décision :** Jest par défaut, avec configuration adaptée à JavaScript/TypeScript et CommonJS/ESM.
- **Justification :** fournir un choix par défaut uniforme au générateur.
- **Alternative écartée :** laisser le framework indéfini pour chaque génération.
- **Conséquences :** tests générés avec chaque fonctionnalité ; compatibilité à vérifier sur la matrice supportée.

## ADR-033 — Politique Origin différenciée selon le transport

- **Contexte :** préciser le contrôle CSRF selon le transport du refresh token.
- **Décision :** pour le web avec cookie refresh, `Origin` doit être présent et correspondre exactement à `AUTH_ALLOWED_ORIGINS`, sinon `403`. Pour mobile avec refresh JSON, l'absence d'Origin seule n'entraîne pas de refus.
- **Justification :** contrôle strict du flux cookie sans bloquer les clients mobiles qui n'envoient pas cet en-tête.
- **Alternative écartée :** traiter l'absence d'Origin de façon identique pour tous les transports.
- **Conséquences :** transport explicitement configuré ; origines centralisées et validées.

## ADR-034 — Catalogue fonctionnel MVP

- **Décision :** le catalogue MVP contient `registration`, `email-verification`, `login` et `refresh`.
- **Précision :** `verify-otp` et `resend-otp` sont deux opérations de `email-verification`, pas des features autonomes.
- **Hors périmètre :** `password-reset`, `two-factor-authentication` et le rate limiting.
- **Conséquence CLI :** `remove` et `update` restent des commandes de gestion de composants dans la première version de la CLI ; elles ne modifient pas le catalogue des fonctionnalités d'authentification.
- **Source canonique :** le catalogue est défini dans [MVP §3.1](../product/mvp.md#31-catalogue-canonique-des-fonctionnalités). Cet ADR enregistre la décision ; les autres documents y renvoient au lieu de redéfinir un catalogue divergent.

## Historique documentaire

- **1.1 :** ADR-010 et ADR-019 mis à jour ; décisions validées depuis la v1.0 ajoutées en ADR-028 à ADR-033 ; les points encore reportés sont isolés dans ADR-027.
- **1.2 :** clarification d'ADR-010 et ADR-019 ; ajout d'ADR-034 — Catalogue fonctionnel MVP.
- **Baseline active 3.0 :** promotion dans `docs/architecture/`, harmonisation des renvois avec les spécifications CLI v1.0 (D6-D13) et clarification des points reportés d'ADR-027.
