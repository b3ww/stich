# Stich — outils à développer

Rappel du principe : **l'IA décide, le code exécute**. Chaque ligne ci-dessous est un outil
déclaré au modèle (nom + description + schéma JSON des paramètres) et implémenté dans le code,
idéalement regroupé par domaine dans un serveur MCP.

Légende du niveau de risque :
- 🟢 lecture seule, exécuté directement
- 🟠 modifie quelque chose, exécuté directement mais journalisé
- 🔴 action sensible : passe par `request_approval` (validation de Basile sur Discord) avant exécution

---

## 0. Cœur de l'agent (à coder soi-même, pas de MCP)

| Outil | Rôle | Risque |
|---|---|---|
| `ask_user(question, options?)` | Pose une question à Basile sur Discord, met la boucle en pause, reprend à la réponse | 🟢 |
| `request_approval(action, details)` | Demande un ✅ / ❌ avant une action 🔴 (mêmes mécanismes de pause/reprise) | 🟢 |
| `memory_read(section)` | Lit le profil / les projets / les préférences (fichiers Markdown) | 🟢 |
| `memory_update(section, content)` | Met à jour la mémoire long terme | 🟠 |
| `routine_create(name, cron, prompt, channel)` | Crée une tâche planifiée (ex. veille d'offres d'emploi) | 🟠 |
| `routine_list()` / `routine_delete(id)` | Gère les routines | 🟢 / 🟠 |
| `project_create(name, description)` | Crée un projet : entrée en mémoire + catégorie Discord + dossier de fichiers | 🟠 |

## 1. Discord — interface et contrôle du serveur

Le bot est à la fois **le canal de discussion** et **un outil** : Stich administre un serveur
Discord dédié, une **catégorie par projet**, des **salons par sujet**.

| Outil | Rôle | Risque |
|---|---|---|
| `discord_send(channel, message, files?)` | Envoie un message (ou un fichier) dans un salon | 🟢 |
| `discord_read_history(channel, limit)` | Relit les derniers messages d'un salon | 🟢 |
| `discord_list_structure()` | Liste catégories, salons et permissions | 🟢 |
| `discord_create_category(name)` | Crée une catégorie (= un projet) | 🟠 |
| `discord_create_channel(name, category, topic?)` | Crée un salon dans une catégorie | 🟠 |
| `discord_rename_channel` / `discord_archive_channel` | Range un salon (archive = déplacer dans une catégorie « Archives » en lecture seule) | 🟠 |
| `discord_create_invite(channel?, max_uses, expires)` | Génère un lien d'invitation pour un pote | 🔴 |
| `discord_grant_access(user, channel, level)` | Donne à un membre **exactement** les droits voulus sur un salon (`read` ou `write`) via les *permission overwrites* | 🔴 |
| `discord_revoke_access(user, channel)` | Retire ces droits | 🟠 |

Permissions du bot à prévoir : *Manage Channels*, *Manage Roles*, *Create Instant Invite*,
*Send Messages*, *Attach Files*, *Read Message History*.

Pour inviter un pote, le flux ressemble à ceci : tu dis « invite Paul sur le salon #appart en
écriture », Stich appelle `discord_create_invite` puis, quand Paul a rejoint le serveur,
`discord_grant_access(Paul, #appart, write)`. Par défaut, un nouveau membre ne voit rien
(rôle `@everyone` sans `View Channel`).

⚠️ À coder côté code, pas côté IA : **qui a le droit de demander quoi à Stich**. Un pote
invité ne doit pas pouvoir lui demander de lire tes mails ou de toucher au cluster. Chaque
message entrant porte l'ID de son auteur, et ton code filtre la liste des outils proposés au
modèle selon cet auteur (Basile = tout, invité = discussion seulement).

## 2. Gestionnaire de fichiers

Besoin : un stockage que Stich contrôle **et** auquel tu accèdes facilement (téléphone, PC).
Choix : **iCloud Drive**, derrière une interface pour pouvoir brancher un autre fournisseur.

```ts
interface StorageProvider {
  list(path: string): Promise<Entry[]>;
  search(query: string): Promise<Entry[]>;
  read(path: string): Promise<Buffer>;
  write(path: string, data: Buffer): Promise<void>;
  move(src: string, dst: string): Promise<void>;
  mkdir(path: string): Promise<void>;
  trash(path: string): Promise<void>;
  shareLink?(path: string, expires?: Date): Promise<string>; // optionnel : tous ne savent pas faire
}
```

Les outils `files_*` ne parlent qu'à cette interface. Un fournisseur se choisit dans la config ;
une capacité optionnelle absente (ex. `shareLink`) retire simplement l'outil correspondant de la
liste envoyée au modèle.

⚠️ iCloud Drive n'a **pas d'API publique** pour un serveur. Trois façons de l'adapter :

| Adaptateur | Principe | Limites |
|---|---|---|
| `LocalFolderProvider` sur un Mac | Stich tourne sur un Mac connecté à ton compte ; iCloud Drive est un simple dossier (`~/Library/Mobile Documents/com~apple~CloudDocs`) | Le plus fiable, mais impose un Mac allumé ; fichiers « optimisés » à télécharger avant lecture (`brctl download`) |
| `RcloneProvider` (backend iCloud Drive de rclone) | Fonctionne sur le VPS Linux | Non officiel ; la session expire et demande une ré-authentification 2FA régulière |
| `PyiCloudProvider` (pyicloud) | Bibliothèque Python non officielle | Même fragilité 2FA, peut casser quand Apple change son API |

