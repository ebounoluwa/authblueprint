# AuthBlueprint — Conventions architecturales

> **Version :** 0.1  
> **Statut :** conventions de référence validées pour le MVP  
> **Date :** 10 décembre 2026  
> **Stack de référence :** JavaScript / TypeScript, Node.js, Express, Prisma, PostgreSQL

## 1. Objectif du document

Ce document formalise les responsabilités des couches utilisées dans le code généré par AuthBlueprint. Il sert de référence pour concevoir les templates, vérifier les dépendances et maintenir une séparation claire des responsabilités.

Les conventions décrivent les responsabilités logiques. L'emplacement physique des fichiers dépend de l'architecture sélectionnée :

- **Layered** : les fichiers sont regroupés par couche ;
- **Feature-based** : les fichiers sont regroupés par fonctionnalité, puis par couche.

Le développeur peut personnaliser les noms et chemins. La personnalisation des chemins ne change pas les responsabilités définies ici.

## 2. Principes transversaux

### 2.1. Une responsabilité explicite par composant

Chaque fonction, fichier et dossier doit avoir une raison d'exister et une responsabilité identifiable. Une couche ne doit pas servir de dépôt générique pour du code qui ne trouve pas sa place ailleurs.

### 2.2. Le service orchestre

Le service coordonne l'exécution d'un cas d'utilisation. Il ne doit pas devenir l'endroit où toutes les règles, constructions de données et opérations métier sont implémentées.

### 2.3. Les règles métier sont isolées

Une rule reçoit les données nécessaires à sa vérification. Elle ne récupère pas elle-même des données auprès d'une autre couche. Elle déclenche l'erreur appropriée si la règle n'est pas respectée.

### 2.4. Les dépendances doivent rester maîtrisées

Le graphe de dépendances doit être acyclique. Les dépendances circulaires sont interdites. Une réutilisation entre composants de même couche est possible lorsqu'elle a un sens fonctionnel et respecte la responsabilité de chaque composant.

En cas de réutilisation, privilégier un composant partagé clairement responsable plutôt que créer une chaîne de délégations artificielle ou trop profonde.

### 2.5. Les composants transversaux ne sont pas des raccourcis

`utils`, `config`, `errors` et `integrations` ne doivent pas devenir des dossiers fourre-tout. Leur portée et leurs responsabilités sont définies ci-dessous.

## 3. Responsabilités des couches

### 3.1. `controllers`

**Responsabilité :** gérer la frontière HTTP.

Un controller :

1. récupère les données utiles de la requête (`body`, `params`, `query`, headers ou contexte injecté) ;
2. appelle le service correspondant ;
3. retourne la réponse HTTP.

Un controller ne porte pas de logique métier et ne reproduit pas les traitements des services, helpers, rules ou repositories.

### 3.2. `services`

**Responsabilité :** orchestrer le cas d'utilisation.

Un service coordonne les appels nécessaires aux autres composants et décrit le déroulement du processus. Il peut notamment appeler helpers, repositories, rules, builders et utils.

Convention stricte du porteur du projet : le service ne contient pas de branchement conditionnel (`if`, `else`, `switch`) pour porter une logique métier. Les conditions et traitements doivent être délégués à la couche responsable (par exemple une rule ou un helper). Le service reste un orchestrateur.

Un service ne doit pas appeler directement un autre service. Si une opération commune est nécessaire, elle doit être identifiée et placée dans un composant ayant la responsabilité appropriée, généralement un helper ou un composant partagé.

### 3.3. `repositories`

**Responsabilité :** accéder à la base de données.

Un repository exécute les opérations de persistance demandées : création, lecture, mise à jour, suppression et requêtes nécessaires au domaine.

Il n'applique pas de règles métier et ne décide pas du déroulement d'un cas d'utilisation. Les critères `where`, filtres et autres paramètres nécessaires à une requête restent des éléments de l'accès aux données, pas des décisions métier du repository.

Un repository ne doit pas appeler un autre repository. Les transactions et le client de base de données sont fournis selon le contrat défini par l'adapter de persistance.

### 3.4. `validators`

**Responsabilité :** valider la forme et la conformité des données entrantes.

Le MVP utilise Joi pour valider notamment `body`, `params` et `query` avant l'exécution du controller ou du service.

Les validators ne réalisent pas de vérifications métier nécessitant une consultation de la base de données. Ces vérifications appartiennent aux règles métier et aux composants qui leur fournissent les données.

### 3.5. `rules`

**Responsabilité :** vérifier une règle métier à partir de données reçues et déclencher une erreur si elle est violée.

Une rule :

