# AuthBlueprint — Vision

**Version documentaire :** 1.2 (document) · baseline active 3.0  
**Statut :** cadrage consolidé — décisions de conception validées  
**Périmètre :** vision produit et principes directeurs

## 1. Vision

AuthBlueprint est une CLI et un générateur de code source distribués via npm. Il aide les développeurs à intégrer progressivement une authentification dans leurs applications Node.js en générant du code lisible, maintenable et appartenant entièrement au projet cible.

**Promesse produit :** “Your stack. Your architecture. Your authentication.”

AuthBlueprint n'est pas un service d'authentification hébergé et n'impose pas de dépendance runtime propriétaire. Il génère du code dans le dépôt du développeur ; ce code devient la responsabilité et la propriété du projet qui l'utilise.

## 2. Problème à résoudre

La mise en place d'une authentification exige de coordonner plusieurs responsabilités : validation des entrées, persistance, hachage des mots de passe, OTP, JWT, sessions, envoi d'e-mails, gestion des erreurs et tests. Les implémentations manuelles sont souvent répétitives et peuvent devenir incohérentes.

AuthBlueprint vise à accélérer cette mise en place sans enfermer le développeur dans une architecture opaque ou dans un service externe.

## 3. Principes produit

1. **Code détenu par le développeur.** Le code généré est présent dans le projet et peut être lu, modifié et maintenu indépendamment d'AuthBlueprint.
2. **Génération incrémentale.** L'outil ne génère que la fonctionnalité demandée et les prérequis qui lui manquent.
3. **Respect du projet existant.** AuthBlueprint détecte autant que possible la structure et les conventions déjà en place.
4. **Pas d'écrasement silencieux.** Les fichiers existants et les modifications manuelles sont protégés.
5. **Architecture explicite.** Les responsabilités des couches sont définies et les dépendances restent acycliques.
6. **Configuration centralisée.** Les variables d'environnement sont lues et validées à un point unique.
7. **Extensibilité sans promesse prématurée.** Les adaptateurs et conventions doivent permettre des évolutions ultérieures sans prétendre que toutes les intégrations sont disponibles dès le MVP.

## 4. Utilisateurs visés

Développeurs Node.js qui souhaitent :
- initialiser une base d'authentification dans un nouveau projet ;
- ajouter l'authentification à une application Express existante ;
- choisir JavaScript ou TypeScript et CommonJS ou ESM ;
- conserver la maîtrise du code et de l'architecture générés.

## 5. Expérience cible

AuthBlueprint doit pouvoir intervenir dans trois contextes :
- dossier vide : initialiser un socle de projet ;
- projet Node.js existant : détecter l'environnement et les conventions ;
- application Express existante : intégrer les composants nécessaires sans réorganiser arbitrairement le projet.

La détection automatique est privilégiée. Une question est posée lorsque plusieurs interprétations plausibles subsistent, par exemple plusieurs lockfiles ou une configuration ambiguë.

## 6. Modèle de produit et frontière runtime

- Distribution : package npm et CLI.
- AuthBlueprint intervient pendant la génération et les mises à jour.
- Le runtime de l'application cible exécute le code généré et les dépendances open source choisies.
- Aucun service AuthBlueprint hébergé n'est requis en production.
- Le MVP ne doit pas introduire de bibliothèque runtime AuthBlueprint obligatoire.

## 7. Critères de réussite

Le produit est réussi si un développeur peut :
1. détecter ou sélectionner correctement le contexte de son projet ;
2. générer une fonctionnalité d'authentification isolée et ses prérequis ;
3. comprendre les fichiers et responsabilités produits ;
4. exécuter les migrations et tests générés ;
5. personnaliser le code sans que les générations ultérieures détruisent ses changements.

## 8. Catalogue fonctionnel du MVP

Le catalogue de fonctionnalités d'authentification livré dans le MVP comprend exactement :

1. `registration` ;
2. `email-verification`, qui expose les opérations `verify-otp` et `resend-otp` ;
3. `login` ;
4. `refresh`.

`verify-otp` et `resend-otp` sont des opérations de `email-verification`, et non des fonctionnalités autonomes. `password-reset`, `two-factor-authentication` et le rate limiting sont hors du catalogue MVP. Les commandes de gestion de la CLI (`remove` et `update`) ne sont pas des fonctionnalités d'authentification et restent disponibles dans la première version de la CLI.

La source canonique du catalogue est [MVP §3.1](mvp.md#31-catalogue-canonique-des-fonctionnalités).

## 9. Hors vision immédiate

Les éléments suivants ne sont pas des engagements du MVP :
- service d'authentification hébergé ;
- prise en charge officielle de plusieurs bases de données ;
- génération de toutes les fonctionnalités avancées de gestion de compte ;
- révocation complète et gestion avancée des sessions ;
- migration automatique et destructive d'une architecture existante.

## 10. Historique documentaire

- **1.1 :** aucune modification de la vision produit ; mise à jour de version pour alignement avec les décisions techniques et le périmètre MVP consolidés.
- **1.2 :** ajout du catalogue fonctionnel du MVP (section 8).
- **Baseline active 3.0 :** promotion dans `docs/product/` et reclassement des sections sans changement de contenu.
