# CLAUDE.md — PIBot (internal name: c3po)

> **Environment rules, keys & safety policies:** see [Code/CLAUDE.md](../../CLAUDE.md) — read before starting work.
> **PI key registry & security policy:** see [`../admin/keys.md`](../admin/keys.md) and [`../admin/security.md`](../admin/security.md). Do not register PI keys in `Code/.env.keys`.

RAG research assistant for the Protocol Institute corpus. Renamed **PIBot** on 2026-10-07 (was C3PO). Identity surfaces (persona, web UI, Discord handles, MCP name, bot copy) say PIBot; the plumbing keeps its `c3po` names for historical reasons (Pinecone index, KV, queue, Worker name, VM, systemd units, env vars, laptop folder, bot ids) — see [`plans/rename.md`](plans/rename.md). History (devlog, `status.md`, `meta`/`transcripts` vectors) still says C3PO, correctly.

> ## ⚠️ SECURITY INCIDENT — exposure removed, two steps still open
>
> **[`Code/devops/incidents/2026-09-09-c3po-vm-github-token-scope.md`](../../devops/incidents/2026-09-09-c3po-vm-github-token-scope.md)** —
> High. `c3po-vm.exe.xyz` held a GitHub token authenticated as the account owner with
> **admin + push on every repo the account could reach** (personal repos included),
> readable by `exedev`, the user both services run as. Found 2026-09-09 from the Humboldt
> project; no evidence of misuse.
>
> **Done 2026-09-09 (session 52):** the VM now authenticates with a fine-grained PAT scoped
> to `c3po` + `website` + `protocolized-website`, **Contents write only, no API access** —
> the daemon's `gh pr create` moved into the website repo's own workflow. Old token revoked.
> Runbook and the full findings: [`plans/vm-credential-hardening.md`](plans/vm-credential-hardening.md).
>
> **Still open:** (1) both services still run as `exedev` with passwordless sudo, so the
> new token is readable by the Discord bot — phase 2 of the runbook splits them into
> non-sudo service users; (2) the two scoped PATs above were exposed in session 53's
> transcript — **closed 2026-12-10**: both expired 2026-12-08 and were replaced (new expiry 2027-12-12). `GH_PAT` turned out to
> be the laptop's own `gh` CLI login (`gho_`), not a classic PAT: its plaintext copy was
> removed from `../.env.keys` (session 57); dropping its `delete_repo` scope is tracked in `Code/devops/status.md`.
>
> **Before touching credentials anywhere:** `Code/devops/security-policy.md` Rule 8. Three places
> claimed to hold "the" GitHub token here and all three held different values.


> **Naming (2026-10-19):** SIGs are now **Research Groups** (RG). Use that in anything people see; the `sig` plumbing (namespace, `chunk_type` `sig_*`, `sig_display`, `sync_sig.py`) keeps its name. User-visible sweep is an open TODO in `status.md` (session 62).

## Project scope and factorization

**C3PO is the AI backend.** Work here covers: Pinecone ingest pipelines, embedding, RAG query logic, the Cloudflare Worker API (`pibot.protocolized.io`), the Discord bot, and the ingest daemon.

**Front-end website work belongs elsewhere:**
- `protocol-institute/protocolized-website/` — protocolized.io (Hono + HTMX, D1, R2). Magazine posts, resource library, public-facing pages.
- `protocol-institute/website/` — protocol-institute.org (static HTML). Org pages, project listings.

When a request touches both layers — e.g. "mirror Substack images" — the right factorization is usually:
- **Ingest/pipeline logic** (fetch, enrich, embed, upsert to Pinecone) → c3po
- **Storage and serving** (R2, D1, rendered HTML routes) → protocolized-website
- **Static content updates** (project descriptions, links) → website

**Resource library ownership:** c3po is the enrichment source for all PI research content (PDFs, YouTube, etc.). protocolized-website is a downstream client — its `scripts/sync-*-resources.py` scripts pull from c3po's `sources/*/enriched_meta.json`. New content should be ingested through c3po first, not added manually to protocolized-website. See [`plans/resource-pipeline.md`](plans/resource-pipeline.md).