- reçoit un attribut, un objet ou les seules données nécessaires à la vérification ;
- effectue une vérification métier ciblée ;
- ne fait aucun accès à la base de données ;
- n'appelle aucune autre couche ;
- ne réalise aucun appel externe ;
- déclenche l'erreur via `throw` lorsque la règle n'est pas respectée.

Une rule peut importer les fonctions du système central d'erreurs afin de construire l'erreur appropriée, puis la lancer. Elle ne connaît pas Express et ne construit pas de réponse HTTP.

Exemple illustratif :

```javascript
exports.checkEmail = (email) =>
{
    if (!email)
    {
        throw authErrors.emailRequired();
    }
};
```

Lorsque la règle dépend d'une information persistée, le service ou helper récupère cette information via le repository, puis transmet le résultat à la rule. La rule ne fait pas elle-même la requête.

### 3.6. `helpers`

**Responsabilité :** encapsuler une opération métier cohérente qui allégerait autrement le service.

Un helper permet au service de conserver son rôle d'orchestration. Il peut coordonner plusieurs opérations liées et faire appel, selon le besoin, aux rules, repositories, builders, utils, integrations et autres helpers.

Les services peuvent également appeler directement ces composants ; l'existence d'un helper n'est pas une obligation pour chaque opération.

Les appels helper → helper sont autorisés lorsque la réutilisation est justifiée. Les dépendances doivent rester acycliques, les responsabilités identifiables et les chaînes d'appels raisonnablement simples.

Un helper ne doit pas devenir un deuxième service généraliste ni un emplacement où l'on déplace simplement du code sans responsabilité cohérente.

### 3.7. `builders`

**Responsabilité :** assembler des données déjà préparées dans la forme attendue par la persistance ou par un autre composant défini.

Un builder ne fait qu'assembler. Il ne doit pas :

- valider les règles métier ;
- effectuer la sanitization ;
- hacher ou transformer les valeurs ;
- exécuter des requêtes ;
- déclencher des communications externes.

Les traitements des données sont réalisés en amont par les composants dédiés. Le builder reçoit les valeurs prêtes et construit l'objet final.

### 3.8. `utils`

**Responsabilité :** fournir des fonctions utilitaires transversales, réutilisées à plusieurs endroits du projet, sans porter une opération métier propre à un cas d'utilisation.

Exemples possibles :

- hachage et vérification d'un hash (`hash`, `verifyHash`) ;
- génération et vérification de JWT (`generateJWT`, `verifyJWT`) ;
- petites fonctions techniques communes utilisées par plusieurs composants.

Un utilitaire doit rester générique dans son périmètre. Une opération métier spécifique à l'inscription, à la vérification OTP ou à la connexion n'appartient pas à `utils`.

Les utilitaires peuvent composer d'autres utilitaires si cela reste simple et sans cycle.

### 3.9. `middlewares`

**Responsabilité :** intervenir dans le cycle requête-réponse d'Express.

AuthBlueprint ne génère que les middlewares nécessaires aux fonctionnalités demandées et à leur raccordement. Il ne crée pas une collection systématique de middlewares inutilisés.

Les middlewares peuvent notamment gérer l'authentification, la validation à la frontière HTTP, la limitation de requêtes ou les erreurs lorsque ces fonctions sont incluses et nécessaires.

### 3.10. `integrations`

**Responsabilité :** encapsuler les communications avec des services ou fournisseurs externes.

Pour le MVP, l'intégration initiale est l'envoi d'e-mails par SMTP générique. Les services et helpers métier utilisent un contrat interne commun et ne dépendent pas directement d'une API fournisseur.

L'ajout ultérieur d'un fournisseur doit se faire par un nouvel adaptateur. La sélection du fournisseur doit être pilotée par la configuration d'environnement lorsqu'il existe plusieurs adaptateurs disponibles, sans modification de la logique métier.

### 3.11. `config`

**Responsabilité :** centraliser la lecture, la conversion et la validation des variables d'environnement.

Le projet généré contient `src/config`. Les couches ne lisent pas directement `process.env` ; elles consomment une configuration validée et exportée par ce module.

Les paramètres opérationnels OTP, JWT, SMTP, cookies et base de données doivent être externalisés lorsqu'ils doivent être configurables. Une configuration invalide ou une variable obligatoire absente doit être signalée au démarrage.

### 3.12. `errors`

**Responsabilité :** fournir le mécanisme central de construction et de normalisation des erreurs applicatives.

Structure de référence :

```text
src/errors/
├── appError.error.js
├── errorFactory.error.js
├── codes/
│   ├── auth.codes.js
│   └── user.codes.js
└── domains/
    ├── auth.errors.js
    └── user.errors.js
```

