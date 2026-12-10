# AuthBlueprint — Vision du produit

> **Version :** 0.2  
> **Statut :** vision produit consolidée ; les spécifications techniques restent à détailler  
> **Date :** 10 décembre 2026  
> **Périmètre initial :** JavaScript et TypeScript dans l'écosystème Node.js

## 1. Résumé

AuthBlueprint est un générateur de code source destiné à créer et faire évoluer des modules d'authentification dans des applications backend. Il permet au développeur de choisir ses technologies et son organisation architecturale, puis de générer progressivement les fonctionnalités dont il a besoin.

AuthBlueprint ne doit pas imposer une architecture unique ni demander au développeur de reconstruire son application autour de l'outil. Il doit produire du code lisible, testable, personnalisable et maintenable dans le projet du développeur.

Le produit sera distribué initialement sous forme d'une CLI installable depuis npm. La CLI assurera la détection de l'environnement, la configuration du projet, la résolution des dépendances entre fonctionnalités, la génération des fichiers et le suivi des composants générés.

**Promesse produit :**

> Your stack. Your architecture. Your authentication.

## 2. Problème à résoudre

Les développeurs backend réécrivent fréquemment les mêmes mécanismes d'un projet à l'autre : inscription, vérification d'adresse e-mail, connexion, hachage des mots de passe, émission et validation des jetons, gestion des sessions et protection des routes.

Cette répétition entraîne du temps de développement supplémentaire, des implémentations différentes d'un projet à l'autre et un risque de reproduire les mêmes erreurs de conception ou de sécurité.

Le problème est accentué par la diversité des pratiques : les développeurs n'utilisent pas tous le même langage, framework, ORM ou organisation architecturale. Certains organisent le code par couches, d'autres par fonctionnalité ou domaine. Une solution qui impose une structure unique ne répond donc pas à tous les besoins.

## 3. Vision

Permettre aux développeurs de générer, dans leur propre application, des fonctionnalités d'authentification cohérentes avec leur stack et leurs conventions, sans reconstruire systématiquement les mêmes composants.

AuthBlueprint est un outil de génération de code source, pas un fournisseur d'identité hébergé. Les fichiers générés appartiennent au projet utilisateur et doivent rester lisibles, modifiables et exécutables sans dépendance à un service AuthBlueprint en production.

## 4. Principes fondamentaux du produit

### 4.1. Génération à la demande

Le développeur configure son projet une fois, puis ajoute les fonctionnalités nécessaires au moyen de commandes ciblées. AuthBlueprint ne doit pas imposer la génération de toutes les fonctionnalités d'authentification en même temps.

Lorsqu'une fonctionnalité dépend de composants communs absents, AuthBlueprint génère automatiquement les seuls prérequis techniques manquants. Il ne doit pas générer les fonctionnalités complètes qui n'ont pas été demandées.

### 4.2. Respect de l'architecture choisie

AuthBlueprint propose des architectures avec une organisation par défaut, mais permet au développeur de personnaliser les noms et les chemins des dossiers et fichiers. Les responsabilités des composants restent cohérentes quelle que soit leur organisation physique.

### 4.3. Deux contextes d'utilisation

AuthBlueprint doit pouvoir intervenir :

- dans un dossier vide, pour préparer un socle backend minimal et fonctionnel avant l'ajout des fonctionnalités d'authentification ;
- dans un projet Node.js déjà initialisé ou existant, pour détecter l'environnement, compléter ce qui manque dans le périmètre supporté et générer le module sans reconstruire l'application.

Ces deux contextes utilisent le même moteur de génération. Seule la phase de préparation et de détection diffère.

### 4.4. Configuration courte et persistante

La CLI détecte automatiquement les informations fiables. Elle ne pose une question que lorsqu'une décision ne peut pas être déduite correctement ou lorsque plusieurs choix compatibles existent. Le développeur n'a pas à répéter sa configuration lors de chaque commande d'ajout.

La configuration est conservée dans le projet, dans un fichier dédié tel que `authblueprint.config.json`.

### 4.5. Génération incrémentale et traçable

AuthBlueprint maintient un manifeste local des composants qu'il a générés. Chaque composant dispose d'un identifiant logique stable, indépendant de son emplacement physique. Le manifeste permet de retrouver les fichiers, de suivre leurs dépendances et d'éviter les doublons lors des générations suivantes.

Avant chaque génération, AuthBlueprint vérifie l'intégrité des composants requis. Il ne doit jamais écraser silencieusement les fichiers existants ou les modifications du développeur. Les conflits doivent être présentés clairement et résolus avec son accord.

### 4.6. Responsabilités architecturales distinctes

Chaque couche générée doit avoir une responsabilité définie. Un composant ne doit pas absorber les responsabilités d'une autre couche simplement pour réduire le nombre de fichiers. Les conventions de responsabilités et de dépendances sont documentées séparément dans `docs/architecture/architecture-conventions.md`.

### 4.7. Sécurité et configuration explicite

Les paramètres opérationnels, notamment ceux liés aux OTP et aux jetons, doivent être configurables par variables d'environnement et centralisés dans `src/config`. Les valeurs ne doivent pas être dispersées ou codées en dur dans les couches métier.

AuthBlueprint doit s'appuyer sur des bibliothèques établies pour les primitives cryptographiques. Il ne doit pas réimplémenter lui-même les algorithmes de hachage, de génération aléatoire ou de signature des jetons.

### 4.8. Extensibilité des intégrations

Les communications avec les fournisseurs externes sont isolées dans `integrations`. La logique métier ne doit pas dépendre directement de l'API d'un fournisseur. L'ajout d'un autre fournisseur doit pouvoir se faire par un nouvel adaptateur et une configuration appropriée, sans réécrire les services ou helpers métier.

