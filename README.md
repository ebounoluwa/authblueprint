# AuthBlueprint

Un générateur de code d'authentification universel qui s'adapte à votre pile technologique, à votre framework et à votre architecture logicielle.

> **Your stack. Your architecture. Your authentication.**

## Principe

AuthBlueprint est une CLI qui génère, directement dans votre backend existant ou dans un nouveau projet, des modules d'authentification lisibles, testables et personnalisables. Il ne remplace pas votre architecture : il s'y intègre et produit du code que vous maîtrisez, sans dépendance à un service hébergé en production.

- Génération à la demande, fonctionnalité par fonctionnalité.
- Respect de votre stack, de vos conventions et de vos chemins.
- Génération incrémentale et traçable via un manifeste local.
- Aucun écrasement silencieux de votre code.

## Périmètre initial

- JavaScript et TypeScript
- Node.js, Express, Prisma, PostgreSQL
- CommonJS et ES Modules
- Architectures Layered et Feature-based
- Parcours : inscription → vérification e-mail par OTP → connexion → renouvellement de l'access token

## Documentation

- [Index de la documentation](docs/README.md)

### Produit

- [Vision produit](docs/product/vision.md)
- [Périmètre du MVP](docs/product/mvp.md)

### Architecture

- [Architecture et conventions](docs/architecture/architecture-conventions.md)

### Décisions

- [Décisions techniques (ADR)](docs/decisions/technical-decisions.md)

### Références

- [Configuration](docs/reference/configuration.md)
- [Compatibilité](docs/reference/compatibility.md)

## Contribution

Les règles de workflow Git et de mise à jour de la documentation sont décrites dans [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[MIT](LICENSE)
