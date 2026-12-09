# Stich — persistance et reprise des conversations

## Principe

Les modèles sont **sans état** : à chaque appel, on renvoie **tout l'historique**. « Reprendre
une conversation », c'est donc recharger l'historique depuis la base et le renvoyer au modèle.
Le travail consiste à bien stocker cet historique et à le garder dans la fenêtre de contexte.

## 1. Un format interne, indépendant du fournisseur

On stocke **notre** format, jamais celui d'Anthropic ou d'OpenAI. L'adaptateur traduit au
moment de l'appel : une conversation commencée avec Claude peut reprendre avec GPT ou Ollama.

```rust
pub enum Role { User, Assistant }

pub enum Block {
    Text(String),
    ToolCall   { id: String, name: String, args: serde_json::Value },
    ToolResult { call_id: String, content: ToolOutput, is_error: bool },
    Attachment { file_ref: FileRef },         // fichier stocké ailleurs, référencé par id
    Summary(String),                          // résumé des vieux tours (compaction)
}

pub struct Message { role: Role, blocks: Vec<Block>, author: Option<UserId> }
```

## 2. Schéma Postgres

```sql
conversations (
  id            uuid primary key,
  channel_id    text not null,     -- salon / thread Discord, ou routine
  project       text,
  status        text not null,     -- active | waiting_user | waiting_approval | done
  pending_call  text,              -- id du tool call en attente (ask_user, request_approval)
  model         text not null,
  updated_at    timestamptz
)

messages (
  conversation_id uuid references conversations,
  seq             int,             -- ordre strict
  role            text,
  blocks          jsonb,           -- Vec<Block> sérialisé
  tokens          int,
  created_at      timestamptz,
  primary key (conversation_id, seq)
)

artifacts (                        -- gros contenus sortis de l'historique
  id uuid primary key, conversation_id uuid, kind text, content bytea or storage_path text
)
```

Un message Discord arrive → on retrouve la conversation par `channel_id` (un thread Discord =
une conversation) → on recharge `messages` → on relance la boucle.

## 3. Pause / reprise (ask_user, request_approval)

1. Le modèle renvoie un `ToolCall ask_user`.
2. On **persiste d'abord** le message assistant contenant ce `ToolCall`, puis
   `status = waiting_user`, `pending_call = <id>`, et on envoie la question sur Discord.
   La boucle s'arrête, rien ne reste en mémoire.
3. Réponse de Basile → on ajoute `ToolResult { call_id: pending_call, content: réponse }`,
   `status = active`, et on relance la boucle avec l'historique complet.

Invariant à garantir : **chaque `ToolCall` est suivi de son `ToolResult`** (les API le
rejettent sinon). Au redémarrage, un appel resté sans résultat (crash) reçoit un
`ToolResult` d'erreur « interrompu ».

## 4. Garder tout ça dans la fenêtre de contexte

| Technique | Quand |
|---|---|
| **Gros résultats d'outils hors historique** | Un mail, un PDF, des logs k8s : on stocke le contenu complet dans `artifacts`, on met dans l'historique un extrait + l'id. Le modèle relit via un outil (`artifact_read(id, range)`) s'il en a besoin |
| **Compaction** | Au-delà d'un seuil de tokens : on résume les vieux tours en un bloc `Summary` (appel modèle dédié), on garde les N derniers tours tels quels. Les messages originaux restent en base |
| **Mémoire long terme séparée** | Profil et projets (Markdown) injectés dans le prompt système à chaque appel ; ce qui doit durer au-delà de la conversation passe par `memory_update`, pas par l'historique |
| **Prompt caching** | Le début de l'historique ne change pas d'un appel à l'autre : cache Anthropic (`cache_control`) ou cache automatique OpenAI → beaucoup moins cher de tout renvoyer |
| **Pièces jointes par référence** | Images et fichiers stockés une fois, renvoyés au modèle seulement s'ils sont dans les derniers tours |

## 5. Changement de modèle en cours de route

Possible grâce au format interne, avec deux précautions dans l'adaptateur :
- les ids de tool calls sont régénérés au format attendu si besoin (cohérents entre appel et résultat) ;
- les blocs propres à un fournisseur (ex. « thinking » de Claude) ne sont pas renvoyés à un autre.