## 5. Utilisateurs cibles

- Développeurs backend qui créent régulièrement des applications.
- Développeurs qui souhaitent conserver la maîtrise du code d'authentification.
- Équipes qui veulent réutiliser des conventions et composants cohérents entre plusieurs projets.
- Développeurs qui souhaitent intégrer du code généré dans un backend existant plutôt que déléguer toute l'authentification à un service hébergé.

## 6. Périmètre initial

Le périmètre initial est volontairement limité à :

- langages : JavaScript et TypeScript ;
- runtime : Node.js ;
- framework HTTP : Express ;
- ORM : Prisma ;
- base de données : PostgreSQL ;
- systèmes de modules : CommonJS et ES Modules ;
- architectures : architecture en couches (Layered) et organisation par fonctionnalité (Feature-based).

Les nouveaux projets permettent au développeur de choisir JavaScript ou TypeScript, ainsi que CommonJS ou ES Modules. Dans un projet existant, la CLI détecte ces paramètres lorsque les éléments du projet sont cohérents et demande confirmation en cas d'ambiguïté.

La prise en charge initiale ne couvre pas Java, Python, NestJS, Fastify, d'autres ORM ou d'autres bases de données. Ces environnements pourront être étudiés ultérieurement.

## 7. Positionnement et différenciation

AuthBlueprint ne cherche pas à être une nouvelle implémentation de JWT ni une simple collection de fonctions utilitaires. Sa proposition de valeur repose sur la combinaison de :

- génération de fonctionnalités d'authentification indépendantes et progressives ;
- respect des architectures et conventions du développeur ;
- fonctionnement dans un dossier vide comme dans un projet existant ;
- gestion des dépendances communes entre fonctionnalités ;
- manifeste et résolution logique des composants générés ;
- contrôles d'intégrité et protection des personnalisations ;
- intégrations externes extensibles ;
- génération de tests avec le code ;
- configuration et gestion centralisée des erreurs.

Cette différenciation est une proposition de valeur à valider par l'usage et par une comparaison continue avec les bibliothèques, services et générateurs existants. AuthBlueprint ne doit pas prétendre être le premier outil à proposer une CLI, un assistant interactif ou des templates.

## 8. Stratégie d'intégration progressive

### Niveau 1 — Préparation et génération non destructive (MVP)

- Préparer un socle backend minimal dans un nouveau dossier ou un projet nouvellement initialisé.
- Détecter et respecter l'environnement d'un projet existant dans la stack officiellement prise en charge.
- Générer les fonctionnalités demandées dans les chemins configurés.
- Réutiliser les composants enregistrés dans le manifeste et générer uniquement les prérequis manquants.
- Présenter les fichiers créés ou les modifications proposées.
- Préserver les fichiers existants et les modifications manuelles ; aucun écrasement silencieux.

L'intégration s'appuie sur la détection des configurations et sur des contrats explicitement configurés. AuthBlueprint ne prétend pas comprendre automatiquement le comportement de n'importe quel composant personnalisé.

### Niveau 2 — Gestion avancée des composants (évolution)

- Commande contrôlée de renommage ou déplacement après génération.
- Mise à jour du manifeste et des références connues.
- Outils de réconciliation lorsque le développeur a déplacé ou renommé manuellement un composant.
- Intégration guidée à des services existants (client de base de données, gestionnaire d'erreurs, logger ou service d'e-mail).

### Niveau 3 — Intégration avancée (long terme)

- Adaptateurs spécialisés pour des environnements et conventions supplémentaires.
- Modifications ciblées de fichiers existants avec aperçu détaillé.
- Stratégie de sauvegarde et de retour arrière.
- Diagnostic et réparation assistés des incohérences.

## 9. Objectifs

- Réduire le temps nécessaire pour mettre en place un parcours d'authentification.
- Éviter de repartir de zéro pour les fonctionnalités répétitives.
- Respecter les conventions architecturales du développeur.
- Produire du code lisible, testable et personnalisable.
- Réduire les erreurs courantes grâce à des mécanismes de sécurité cohérents.
- Permettre l'ajout progressif d'autres technologies et fonctionnalités.

## 10. Hors objectifs initiaux

- Héberger les comptes, les secrets ou les jetons des applications clientes.
- Remplacer un fournisseur d'identité hébergé.
- Prendre en charge tous les langages et frameworks dès la première version.
- Déduire parfaitement une architecture personnalisée sans intervention humaine.
- Réécrire automatiquement l'architecture métier d'une application existante.
- Générer une application frontend complète.

## 11. Indicateurs de réussite

- Les combinaisons annoncées comme compatibles sont couvertes par des tests.
- Les trois contextes (dossier vide, projet initialisé, application existante) sont traités de façon fiable dans la stack du MVP.
- Les deux architectures initiales produisent un code fonctionnel.
- Les commandes ajoutent une fonctionnalité et ses seuls prérequis nécessaires.
- Aucun fichier existant n'est écrasé sans aperçu et validation explicite.
- Les générations successives restent cohérentes grâce au manifeste.
- Le code généré contient des tests et une documentation permettant son utilisation et sa maintenance.

## 12. Documents associés

- `docs/product/mvp.md` — périmètre fonctionnel et critères d'acceptation de la première version.
- `docs/architecture/architecture-conventions.md` — responsabilités des couches, règles d'erreurs et principes de dépendance.

Les détails du moteur de génération, de la CLI, des modèles de données, des contrats d'intégration et des tests seront précisés dans les prochains documents de conception technique.
