# AGENTS.md — vault-memory

> **DRAFT — do not deploy yet.** Shrunk from the GitHub version of this
> file (24,630 B, 458 lines, supplied 2026-12-22). The local copy
> (16,336 B) has diverged from GitHub: reconciliation is a hard
> prerequisite, and A-z picks the canonical version before this draft
> replaces anything. The vault-memory fold-in decision itself is
> contested/awaiting A-z — this file changes agent guidance only; no
> build or Linear changes follow from it.
>
> Moved-out history/reference (sprint narrative, MCP/API tables,
> security audit, DI detail) is preserved in
> `docs-agents-history.md` alongside this draft, organised by intended
> `docs/` destination. Read the relevant part before touching that
> area; do not treat it as current status.

## What This Is

Python daemon: semantic memory layer for Obsidian vaults, MCP tools for
agents, FastAPI daemon on port 5051.

**Status:** live Linear (VAU) + roadmap/`STATE.md` (via
`memory/project_state`) only. Sprint tables in the history file are
dated snapshots, never a second source of truth; stale-checkout notes
must not drive implementation. Codebase is modular routes on
`origin/main` — older monolithic-local endpoint notes are not evidence.

## Quick Commands

```bash
docker compose up -d                 # Weaviate + Postgres
vault-memory daemon start            # run the daemon
vault-memory mcp                     # MCP adapter (for agents)
vault-memory sync --full --vault ~/path/to/vault
vault-memory search -q "query"
vault-memory ingest ./paper.pdf      # or a URL, or --text, or --inbox
vault-memory lessons review          # mined-lesson queue
vault-memory lessons promote <name>  # or reject <name> --reason "..."
vault-memory lessons list --project X
vault-memory digest daily|weekly|monthly
vault-memory skills export && vault-memory skills list
```

## Key Paths

| Path | Purpose |
|------|---------|
| `daemon/main.py` | FastAPI server, MCP tool handlers |
| `daemon/dependencies.py` | **DI container** — typed service dependencies |
| `daemon/retrieval.py` | Search implementation (vector, BM25, graph, temporal) |
| `daemon/sync_watcher.py` | File watcher, drift detection |
| `daemon/pg_client.py` | PostgreSQL client with connection pooling |
| `cli/mcp_adapter.py` | MCP stdio adapter (tool count: verify — source said 17 here, 22 in the MCP table; see history drift check) |
| `init_db.sql` | PostgreSQL schema |
| `docs/SCORING.md` | GARS algorithm details |

Learning-loop paths: `_working/sessions/` (+`rejected/`) mined drafts,
`lessons/` approved (`decay-profile: log`), `raw/` immutable sources
(+`.ingest-manifest.json`), `inbox/` drop point, `digests/`,
`skills/<theme>/SKILL.md`.

MCP/API reference tables: history file, intended `docs/api.md` —
regenerate from source/`/openapi.json`, run its drift check first.

## Critical Gotchas

Active guards only; the full original list (mostly "FIXED in Sprint N"
history) is preserved in the history file.

- **Python 3.11+ required** — uses `match/case`, `re.Match`, structural pattern matching.
- **Schema**: `init_db.sql` PK is `id`, not `session_id`; `sync_state` has `is_deleted`; GARS SQL uses `file_path`.
- **Config priority**: env vars highest — config file must not override (Sprint 2 regression).
- **Auth**: protected routes require `VAULT_MEMORY_API_KEY` (`verify_api_key`); MCP adapter must propagate it; `cli/tools/*` read auth headers through the `mcp_client` module, never bind `_auth_headers` by value at import.
- **Lite Mode** (S18): SQLite-only — don't assume PostgreSQL/Weaviate exist.
- **Pooling**: `ThreadedConnectionPool`, cursor context managers; health/reinit paths return connections to their original pool.
- **DI**: services via `Dependencies` container (`Depends(get_dependencies)`), no globals. Detail: history file → `docs/architecture.md`.
- **Rate limiting** per API key, stale-key eviction; usage at `GET /me/usage`.
- **OpenAPI** (`/docs`, `/openapi.json`) only with `VAULT_MEMORY_ENABLE_DOCS`.
- **`.gitignore` trap**: `models/` rule once swallowed `daemon/models/` — check `git status` for missing files under `models/` dirs.
- **Session cleanup**: heartbeat + `POST /sessions/cleanup`; audit middleware skips `/health`, `/ready`, `/metrics`.

## Testing

```bash
pytest tests/ -v
pytest tests/ -q --basetemp .pytest_tmp
python -m py_compile daemon/main.py
python -m py_compile cli/mcp_adapter.py
```

Integration tests (`tests/test_integration.py`, marked `integration`,
auto-skip without Postgres/Weaviate/Ollama; setup in CONTRIBUTING.md)
are not exercised by the unit subset — green units don't prove them.
`mock_dependencies` uses `MagicMock(spec=Dependencies)`.

## Version Alignment

`pyproject.toml` and runtime code are aligned at **0.9.0** (the
"Learning Loop" milestone) as of the source file. Verify both before
citing a version; they have drifted before (0.2.0 vs 0.5.0).

