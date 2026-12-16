# AuthBlueprint — Historique documentaire

## Version 1.2 — 2026-12-16

Ajout de la documentation interne et adaptation du protocole de mise à jour au dépôt.

### Modifications principales
- Protocole interne adapté : workflow d'intégration `develop` → `staging` → `main`, version documentaire, convention de commits, règles du changelog et checklist de mise à jour pointant vers les documents propriétaires réels.
- Procédure de release logicielle (SemVer, `package.json`, tag) conservée en annexe, à activer au début de l'implémentation.
- Convention de commits unifiée dans `CONTRIBUTING.md` (types `perf` inclus) avec renvoi vers le protocole interne pour l'intégration et la release.
- Documentation interne ajoutée à l'index de `docs/README.md`.

### Documents
Les six documents de cadrage sont conservés ; leurs en-têtes et l'index passent en version documentaire 1.2.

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
- ADR-010 et ADR-019 conservés et marqués comme remplacés par ADR-028 et ADR-030, sans réécriture d'un ADR accepté.

### Documents
Les six documents v1.0 ont été conservés et mis à jour. Aucun des six n'a été reconstruit.
