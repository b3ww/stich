# Stich

Assistant personnel IA de Basile, piloté depuis Discord. Projet perso **et vitrine pour les
recruteurs** : l'architecture et les choix doivent être visibles et expliqués (README, docs).

Langue de travail : français.

## Documents de référence

- `docs/tools.md` — liste des outils à développer, niveaux de risque, ordre de développement
- `docs/stack.md` — stack Rust, crates, structure du workspace
- `docs/conversations.md` — persistance et reprise des conversations

## Décisions prises (ne pas rouvrir sans raison)

- **Rust partout** (workspace Cargo). Choix confirmé après avoir pesé TypeScript.
- **Cœur from scratch** : boucle d'agent avec pause/reprise (`ask_user`, `request_approval`),
  adaptateurs de fournisseurs écrits à la main (reqwest + serde), registre d'outils filtré par
  utilisateur. Pas de LangChain ni de framework d'agent.
- **Outils en serveurs MCP** (`rmcp`), l'orchestrateur est le client MCP → n'importe quel modèle
  avec tool calling. Format de messages interne, indépendant du fournisseur.
- **Discord** = interface + outil : Stich administre un serveur (une catégorie par projet, des
  salons par sujet, invitations et droits par salon pour des amis). Les invités n'ont accès
  qu'à la discussion : le filtrage des outils par auteur est fait dans le code.
- **Fichiers** : iCloud Drive derrière le trait `StorageProvider` (adaptateur rclone), autres
  fournisseurs branchables (Google Drive, Nextcloud…).
- **Agenda** : iCloud via CalDAV. **Mails** : API Gmail. **Agent de code** : CLI externe
  (Claude Code / Codex / Gemini CLI) dans un conteneur Docker par job.
- **Modèles** : pas de paiement à l'usage. Ollama Cloud Pro (forfait) en prod, Ollama local +
  clé gratuite AI Studio pour le dev. L'abonnement Gemini étudiant ne donne pas de clé API.

## Environnements

- **Dev** : Mac M3 Pro, 18 Go. Postgres en docker compose, Ollama local (modèles 7–14B),
  bot et serveur Discord de test séparés.
- **Prod** : VPS « poupette » (2 vCPU, 3,8 Go RAM, pas de swap, docker nginx-proxy +
  acme-companion sur le réseau `web`). Ne jamais compiler sur le VPS : images construites
  dans GitHub Actions et poussées sur GHCR. Observabilité légère (pas de Langfuse
  auto-hébergé), un seul job d'agent de code à la fois avec limite mémoire.

## Questions ouvertes

- Où tourne l'accès iCloud en prod : VPS via rclone (2FA à renouveler) ou Mac toujours allumé.

## Prochaine étape

Initialiser le workspace Cargo et coder le cœur : boucle d'agent, un adaptateur
OpenAI-compatible (Ollama), un faux fournisseur scripté pour les tests, `ask_user` avec
pause/reprise, puis le bot Discord minimal.