If a request seems to belong in a front-end project, flag it and suggest the correct folder before starting work. Don't implement front-end features here unless they are purely API surface (e.g. a new Worker endpoint that the front-end calls).

## Architecture

**→ Plan index: [`plans/README.md`](plans/README.md)** — every plan by real state (active / approved / backlog / done). Open work itself is the *Open items* list at the top of `status.md`.

**→ See [`plans/bot-ecology.md`](plans/bot-ecology.md)** for the full pubsub-swarm architecture, bot node inventory, and roadmap (Phases A–E).

**→ See [`plans/website-interface.md`](plans/website-interface.md)** for the approved design for how c3po supplies content (meeting summaries, etc.) to the website. **Key rule: c3po writes JSON only; it never writes HTML or page structure.** The website owns all rendering. Implementation is pending — `generate_sig_pages.py` still does HTML generation and needs to be refactored per that plan.

**→ See [`plans/reranker.md`](plans/reranker.md)** for retrieval ordering. Every answer path (web, Discord, `ask_c3po`) reranks the merged pool with Voyage `rerank-3` × tier weight before the source cut (`rankPool()`; kill switch `RERANK_ANSWER_PATH`); `search_corpus` reranks only with `rerank: true`. Re-run `bin/probe_rerank.py` after any retrieval change.

**→ See [`plans/resource-pipeline.md`](plans/resource-pipeline.md)** for the resource library pipeline. **c3po is the enrichment source; protocolized-website is a client.** New resources enter via c3po's ingest pipeline (`enrich_pdfs.py`, `enrich_youtube.py`) and are synced to the website via its `sync-*-resources.py` scripts. Do not manually create resource Markdown files in protocolized-website for content that c3po can enrich — run the ingest pipeline first.

Three nodes: `c3po_listener` (ingest daemon), `c3po_bot` (Discord gateway), `c3po_web` (Cloudflare Worker). `c3po_listener`/`c3po_bot` run on `c3po-vm.exe.xyz` (exe.dev VM, systemd units `c3po-daemon.service`/`c3po-bot.service`, migrated 2026-08-01 — see `plans/exe-dev-migration.md`) — not the laptop. Logs: `ssh c3po-vm.exe.xyz "sudo journalctl -u c3po-daemon -f"` / `-u c3po-bot`. The laptop clone and the VM clone are independent git checkouts; push/pull to move work between them. The daemon self-pulls each cycle and runs ingest scripts as subprocesses, so **script** changes take effect on the next cycle — but `bin/daemon.py`'s own code (step list, push flow) is loaded at process start and needs `sudo systemctl restart c3po-daemon`. `c3po_web` deploys stay laptop-initiated (`wrangler deploy` from `api/`).

## Python

Use `/opt/homebrew/bin/python3` (Python 3.14). Activate venv before running scripts:

```bash
source .venv/bin/activate
```

## Keys

PI keys stored in `../.env.keys`; copy to `.env` (gitignored) before running. Keys provisioned: `VOYAGE_API_KEY`, `PINECONE_API_KEY`, `PINECONE_C3PO_HOST`, `ANTHROPIC_API_KEY`, `ORACLE_BOT_TOKEN`, `ORACLE_APPLICATION_ID`, `DISCORD_BOT_TOKEN`. See `../admin/keys.md` for ownership.

## Cloudflare Worker

Deploy from `api/` using wrangler against the **PI org CF account** (`7e8c7969b2464d23795c555bc6a32af8`).

```bash
CLOUDFLARE_API_TOKEN=$(grep CLOUDFLARE_API_TOKEN ../.env.keys | cut -d= -f2) \
CLOUDFLARE_ACCOUNT_ID=7e8c7969b2464d23795c555bc6a32af8 \
npx wrangler deploy
```

