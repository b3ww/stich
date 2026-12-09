# Stich — stack technique

Décision : **Rust partout**, dans un workspace Cargo. Le projet sert aussi de vitrine Rust.

## Principes

- **Cœur from scratch** : boucle d'agent avec pause/reprise, adaptateurs de fournisseurs écrits
  à la main (reqwest + serde), registre d'outils filtré par utilisateur, trait `StorageProvider`,
  planificateur.
- **Crates standard pour la plomberie** : SDK MCP, serenity, sqlx, kube… Pas de framework d'agent.
- **Outils en MCP, modèles interchangeables** : l'orchestrateur est le client MCP ; chaque
  adaptateur traduit le schéma des outils au format de son fournisseur.
- La latence vient du modèle, pas du code : Rust est choisi pour la fiabilité (types, erreurs
  explicites, binaires uniques) et pour la démonstration, pas pour la vitesse.

## Choix

| Besoin | Crates |
|---|---|
| Runtime async | `tokio` |
| Erreurs | `thiserror` (crates de bibliothèque), `anyhow` (binaires) |
| Sérialisation / schémas d'outils | `serde`, `serde_json`, `schemars` (JSON Schema dérivé des structs de paramètres) |
| Outils | `rmcp` (SDK MCP Rust officiel) |
| Modèles | `reqwest` + adaptateurs maison (Anthropic, API compatible OpenAI → couvre aussi Ollama / Mistral / OpenRouter, Gemini) |
| Discord | `serenity` + `poise` (commandes) |
| Base de données | PostgreSQL + `sqlx` (requêtes vérifiées à la compilation, migrations) |
| Routines / jobs | `apalis` (stockage Postgres + cron) |
| Mémoire long terme | Markdown versionné dans `memory/` |
| Fichiers | `rclone rcd` (adaptateur iCloud Drive, API HTTP) derrière le trait `StorageProvider` |
| Agenda | CalDAV iCloud : `libdav` à évaluer, sinon WebDAV à la main + `icalendar` |
| Mails | API Gmail via `reqwest` + `yup-oauth2` |
| Agent de code | `bollard` (API Docker) : un conteneur par job (Claude Code headless / Codex CLI) |
| Kubernetes | `kube` + `k8s-openapi`, ServiceAccount restreint |
| Config | `figment` (fichier + variables d'environnement) |
| Observabilité | `tracing` + `tracing-opentelemetry` → Langfuse auto-hébergé (accepte OTLP) |
| Tests | `cargo test`, faux fournisseur de modèle scripté, `wiremock` pour les API HTTP, `insta` pour les snapshots |
| Déploiement | images Docker multi-stage, Docker Compose sur le VPS (nginx-proxy existant), CI GitHub Actions (`fmt`, `clippy`, tests) |

## Structure

```
stich/
├─ Cargo.toml              # workspace
├─ crates/
│  ├─ core/                # boucle, pause/reprise, registre d'outils, permissions
│  ├─ providers/           # adaptateurs anthropic / openai-compatible / gemini
│  ├─ storage/             # trait StorageProvider + adaptateurs
│  └─ orchestrator/        # binaire : bot Discord + planificateur + client MCP
├─ mcp-servers/
│  ├─ discord-admin/
│  ├─ files/
│  ├─ calendar/
│  ├─ mail/
│  ├─ coding-agent/
│  └─ k8s/
├─ migrations/             # sqlx
├─ memory/                 # profil + projets en Markdown
└─ docs/
```

## Points d'attention

- Les traits avec `async fn` utilisés en `dyn` (ex. `Box<dyn StorageProvider>`,
  `Box<dyn ModelProvider>`) demandent `async-trait` ou un retour `Pin<Box<dyn Future>>`.
- CalDAV et Gmail ont un écosystème Rust plus maigre qu'en TypeScript : prévoir du code à la main.

## Questions ouvertes

- Où tourne Stich : VPS (iCloud via rclone, 2FA à renouveler) ou Mac toujours allumé
  (iCloud Drive comme dossier local) ?