Pas de lien de partage iCloud via ces adaptateurs : `files_share_link` sera indisponible avec
iCloud, `files_send` (envoi direct sur Discord) le remplace.

Autres fournisseurs branchables plus tard sur la même interface : Nextcloud (WebDAV),
Google Drive, S3/MinIO, dossier local.

| Outil | Rôle | Risque |
|---|---|---|
| `files_list(path)` | Liste un dossier | 🟢 |
| `files_search(query)` | Cherche par nom (puis plus tard par contenu) | 🟢 |
| `files_read(path)` | Lit un fichier texte / extrait le texte d'un PDF | 🟢 |
| `files_send(path, channel)` | Envoie le fichier sur Discord (« sors-moi mon contrat de bail ») | 🟢 |
| `files_write(path, content)` / `files_upload(path, url_or_attachment)` | Crée ou range un fichier (ex. une pièce jointe Discord ou mail) | 🟠 |
| `files_move(src, dst)` / `files_mkdir(path)` | Organise | 🟠 |
| `files_share_link(path, expires)` | Crée un lien de partage (si le fournisseur le permet) | 🔴 |
| `files_delete(path)` | Met à la corbeille | 🔴 |

## 3. Agent de code + GitHub

| Outil | Rôle | Risque |
|---|---|---|
| `run_coding_agent(repo, task, branch?)` | Lance un agent de code (Claude Code en mode non interactif, Codex CLI, Aider…) dans un clone isolé, en tâche de fond | 🟠 |
| `coding_agent_status(job_id)` / `coding_agent_cancel(job_id)` | Suit ou arrête un job | 🟢 / 🟠 |
| `github_list_prs(repo, state)` | Liste les PR | 🟢 |
| `github_get_pr(repo, number)` | Diff, commentaires, statut CI | 🟢 |
| `github_comment_pr(repo, number, body)` | Commente / review | 🟠 |
| `github_create_pr(repo, branch, title, body)` | Ouvre une PR (après le travail de l'agent) | 🟠 |
| `github_list_issues` / `github_create_issue` | Gère les issues | 🟢 / 🟠 |
| `github_merge_pr(repo, number)` | Merge | 🔴 |

À ne pas recoder : GitHub publie un serveur MCP officiel qui couvre la partie `github_*`.
Ce que tu codes vraiment, c'est `run_coding_agent` : le conteneur isolé, le token GitHub à
droits limités, la récupération du résumé et la notification Discord à la fin.

## 4. Kubernetes

| Outil | Rôle | Risque |
|---|---|---|
| `k8s_list_contexts()` | Liste les clusters accessibles | 🟢 |
| `k8s_get(context, kind, namespace?, name?)` | Liste / lit des ressources | 🟢 |
| `k8s_describe(...)` / `k8s_events(...)` | Diagnostic | 🟢 |
| `k8s_logs(context, pod, container?, since?)` | Lit les logs | 🟢 |
| `k8s_rollout_restart(context, deployment)` | Redémarre un déploiement | 🔴 |
| `k8s_scale(context, deployment, replicas)` | Scale | 🔴 |
| `k8s_apply(context, manifest)` | Applique un manifeste (afficher le diff d'abord) | 🔴 |
| `k8s_delete(context, kind, name)` | Supprime | 🔴 |

Des serveurs MCP Kubernetes communautaires existent : à évaluer avant de coder. Dans tous les
cas, donne à Stich un **ServiceAccount à droits limités** par cluster, pas ton kubeconfig admin.

## 5. Mails

| Outil | Rôle | Risque |
|---|---|---|
| `mail_search(query, since?)` | Cherche des mails | 🟢 |
| `mail_read(id)` | Lit un mail / un fil | 🟢 |
| `mail_get_attachment(id, name)` | Récupère une pièce jointe (→ `files_upload`) | 🟢 |
| `mail_draft(to, subject, body, reply_to?)` | Prépare un brouillon | 🟠 |
| `mail_send(draft_id)` | Envoie | 🔴 |
| `mail_label` / `mail_archive` | Range la boîte | 🟠 |

Gmail : API Gmail (OAuth) plutôt qu'IMAP/SMTP, pour les recherches et les libellés.

## 6. Agenda Apple (iCloud)

iCloud expose les calendriers en **CalDAV** (`caldav.icloud.com`), avec un **mot de passe
d'application** généré sur appleid.apple.com.

| Outil | Rôle | Risque |
|---|---|---|
| `calendar_list_calendars()` | Liste les calendriers | 🟢 |
| `calendar_list_events(from, to, calendar?)` | Lit l'emploi du temps | 🟢 |
| `calendar_find_free_slots(from, to, duration)` | Trouve des créneaux libres | 🟢 |
| `calendar_create_event(...)` | Ajoute un événement | 🟠 |
| `calendar_update_event(id, ...)` | Modifie | 🟠 |
| `calendar_delete_event(id)` | Supprime | 🔴 |

---

## Ordre de développement proposé

1. **Cœur** : boucle d'agent + `ask_user` + `request_approval` + mémoire + bot Discord (simple discussion).
2. **Discord admin** : catégories, salons, invitations, permissions + filtrage par utilisateur.
3. **Fichiers** : interface `StorageProvider` + adaptateur iCloud + outils `files_*`.
4. **Agenda** puis **mails** (lecture d'abord, envoi ensuite).
5. **Routines** (cron) — la veille d'offres d'emploi devient possible ici.
6. **Agent de code + GitHub**.
7. **Kubernetes**.