Live URL: **`https://pibot.protocolized.io`** (custom domain on protocolized.io zone). `c3po.protocolized.io` is the legacy host: browser page loads 301 to the new one, while API/MCP/POST callers keep being served there (the redirect gate is in `worker.js` `fetch`). MCP tool is `ask_pibot`; `ask_c3po` remains a hidden alias. The Worker takes an admin-only `?now=ISO` on `POST /query` (valid `X-Admin-Key` required; it also skips the per-IP rate limit) so `bin/probe_event_scope.py` can replay any day; event awareness (registry, `KNOWN EVENTS` digest, live-event window) is described in [`plans/event-awareness.md`](plans/event-awareness.md). Both domains are Worker custom domains in the PI CF account (added via the `workers/domains` API, not in `wrangler.toml`).
Workers subdomain: `c3po.team-7e8.workers.dev`.

Secrets on PI worker: `VOYAGE_API_KEY`, `PINECONE_API_KEY`, `PINECONE_C3PO_HOST`, `ANTHROPIC_API_KEY`, `ADMIN_KEY`, `MCP_API_KEY`, `DISCORD_BOT_TOKEN`, `ORACLE_BOT_TOKEN`, `ORACLE_APPLICATION_ID`, `ORACLE_PUBLIC_KEY`.

## Repo Ownership

Repo: `Protocol-Institute/pibot` (renamed from `c3po` 2026-10-07; transferred from `vgururao/c3po` 2026-05-31; GitHub redirects the old name). **Public** since 2026-07-23.

## Pinecone Index (live)

Index: `c3po` · 1024 dims (voyage-3) · cosine · aws/us-east-1
Host: `https://c3po-1os2tli.svc.aped-4627-b74a.pinecone.io` (PI org account, migrated 2026-05-31)

| Namespace | Vectors | Notes |
|-----------|---------|-------|
| `discord_links` | 16,057 | Community-shared URLs, scored by Haiku |
| `sig` | 11,117 | SIG Discord messages/summaries + .org meeting pages (`sig_meeting_page`) + audio summaries (`audio_meeting_summary`, `audio_meeting_section`); 8 SIGs: SIGFPT, MRG, SIGPfB, ProtFiSIG, SIGPSY, DRG, PRG (Personhood Research Group — audio only, no Discord channel), Intelligence Media (Discord only, no meetings yet; `sig_display` is the full name — session 57) |
| `discord` | 6,142 | General + forum channels; starred msgs weighted 1.0×, unstarred 0.70× |
| `videos` | 3,127 | YouTube talks (97 videos; whole-transcript Sonnet enrichment, full chunk text — session 56) |
| `substack` | 1,313 | Protocolized magazine |
| `pdfs` | 765 | 85 papers/essays (`sources/pdfs/enriched_meta.json`) |
| `definitions` | 560 | PI lexicon (914 terms, triage a/b/c); metadata carries `definition` + `text` since session 57 (was term-only, so hits had empty excerpts) |
| `bibliography` | 278 | External works cited by PI corpus |
| `discord_guide` | 83 | Scoped per [`plans/discord-guide-scope.md`](plans/discord-guide-scope.md): excludes transient/admin channels (MOD, Server Link Feed, introductions/bugs/announcements); archived-read-only channels embed once then freeze; SIG channels include cadence + next_event_time |
| `meta` | 65 | Self-knowledge: 1 vector/devlog session (61 sessions) + 1 first-person self-history (`devlog__self_history`, from `config/self_history.md`; half-numbered entries 8.5 and 27.5 anchor as `#session-8-5` / `#session-27-5`); queried at 3 results max alongside all other namespaces |
| `transcripts` | 82 | Bot conversation self-memory: web + Discord Q&A |
| `symposium` | 1,107 | Protocol Symposium 2026: programme (`symposium_overview`, `symposium_block`, `symposium_session`, `symposium_workshop`), slide decks and speaker papers (`symposium_slides`, 52 Drive files all matched + 3 decks received directly via `config/symposium_received_decks.json`; 4 stubs), and recordings (`symposium_recording` + timestamped `symposium_transcript`, 43 of 45 uploads; 2 await captions — laptop-only; re-run `ingest/sync_symposium_videos.py` after new uploads). Queries that name the event are answered from this namespace alone; see [`plans/symposium-ingest.md`](plans/symposium-ingest.md) |
| **Total** | **40,696** | Counted 2026-12-10 (session 63) |

