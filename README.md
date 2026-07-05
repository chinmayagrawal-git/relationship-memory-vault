# Relationship Memory Vault

A small, local-first system that keeps one honest, current picture of every
relationship you're accountable for — clients, accounts, contacts — without
you having to hold it all in your head.

It reads what came in (calls, emails), routes each item to the right entity,
and writes it into a plain-text [Obsidian](https://obsidian.md) vault you own.
A scheduled run leaves you a single daily brief. Nothing leaves the vault on
its own; every write is one-directional and auditable.

> This is a working proof of concept and a reference implementation, not a
> product. The sample vault is synthetic. One entry (`Anurag-Acharya`) is
> backed by a real call actually pulled from the live Fireflies API — kept as
> proof the pipeline runs end to end on live data — with the personal details
> masked.

## Why

If you run many relationships at once, the current state of each — what's open,
what changed, who's warm — ends up smeared across a call tool, your inbox, a
CRM, chat, and your memory. Before every touchpoint you rebuild that picture
from scratch. This is the thing that rebuilds it for you and keeps it current,
so the file is what's up to date, not your head.

## How it works

```
calls (Fireflies)  ─┐
email (Gmail)      ─┼─▶  match to the right entity  ─▶  write into the vault  ─▶  one daily brief
                    ┘        (domain, or exact                (one direction,
                             email for personal                 append-only)
                             contacts)
```

- **`fireflies_sync.py`** — pulls recent transcripts, routes each to an entity
  by participant email domain (with an exact-email fallback for personal
  contacts on shared providers like Gmail), and appends a call summary to that
  entity's `## Call Log`. Also writes a per-call file into a `Calls/` subfolder,
  wikilinked back to the entity so Obsidian's graph view shows the edge.
- **`gmail_sync.py`** — the same idea for email: matches sender/recipient domain
  to an entity, appends to `## Email Log`, writes a per-email file. Swap Gmail
  for Outlook/Graph by replacing the fetch layer; routing/append is unchanged.
- **`daily_brief.py`** — orchestrates both, scans every entity file for open
  issues and dormancy (no contact past a threshold), writes a dated brief into
  `_Daily-Brief/`, and emails it to you. Swap the email step for Slack/Teams by
  replacing `send_brief_email`.

### Scheduling

The daily run is meant to be triggered on a cadence by a **Claude cowork scheduler** — an agent runtime that wakes on a schedule, runs `daily_brief.py`, and can act on what it finds — rather than a plain OS cron job. Keeping the scheduler an agent (not just a timer) is deliberate: it puts the orchestration layer next to the vault and leaves room for the agent to do more than run a script, which is where [`ROADMAP.md`](./ROADMAP.md) picks up. Any scheduler works if you only want the sync — swap in cron/launchd/Task Scheduler — but the agent-scheduler is the intended setup.

### Design notes

- **One-directional writes.** The vault is the source of truth; the scripts only
  ever read a source and write into the vault. It's auditable, cheap to verify,
  and safe to run unattended.
- **Built for a real API, not a clean one.** The live Fireflies response doesn't
  match its own docs — participants come back as flat strings (not objects),
  action items as one newline-joined blob (not a list), dates as epoch millis
  (not `YYYY-MM-DD`). The `normalize_*` functions handle both the documented and
  the observed shapes, so it keeps working when the source drifts.
- **Runs with or without keys.** With `FIREFLIES_API_KEY` set, it pulls live
  data. Without it, it falls back to `fixtures/fireflies_mock_response.json`,
  shaped exactly like the live GraphQL response, so the routing/append logic is
  identical either way.
- **Local-first.** Plain markdown on your machine. The graph comes free from
  real `[[wikilinks]]` between entities, calls, emails, and products.

## Quickstart

```bash
pip install -r requirements.txt
cp .env.example .env        # fill in what you have; all optional to start

# Runs against the mock fixture out of the box — no keys needed:
python fireflies_sync.py

# For live Fireflies, set FIREFLIES_API_KEY in .env.
# For email sync / the emailed brief, add Google OAuth creds (see .env.example).
python daily_brief.py
```

Open `Vault1-ClientIntelligence/` as an Obsidian vault. The dashboards use the
**Dataview** plugin; the graph and templates work with core Obsidian. Suggested
community plugins: Dataview, Templater, QuickAdd, Calendar.

## What's next

Ingestion is the floor. See [`ROADMAP.md`](./ROADMAP.md) for the layer above it
— rolling re-synthesis of each entity's current state, suggested next actions,
and a visible adjudication log the agent learns from.

## Secrets

`.env`, `credentials.json`, and `token.json` are real secrets and are
gitignored — never commit them. `.env.example` is the template.