Rôles :

- `AppError` : classe de base des erreurs applicatives opérationnelles ;
- `errorFactory` : construit et retourne une instance `AppError` ;
- `codes/` : codes d'erreur stables regroupés par domaine ;
- `domains/` : fonctions propres à chaque domaine qui retournent une instance `AppError`.

Les fonctions de `domains/` ne font pas elles-mêmes `throw`. La couche qui détecte la violation — en particulier une rule — déclenche l'erreur avec `throw`.

### 3.13. `errorNormalizer` et `errorHandler`

Ces middlewares se trouvent dans `src/middlewares`.

- `errorNormalizer` reconnaît des erreurs techniques connues (par exemple Prisma ou JWT), les convertit en erreurs applicatives et préserve les `AppError` existantes.
- `errorHandler` est la frontière HTTP finale. Il détermine le statut et le format de réponse, journalise les détails utiles et masque les erreurs internes inattendues en production.

Une erreur inconnue ne doit pas exposer son `message` technique ou sa stack au client en production. Le client reçoit un message générique ; les détails restent dans les logs protégés.

## 4. Principes de dépendances

Les appels entre composants doivent être justifiés par leur responsabilité. Les règles suivantes constituent la base du MVP :

- controller → service correspondant ;
- service → composants nécessaires à l'orchestration (helpers, repositories, rules, builders, utils, integrations) ;
- helper → composants utiles à son opération métier, y compris un autre helper si nécessaire ;
- rule → données reçues et fonctions du système d'erreurs, sans appel à une autre couche ;
- repository → client de persistance et base de données ;
- builder → données déjà préparées ;
- validator → schéma Joi et outils de validation associés ;
- middleware → dépendances nécessaires à sa fonction HTTP ;
- integration → API ou SDK du fournisseur externe et sa configuration.

Règles transversales :

1. Le graphe de dépendances doit être acyclique.
2. Un service ne dépend pas d'un autre service.
3. Un repository ne dépend pas d'un autre repository.
4. Un controller ne dépend pas d'un autre controller.
5. Une rule n'appelle aucune autre couche.
6. Un composant ne doit pas détourner sa responsabilité pour éviter de créer le composant approprié.
7. La réutilisation au sein d'une même couche est permise lorsqu'elle est cohérente et ne crée pas de cycle ; elle n'est pas une obligation.
8. Éviter les chaînes d'appels inutilement profondes et les dépendances qui transforment un composant en point de passage universel.

## 5. Organisation physique par architecture

Les exemples sont des structures par défaut, pas des chemins imposés. Les composants inutiles à la fonctionnalité demandée ne sont pas générés.

### 5.1. Layered

```text
src/
├── config/
├── errors/
├── middlewares/
├── integrations/
├── controllers/
├── services/
├── repositories/
├── helpers/
├── builders/
├── rules/
├── validators/
├── utils/
└── lib/
```

### 5.2. Feature-based

```text
src/
├── config/
├── errors/
├── middlewares/
├── integrations/
├── lib/
└── modules/
    └── auth/
        ├── controllers/
        ├── services/
        ├── repositories/
        ├── helpers/
        ├── builders/
        ├── rules/
        ├── validators/
        └── utils/
```

Les composants transversaux (configuration, erreurs, initialisation de l'infrastructure et intégrations partagées) peuvent rester à la racine de `src` dans l'organisation Feature-based. Leur emplacement précis peut être configuré, sans changer leur responsabilité.

## 6. Configuration et génération

- Les responsabilités décrites ici sont indépendantes de JavaScript, TypeScript, CommonJS et ESM.
- Les conventions de nommage et chemins sont configurables.
- Les composants sont identifiés logiquement dans le manifeste AuthBlueprint, pas uniquement par leur nom de fichier.
- Le moteur vérifie les dépendances et l'intégrité avant d'ajouter une fonctionnalité.
- Un fichier existant ou modifié manuellement n'est jamais remplacé silencieusement.
- Toute modification d'un fichier existant doit être prévisualisée et validée par le développeur.

## 7. Points à préciser dans les spécifications techniques

- Contrats TypeScript exacts des couches et règles d'import.
- Conventions détaillées de nommage des fichiers, fonctions et exports.
- Format et cycle de vie du manifeste.
- Stratégie de détection d'un fichier déplacé ou renommé manuellement.
- Contrat de l'adapter SMTP et configuration multi-fournisseur.
- Contrat de retour et propagation des erreurs asynchrones selon les versions d'Express prises en charge.
- Framework de test et organisation des tests générés.