## Agent Session Protocol

Every agent working in this vault MUST follow this ritual. No exceptions.

### Session Start (in order)

1. `memory/project_state` (project slug) — identity, STATE.md, roadmap, semantic context.
2. `memory/session_register` (`agent_name`, `project`, one-line task) — audit trail.
3. Read `AGENTS.md` (this file).

### During Session

- `search` before generating anything the vault may already answer.
- `memory/cognify` before writing new knowledge — extract triples first.
- `memory/write_working` for drafts/uncertain output; `memory/promote` for wiki-quality synthesis.

### Wiki-Quality Threshold (promote vs. write_working)

Promote if all of the following are true:

- [ ] The content answers a question that will recur
- [ ] The content synthesises across multiple sources or sessions
- [ ] You are confident (`confidence: high`) in the accuracy
- [ ] The content would be useful to a future agent starting fresh

Write to `_working/` if any of the above is false.

### Page Conventions

| Page Type | When to use | Filename convention | maturity |
|------|---------|---------|---------|
| entity | A named thing (project, person, tool) | `{name}.md` | sapling→tree |
| concept | An idea or pattern without a fixed name | `concept-{slug}.md` | sapling |
| comparison | Side-by-side analysis of two+ things | `compare-{a}-vs-{b}.md` | tree |
| analysis | Deep dive on a single topic | `analysis-{slug}.md` | tree |
| lint report | `vault_lint` output | `lint-YYYY-MM-DD.md` | seed |

### Session End (in order)

1. `memory/promote` anything meeting the wiki-quality threshold.
2. Update `STATE.md`: position, last decision, next action.
3. `memory/session_close` with `session_id` (structured `session_record` feeds the learning loop).

## Learning-Loop Invariants (S31–S32 — do not regress)

Original wording, loop, paths, env knobs: history file →
`docs/history/sprints.md`. Defaults: `SESSION_MINING=off`,
`SESSION_MINING_AUTO_PROMOTE=off` (`conservative`=2+ corroborating
sessions), `DIGESTS=off`, `SESSION_MINING_SYNTHESIS_MODEL` unset.

1. **Miner never writes `lessons/`** — drafts to `_working/sessions/` (`review: pending`); only the review gate approves. *Check:* mine in temp vault; no new `lessons/` files.
2. **Rejection reasons are data** — `rejected/*.md` `rejection_reason` is injected by `miner.collect_rejection_reasons` into the next prompt. *Check:* reason with `:`/`[` round-trips frontmatter and reaches the prompt.
3. **Corroboration over duplication** — matching candidate bumps `corroboration`, links session, no near-duplicate. *Check:* lesson count unchanged, count incremented.
4. **High-trust pages never overwritten** — `/promote`, ingest compile, lint report conflicts. *Check:* original bytes unchanged, conflict reported.
5. **Ingest vault-confined** — enforced in `daemon/ingest.py` `resolve_local_source` for all callers; CLI copies outside files to `inbox/` first. *Check:* `../outside.md` refused via route and direct call.
6. **URLs not an SSRF primitive** — `assert_url_is_public`: `INGEST_URL_ALLOWLIST` (hostname-only, strict when set), then loopback/private/link-local/reserved/multicast denylist (literals + post-DNS) unless `INGEST_ALLOW_PRIVATE_URLS=1`; DNS failure passes to connect; every redirect hop re-validated (hand-rolled loop). *Check:* 302→`http://169.254.169.254` refused; unlisted host refused; private literal refused without opt-in.
7. **Fetch-client contract** — hops are `client.get(url, timeout=..., follow_redirects=False)`; injected clients must accept those kwargs; both stubs assert `follow_redirects is False`. *Check:* suites pass; no `follow_redirects=True` in ingest path.
8. **CodeQL exclusion deliberate** — `py/full-ssrf` excluded repo-wide (github/codeql#20093, no per-file filter): new user-input URL construction needs hand review; `py/partial-ssrf` stays on. *Check:* such PRs carry a hand-review note.
9. **Raw archive immutable** — same bytes reuse, changed bytes new suffixed file, never overwrite. *Check:* first hash unchanged after changed re-ingest.
10. **Skills export never clobbers** hand-written `SKILL.md` — stages under `_working/skills/`. *Check:* original unchanged, staged copy present.

## Active Security Mitigations

Audit record (Sentinel, April 2026): history file →
`docs/security-audit-2026-04.md`. Stay active:

- API-key auth on protected routes + MCP key propagation (see Gotchas); dev-mode key warning at startup only, not per request.
- SSRF guard, redirect re-validation, allowlist, and CodeQL hand-review rule (invariants 6–8). A shared/multi-user daemon should set `INGEST_URL_ALLOWLIST`.
- Vault-confined ingest paths (invariant 5); `bulk_delete` redacts forbidden-path validation errors.
- `_ripgrep_search` passes `--` separator (argument-injection guard) and must not combine conflicting `-l`/`--json` flags.
- `error_response` hides technical details for all 5xx responses.
- Per-API-key rate limiting with stale-key eviction (see Gotchas).