Every dated vector also carries **`ts_unix`** (int, Unix seconds) and deterministic ones **`event_id`** (list), added session 58 for time-range and event filters; new vectors get both at upsert (`ingest/event_tags.py`). Not on `videos`, `discord_links`, `definitions`, `bibliography`, `discord_guide`. See `plans/event-awareness.md`.

## Key Ingest Scripts

| Script | What it does | State file |
|--------|-------------|-----------|
| `ingest/sync_substack.py` | Protocolized Substack posts | `data/substack_state.json` |
| `ingest/sync_discord.py` | General Discord channels | `data/discord_state.json` |
| `ingest/sync_sig.py` | Research Group (SIG) channels (8 groups) | `data/sig_state.json` |
| `ingest/sync_sig_pages.py` | SIG meeting pages from .org (`/research-groups/` since 2026-10-10; ids keyed on the old `/sigs/` URL) | `data/sig_pages_state.json` |
| `ingest/fetch_discord_links.py` | Fetch pending shared URLs | `data/discord_links_registry.json` |
| `ingest/enrich_discord_links.py` | Score/prune links with Haiku | same |
| `ingest/ingest_pdfs.py` | PDFs from local or web resources | `data/enriched_meta.json` |
| `ingest/sync_discord_channels.py` | Guild channel map → `discord_guide` namespace | `config/discord_channels.json` |
| `ingest/sync_discord_events.py` | Scheduled events → cadence + next_event_time in registry | `config/discord_channels.json` |
| `ingest/sync_meeting_notes.py` | Audio summaries from #meeting-notes → `sig` namespace | `data/meeting_notes_state.json` |
| `ingest/update_sig_pages.py` | Create/update individual meeting detail pages on .org | (reads `data/sigs/meetings/`) |
| `ingest/sync_bot_conversations.py` | Discord bot spool → `transcripts` | `data/spool/bot_conversations/` |
| `ingest/sync_web_chats.py` | Public web chats → `transcripts` | `data/web_chats_state.json` |
| `bin/backfill_event_tags.py` | One-off/idempotent backfill of `ts_unix` + `event_id` on existing vectors (new ones are tagged at upsert by `ingest/event_tags.py`). Run `--dry-run` first | — |
| `ingest/sync_events.py` | Event registry: Community + Institute iCal feeds + `events.json` -> `data/events_registry.json` and Worker KV `events:registry` (the known-events digest). Aliases/series in `config/event_aliases.json`. No Pinecone writes | `data/events_state.json` |
| `ingest/sync_devlog.py` | Devlog sessions → `meta` namespace | `data/devlog_state.json` |
| `ingest/sync_symposium.py` | Protocol Symposium 2026 programme → `symposium` namespace | `data/symposium_state.json` |
| `ingest/sync_symposium_decks.py` | Symposium slide decks from the public Drive folder, plus decks sent directly (`config/symposium_received_decks.json`, files in gitignored `sources/symposium/received/`, laptop-only, never pruned on the VM) → `symposium` namespace (self-throttles to weekly under `--daemon`) | `data/symposium_decks_state.json` |
| `ingest/sync_symposium_videos.py` | Symposium recordings (YouTube playlist) → `symposium` namespace + resource library. **Laptop only** — YouTube 429s the VM; re-run after new uploads | `data/symposium_videos_state.json` |
| `ingest/archive_symposium.py` | **Symposium archive (session 60).** Decks → email-redacted PDFs (Drive files + web decks in `config/symposium_web_decks.json`), transcripts → paragraphs, manifest of protocolized.io resource pages; `--website ../website` writes the .org link data. protocolized.io is canonical: its `scripts/sync-symposium-archive.py` uploads to R2 and writes the pages (run it with an **absolute** `C3PO_ROOT`; wrangler rejects a relative one). **Laptop only** (LibreOffice, Chrome/Playwright, caption cache) | `sources/symposium/archive.json` |
| `ingest/generate_devlog_page.py` | Render devlog → D1 slug `c3po-devlog` | `data/devlog_page_state.json` |
| `ingest/export_rg_archive.py` | **Research Group channel archives (session 62).** Per-group JSON of significant posts over full Discord history (same bar as `sync_sig.py`; discussion threads in full; meeting threads listed only; no user ids). `--group mrg` / `--all-groups`; `--daemon` self-throttles to weekly. Output gitignored. **Not in the daemon yet**; shared with RG hosts by hand until the password-protected download exists. Plan: `plans/research-group-highlights.md` | `data/rg_archives/` (`<slug>.json`, `index.json`, `state.json`) |

