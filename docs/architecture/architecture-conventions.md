# AuthBlueprint — Architecture et conventions

**Version documentaire :** 1.2 (document) · baseline active 3.0  
**Statut :** conventions validées pour le MVP

> **Périmètre.** Ce document décrit l'**architecture et les conventions du code généré dans le projet cible**, ainsi que les responsabilités de ses couches. Il ne décrit pas l'architecture interne de la CLI : celle-ci est définie par les [décisions d'architecture CLI v1.0](../specifications/cli-architecture-decisions-v1.0.md) (quatre couches `presentation`, `application`, `domain`, `infrastructure` et bootstrap séparé). Les variantes JavaScript/TypeScript et CommonJS/ESM ci-dessous concernent le code généré ; la CLI elle-même reste JavaScript/CommonJS pour la première version (D1 et D12).

## 1. Architectures prises en charge

Deux organisations sont prises en charge :
- **Layered** : les fichiers sont regroupés par couche ;
- **Feature-based** : les fichiers sont regroupés par fonctionnalité, puis par couche.

Le développeur peut personnaliser les noms et chemins, mais les responsabilités logiques des couches doivent être conservées.

## 2. Structure Layered

```text
src/
  config/
  errors/
  middlewares/
  integrations/
  controllers/
  services/
  repositories/
  helpers/
  builders/
  rules/
  validators/
  utils/
  lib/
```

## 3. Structure Feature-based

```text
src/
  config/
  errors/
  middlewares/
  integrations/
  lib/
  modules/
    auth/
      controllers/
      services/
      repositories/
      helpers/
      builders/
      rules/
      validators/
      utils/
```

## 4. Responsabilités des couches

### Controllers
- Frontière HTTP.
- Extraient les données de la requête.
- Appellent le service correspondant.
- Construisent ou transmettent la réponse HTTP selon le format standard.
- Ne contiennent pas les règles métier.

### Services
- Orchestration d'un cas d'utilisation.
- Coordonnent helpers, repositories, rules, builders, utils et integrations.
- Interdiction stricte de contenir des structures conditionnelles `if`, `else` ou `switch` pour prendre une décision métier.
- Les services restent des orchestrateurs : ils coordonnent les composants responsables et ne portent pas eux-mêmes les règles métier.
- Ils n'appellent pas directement un autre service.
- L'orchestration séquentielle est autorisée.
- Toute branche métier est déléguée au composant responsable (`rules`, `helpers` ou autre composant adapté).
- Les contrôles purement techniques (gestion d'erreurs, résultats ou valeurs optionnelles) ne doivent pas réintroduire de décision métier dans le service ; ils sont placés dans un composant adapté lorsque cela est nécessaire.

### Repositories
- Accès à la base de données uniquement.
- Pas de règles métier.
- Un repository n'appelle pas un autre repository.

### Validators
- Validation de forme et de conformité des `body`, `params` et `query`.
- Bibliothèque : Joi.
- Pas de vérification métier nécessitant une interrogation DB.

### Rules
- Vérifient une règle métier à partir des données reçues.
- N'appellent pas d'autres couches.
- N'accèdent ni à la base ni à des services externes.
- Signalent les violations via le système d'erreurs centralisé.

### Helpers
- Opérations cohérentes qui allègent l'orchestration des services.
- Peuvent appeler rules, repositories, builders, utils, integrations et autres helpers.
- Pas de cycles ni de chaînes d'appels profondes.

### Builders
- Assemblent des données déjà préparées pour la persistance ou une opération ciblée.
- Ne réalisent ni traitement métier ni sanitization.

### Utils
- Fonctions techniques réutilisables, par exemple hash, verifyHash, génération JWT et fonctions de transformation génériques.

### Integrations
- Adaptateurs de fournisseurs externes.
- Le métier ne dépend pas directement d'un fournisseur concret.
- SMTP est le premier adaptateur e-mail du MVP.

### Config
- Lecture et validation centralisées de la configuration.
- Aucun accès direct à `process.env` en dehors du module de configuration.

### Errors
- `AppError`, normalisation, factories, codes stables par domaine et fonctions d'erreur.
- Le statut HTTP et le code applicatif sont distincts.

### Middlewares
- Middleware de validation.
- Middleware de normalisation des erreurs.
- Middleware global de gestion des erreurs.
- Autres middlewares uniquement lorsqu'une fonctionnalité les exige.

### Lib
- Infrastructure partagée ne relevant pas d'une couche métier, par exemple logger.

## 5. Graphe de dépendances

- Les dépendances doivent rester acycliques.
- Aucun cycle entre modules/couches.
- Les repositories ne se coordonnent pas entre eux.
- Les services ne s'appellent pas entre eux.
- Les règles métier restent indépendantes des accès DB et des fournisseurs externes.
- Les dépendances doivent aller vers des abstractions stables et des responsabilités plus élémentaires.

## 6. Nommage

### Dossiers
Les noms de couches sont au pluriel :

```text
controllers/
services/
repositories/
validators/
helpers/
builders/
rules/
utils/
middlewares/
integrations/
```

### Fichiers
Format : `nomFonctionnel.nomCouche.js`, avec le nom de la couche au singulier.

```text
auth.controller.js
auth.service.js
auth.repository.js
auth.validator.js
auth.helper.js
auth.builder.js
auth.rule.js
auth.middleware.js
```

- Les fichiers utilisent des noms fonctionnels en minuscules/camelCase selon le nom fonctionnel.
- Le suffixe de couche est au singulier.
- Extensions : `.js` ou `.ts` selon le langage du projet.
- Ne pas utiliser `authController.js` comme convention par défaut.

## 7. Langage et modules

Pour un dossier vide :
- JavaScript par défaut ;
- CommonJS par défaut.

TypeScript et ESM restent pris en charge comme choix explicites et pour les projets existants. La CLI doit détecter les conventions d'un projet existant lorsque possible et éviter de convertir le système de modules sans demande explicite.

## 8. Validation des requêtes

Le middleware Joi de référence :
- reçoit un schéma et une source (`body` par défaut) ;
- appelle `schema.validate(req[source], { convert: true, abortEarly: true, stripUnknown: false })` ;
- transmet la première erreur avec `next(errors.validationError(error.details[0].message))` ;
- réinjecte la valeur validée dans `req[source]` ;
- redéfinit `req.query` avec `Object.defineProperty` sous Express 5 ;
- ne construit pas de réponse HTTP.

La valeur `source` doit être validée contre la liste autorisée `body`, `params`, `query`.

## 9. Gestion des erreurs

Le middleware global est l'unique frontière de traduction en HTTP.

Enveloppe de production :

```json
{
  "success": false,
  "statusCode": 401,
  "message": "Invalid credentials",
  "data": null
}
```

En développement, une propriété `debug` peut être ajoutée :

```json
{
  "debug": {
    "code": "AUTH_INVALID_CREDENTIALS",
    "timestamp": "2026-12-14T18:00:00.000Z",
    "path": "/api/v1/auth/login",
    "stack": "..."
  }
}
```

Règles :
- messages publics sans détail technique ;
- codes applicatifs stables ;
- aucune stack trace, requête SQL ou donnée secrète en production ;
- `statusCode` correspond au statut HTTP réel ;
- `data` vaut `null` pour les erreurs dans la convention initiale.

## 10. Réponses de succès

```json
{
  "success": true,
  "statusCode": 200,
  "message": "Operation completed successfully",
  "data": null
}
```

Les quatre propriétés sont obligatoires dans toute réponse JSON de succès. `message` ne peut pas être omis. `data` peut être `null` ou contenir les données pertinentes. Une réponse HTTP `204` ne peut pas transporter cette enveloppe.

## 11. Routes

Préfixe par défaut : `/api/v1/auth`.

Le préfixe est configurable. Les routes MVP sont décrites dans [`../product/mvp.md`](../product/mvp.md).

## 12. Logging

- Pino est le logger par défaut.
- Interface centralisée : `src/lib/logger.js`.
- Logs structurés JSON.
- Niveau configurable par environnement.
- Masquage des mots de passe, OTP, tokens, secrets et autres données d'authentification.
- Aucun `console.log` dans le code applicatif généré.
- Une sortie lisible en développement peut être fournie sans changer la structure logique des événements.

## 13. Génération et protection des fichiers

| État | Action |
|---|---|
| Fichier absent | Générer |
| Fichier identique au contenu attendu | Ne rien faire |
| Fichier différent, aucune modification manuelle détectée | Montrer un aperçu et demander confirmation |
| Fichier modifié manuellement | Préserver ; confirmation explicite avant toute modification |
| Fichier supprimé manuellement | Ne pas recréer sans confirmation |

Le manifeste local conserve des identifiants logiques stables, les chemins, dépendances et empreintes nécessaires à la détection des changements.

Aucune mise à jour ne doit écraser silencieusement une personnalisation. Les modifications doivent être explicites et traçables.

## 14. Tests

Chaque fonctionnalité générée doit inclure ses tests. Les tests doivent être placés conformément à la convention détectée ou choisie par le projet cible. Jest est le framework par défaut ; sa configuration est adaptée au langage et au système de modules détectés.


## 15. Périmètre des composants générés et gestion CLI

Le catalogue canonique des fonctionnalités du MVP est défini dans [MVP §3.1](../product/mvp.md#31-catalogue-canonique-des-fonctionnalités) : `registration`, `email-verification` (opérations `verify-otp` et `resend-otp`), `login` et `refresh`. La décision est enregistrée par l'[ADR-034](technical-decisions.md#adr-034--catalogue-fonctionnel-mvp).

Les composants d'authentification générables dans le MVP correspondent exclusivement à ce catalogue. Les commandes CLI `remove` et `update` gèrent les composants déjà générés ; elles ne constituent pas des fonctionnalités d'authentification supplémentaires.

Aucun composant de `password-reset`, `two-factor-authentication` ou rate limiting ne doit être généré comme fonctionnalité MVP. Ce document ne redéfinit pas le catalogue : il renvoie au MVP comme source canonique.

## 16. Historique documentaire

- **1.1 :** clarification de l'interdiction stricte des branches métier dans les services ; framework Jest fixé par défaut ; harmonisation avec les décisions de sécurité et de session du MVP.
- **1.2 :** précision du périmètre des composants générés et de la gestion CLI (`remove`, `update`).
- **Baseline active 3.0 :** promotion dans `docs/architecture/`, ajout du périmètre de responsabilité (code généré vs CLI) et renvoi au catalogue canonique du MVP.
