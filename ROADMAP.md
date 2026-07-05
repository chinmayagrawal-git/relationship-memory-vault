# Where this goes next

The ingestion core (sync + routing + daily brief) is deliberately dumb and
one-directional. That's the right base. Everything below builds on top of it,
not instead of it, and assumes a small orchestration layer sitting *next to*
the vault (a scheduled agent) that reads it, thinks about what it sees, and
writes back — while the vault stays the source of truth.

Build them in this order, or not at all — each depends on the one before it.

### 1. Rolling overview synthesis
The agent re-reads everything under an entity's Call Log, Email Log, and Open
Issues and rewrites the **Overview** section from scratch each run — the actual
current state, not a generic summary. Only the part you read first gets kept
current; the logs underneath stay append-only.

### 2. Suggested actions
Each entity gets a `Suggested-Actions.md`: the agent's read of what should
happen next and why. You accept, edit, or reject. Nothing leaves the vault on
its own — the file is a suggestion sitting in front of you.

### 3. Adjudication as the learning substrate
Every accept / edit / reject gets logged in plain, readable markdown — not
buried in a model's weights. The next synthesis pass reads that log before it
writes. So it drifts toward your judgment *out in the open*, where you can see
every correction that shaped it and undo any of them. That's the guard against
the one real risk here: an agent that quietly learns to tell you what you want
to hear.

### On models
Everything above runs on open-weight models locally (e.g. via Ollama) under the
same local-first rule — no data has to leave your machine to get the capability.