All run automatically via `bin/daemon.py` (c3po_listener), except `sync_symposium_videos.py` and `archive_symposium.py` (laptop-only) and `export_rg_archive.py` (manual for now). Run manually with `--dry-run` to preview.

After editing `data/devlog.json`, run `python3 ingest/sync_devlog.py` then `python3 ingest/generate_devlog_page.py` to republish.

**The devlog is paged.** `data/devlog.json` is the live page a session appends to; older
entries live in `data/devlog_archive_NNN.json`. This is a storage split only — every
consumer loads the merged log via `ingest/devlog_store.load_devlog()`, so the published
page, `DEVLOG.md` and the `meta` namespace all see one continuous record and
`#session-{id}` anchors survive a roll. Roll the live page when it gets unwieldy:
`python3 bin/devlog_roll.py --keep 10` (or `--through-id N`); commit the new archive page.
The published page is written to D1 as one INSERT plus `body = body || '...'` appends, so
D1's 100KB per-statement limit no longer caps it.

## Session rituals

**Base:** [`Code/devops/rituals.md`](../../devops/rituals.md) — default ritual, v1.1. Startup is S1–S7, wrap-up is W0–W7;
the IDs are reserved. Everything below is this project's **local config**: it adds steps, and changes or drops a default step only
where *Overrides* gives the reason. (Reconciled with v1.1 in session 62, 2026-10-19; the old "At Session Start" /
"After Each Session" lists are folded in here.)

**Ritual config**
- **Log:** `status.md` (dated entry with PT start–end and a one-line title, non-skippable). Devlog: `data/devlog.json`
  (public build log; append one entry per session, use existing entries as the style guide).
- **Repo state (S3, local addition):** the laptop routinely lags the daemon by hundreds of `[daemon]` commits.
  After `git fetch`, report unpushed laptop commits, then `git pull --ff-only`.
- **Startup extras (S5)** — run all, report only what is wrong or changed, then summarise in S7 (vectors vs last session,
  pending Substack posts, intro findings, spend, VM state):
  - **S5a VM health:** `bin/vm_health.sh` — prints `VM OK` or one `!!` line per problem: services down, daemon/bot
    code newer than the running process (needs a restart), `~/c3po` dirty/unpushed/diverged, failed daemon steps or
    push/PR errors in 24 h, `~/website` dirt not explained by the open auto-PR, disk > 80 %, VM PATs within 30 days of
    expiry. Read-only. Fix anything it flags before other VM work.
  - **S5b Vector counts:**
    ```bash
    source .venv/bin/activate
    python3 -c "
    import os; from dotenv import load_dotenv; load_dotenv('.env')
    from pinecone import Pinecone
    idx = Pinecone(api_key=os.environ['PINECONE_API_KEY']).Index(host=os.environ['PINECONE_C3PO_HOST'])
    s = idx.describe_index_stats()
    for ns, info in sorted(s.namespaces.items(), key=lambda x: -x[1].vector_count): print(f'{ns}: {info.vector_count:,}')
    print(f'Total: {s.total_vector_count:,}')"
    ```
  - **S5c Substack:** `python3 ingest/sync_substack.py --dry-run`.
  - **S5d Intro quality:** `python3 bin/review_intro_quality.py`. Present unreviewed issues to Venkat and discuss fixes
    before other work; afterwards `python3 bin/review_intro_quality.py --mark-reviewed`.
  - **S5e API cost — on the VM**, not the laptop (`data/cost_log.jsonl` is gitignored; the laptop copy froze 2026-08-01):
    `ssh c3po-vm.exe.xyz "cd ~/c3po && source .venv/bin/activate && python3 bin/cost_report.py"`. Report 7-day and all-time.
  - **S5f Open PRs** that wait on this project: `gh pr list --repo Protocol-Institute/website` and
    `--repo Protocol-Institute/protocolized-website` (auto SIG-page PRs, archive PRs).
  - **S5g New Symposium recordings:** `python3 ingest/sync_symposium_videos.py --dry-run` (laptop only); compare the
    resolved count with `data/symposium_videos_state.json`. Drop this step once the playlist is final.
