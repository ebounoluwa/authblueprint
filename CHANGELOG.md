# AuthBlueprint — Historique documentaire

## Version 2.0 — 2026-12-18

Publication de la baseline documentaire CLI v1.0 et archivage de la documentation v1.2.

### Modifications principales
- Publication des spécifications normatives CLI v1.0 et de la revue finale interdocumentaire dans `docs/`.
- Remplacement strict de `docs/` : seules les spécifications CLI v1.0 et la revue finale restent actives.
- Archivage des documents produit, architecture, décisions, références, de l'ancienne spécification CLI v0.3 et du rapport de revue croisée v1.2 dans `archive/docs-v1.2/`.
- Maintien du protocole interne de mise à jour comme document actif dans `docs/internal/ai-update-protocol.md`.
- Mise à jour de l'index `docs/README.md`, du README racine et des liens de contribution.

## Version 1.2 — 2026-12-16

Clarification du catalogue fonctionnel MVP et alignement documentaire avec la spécification CLI.

### Modifications principales
- Catalogue MVP fixé à `registration`, `email-verification`, `login` et `refresh`.
- `verify-otp` et `resend-otp` explicitement définies comme opérations de `email-verification`.
- `password-reset`, `two-factor-authentication` et le rate limiting explicitement exclus du MVP.
- Distinction maintenue entre le catalogue d'authentification et les commandes CLI `remove` / `update`.
- Ajout de précisions de périmètre dans la vision, le MVP, les conventions architecturales, les décisions techniques et la compatibilité.
- Ajout de la spécification de la CLI v0.3 et du rapport de revue croisée associé.
- `configuration.md` conservé strictement inchangé en version 1.1.

## Version 1.1 — 2026-12-15

Consolidation des six documents de cadrage originaux v1.0 à partir des décisions validées depuis leur rédaction.

### Modifications principales
- Réponses anti-énumération identiques en `202` pour `POST /register` et `POST /resend-otp`.
- Contrôles DB de session et `tokenVersion` actifs dans le middleware access et l'endpoint refresh.
- Distinction entre contrôle du champ `revokedAt` (MVP) et fonctionnalité effective de logout/révocation (hors MVP).
- `lastUsedAt` conservé sans obligation de mise à jour à chaque requête.
- Interdiction stricte des branches métier `if`/`else`/`switch` dans les services.
- Paramètres Argon2id documentés ; Jest fixé comme framework de tests par défaut.
- Politique Origin précisée selon transport web cookie ou mobile JSON.
- Configuration SMTP précisée : Nodemailer, port 587/STARTTLS par défaut, port 465/TLS implicite.
- ADR-027 nettoyé : décisions validées transférées dans ADR-028 à ADR-033 ; points réellement reportés conservés comme tels.

### Documents
Les six documents v1.0 ont été conservés et mis à jour. Aucun des six n'a été reconstruit.