- **Verification (W2):** Worker changes → `wrangler deploy` output plus a live `POST /query` (or `GET /health`) on
  `pibot.protocolized.io`; retrieval changes → `bin/probe_rerank.py` (and `bin/probe_event_scope.py` for time/event
  logic); ingest changes → the script's `--dry-run`, then vector counts before/after; daemon/bot code → restart the unit
  and read its journal for one clean cycle; website output → look at the rendered page.
- **Wrap-up extras (after W5):**
  - **W5a Vector table:** update the Pinecone table in this file if the index changed.
  - **W5b Devlog:** append the session to `data/devlog.json`. The daemon publishes it (`sync_devlog.py` →
    `meta`, `generate_devlog_page.py` → D1) on its next cycle; run both by hand only if it should be live now.
  - **W5c Keys/env (if changed):** new env vars go in `.env.template`, `../.env.keys` and a row in `../admin/keys.md`
    (PI keys never go in `Code/.env.keys`).
  - **W5d VM pickup:** script changes reach the VM on the next daemon self-pull; `bin/daemon.py` or `bin/c3po_bot.py`
    changes need `sudo systemctl restart c3po-daemon` / `c3po-bot` (S5a flags a missed restart).
- **Deploy policy:** only if Venkat says so. Worker deploys are laptop-initiated from `api/` (command under
  *Cloudflare Worker*). protocolized-website changes always go through a PR.
- **Carry-overs (S6):** **Python environment check (added 2026-12-10 by devops).** On 2026-12-05 Homebrew's `python3` moved from 3.14 to 3.15 and left its installed packages behind. Check whether anything here (scripts, launchd jobs, builds) would break on a Homebrew Python update; if so, give this project its own controlled environment. How: `Code/devops/warnings.md` → *Python: Homebrew updates break shared packages*. Delete this item when done. Code-wide credential and policy items (key rotation, PAT expiry, `gh` login scopes,
  ritual reconciliation) live in `Code/devops/status.md` and reach this project only through S4. Record them here only
  when they are specific to c3po; S5a still flags the VM's own PAT expiry because it is c3po's VM.

## Anthropic API key (changed 2026-10-07)

c3po (PIBot since 2026-10-07) has its own key: `ANTHROPIC_KEY_PIBOT` in `protocol-institute/.env.keys` — service account `pibot`, Developer role, scoped to the PI workspace. `c3po/.env` already carries it as `ANTHROPIC_API_KEY`. **Rotated 2026-10-07:** the c3po API Worker secret (verified with a live `/query`), `c3po-vm.exe.xyz:/home/exedev/c3po/.env` (daemon + bot restarted; the `.env.bak-2026-10-07` backup holding the old key is gone, checked session 60), and the GitHub Actions secret `ANTHROPIC_API_KEY` (exercised daily by `sync-substack` since, green). Spend is attributable per key in the Console; `data/cost_log.jsonl` remains the local record. Plan: `Code/devops/anthropic-key-plan.md`. Do not copy the old shared key into new files.

**Follow-ups:** all closed or moved (session 62). (1)-(2) closed session 60; (3) the rename is done and the key kept its `pibot` name (registry wording in `../admin/keys.md` is admin's); (4) cache-token logging in `data/cost_log.jsonl` is in `status.md` *Open items* (small/carried).
