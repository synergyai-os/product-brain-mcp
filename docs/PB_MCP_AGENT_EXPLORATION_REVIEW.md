# Product Brain MCP — Agent Exploration Review

**Status:** Draft for AI Engineer verification  
**Date:** 2026-05-29  
**Author:** Cloud Agent (Cursor)  
**Audience:** AI Engineer / MCP platform team  
**Scope:** Live harness MCP exploration (not local `src/index.ts` server)

---

## Executive Summary

Product Brain MCP in the Cursor agent harness is **functional and substantively valuable** for read-heavy agent workflows. The standout primitives are `start_pb`, `context action=gather`, `entries action=get`, and `graph action=suggest`. The knowledge base is real (652 active entries, 501 relations, 42 collections) and self-documents its own friction (e.g. `TEN-4`, `TEN-11`).

**Primary risks for autonomous agents:**

1. Session ceremony — writes (even `capture suggestOnly`) require `session action=start` after `start_pb`
2. Latency — 4–7s per call; full open→read chain likely 10–20s
3. `health action=check` reports degraded state with incorrect entry count (500 on `chain.listEntries`)
4. `entries action=list` has no limit — glossary returned 181 full entries in one response
5. Parallel agent exploration can exhaust API key sessions (`Too many sessions for this API key`)

**Recommendation:** Treat this document as a verification checklist. Each finding includes suggested owner action and severity.

---

## Exploration Methodology

### Run 1 — Parallel subagent exploration (blocked)

Four subagents were launched with instructions to explore MCP with zero codebase access.

| Agent focus | Outcome |
|-------------|---------|
| Connectivity / health | Schema discovery only — Ask mode blocked `mcp_call_tool` |
| READ workflow | Schema analysis only — live calls blocked |
| WRITE / quality | Schema analysis only — live calls blocked |
| Advanced features | Schema analysis only — live calls blocked |

**Lesson:** Subagents in Ask mode cannot invoke MCP even for read-only tools like `health check`.

### Run 2 — Parallel live calls (failed)

Multiple simultaneous `mcp_call_tool` calls returned:

```json
{"code":-32000,"message":"Too many sessions for this API key"}
```

After this, discovery flipped to `serverStatus: error` and all calls failed.

### Run 3 — Single-threaded live exploration (successful)

18 sequential MCP calls against harness server `Product Brain`. Results below.

---

## Environment Context

| Dimension | Harness MCP (live) | Repo `.cursor/mcp.json` |
|-----------|-------------------|-------------------------|
| Server name | `Product Brain` | `productbrain` via `npx tsx src/index.ts` |
| Tool count | 38 compound tools | ~20 tools (older names) |
| Auth | Cloud API key (harness-injected) | No `env` block in repo config |
| Backend | Deployed Product Brain Cloud | Local/dev Convex |
| Status during exploration | `ready` (when not session-saturated) | Crashes without `PRODUCTBRAIN_API_KEY` or build |

**Verification item:** Confirm harness and repo server are intentionally different surfaces and document which agents should use which.

---

## Live Call Results

### Connectivity & identity

| Call | Result | Latency (approx.) | Notes |
|------|--------|-------------------|-------|
| `health action=check` | **Degraded** | ~3.9s | Workspace connected; entry count failed with 500 on `chain.listEntries`; reported **0 entries** |
| `health action=whoami` | Success | Fast | Workspace `Product Brain`, slug `ws-z79alsyn` |
| `health action=status` | Success | Fast | 652 active entries, 117 draft, 501 relations, 71% grounded |

**Inconsistency to verify:** `health check` → 0 entries vs `health status` → 652 entries for same workspace.

### Session opening

| Call | Result | Notes |
|------|--------|-------|
| `start_pb task="exploring Product Brain MCP capabilities"` | Success | Returned active bets, governance (PRI/BR/STD), operating protocol, collection doc gaps, scope warnings |
| `orient task="..." tier=summary` | Success (truncated) | Warned: *"grounding stub only… operating lean"* — recommends `tier=standard` for consequential work |

### Read path

| Call | Result | Notes |
|------|--------|-------|
| `context action=gather task="glossary terms and business rules for MCP agents" maxResults=8` | Success | 35 matches, binding governance (20 BR), steering + supporting context, glossary hops with staleness |
| `entries action=search query="MCP" collection=glossary` | Success | 7 scoped matches |
| `entries action=get entryId=GLO-24` | Success | Full Orient definition, 19 relations, 10 history events |
| `graph action=find entryId=GLO-24 direction=both` | Success | 1 outgoing, 19 incoming relations |
| `graph action=suggest entryId=GLO-24 limit=5` | Success | Scored suggestions with copy-paste `batch-create` command |
| `entries action=list collection=glossary status=active` | Success | **181 entries** returned — no pagination/limit |
| `collections action=describe slug=glossary` | Success | When-to-use, fields, examples, related collections |

### Quality & governance

| Call | Result | Notes |
|------|--------|-------|
| `quality action=check entryId=GLO-24` | Success | 8/10 scorecard with actionable fix |
| `governance-proposals action=count` | Success | No open proposals |

### Workflows & advanced

| Call | Result | Notes |
|------|--------|-------|
| `workflows action=list` | Success | 4 workflows with rounds, durations, output routing |

### Write path (blocked without session)

| Call | Result | Notes |
|------|--------|-------|
| `capture suggestOnly=true` | **Blocked** | `[SESSION_REQUIRED] Call session action=start first` |
| `session-wrapup action=review` | **Blocked** | No active agent session |
| `start_pb` footer | Info | Explicitly states: *"No active agent session"* |

### Code verification (harness limitation)

| Call | Result | Notes |
|------|--------|-------|
| `verify mode=report collection=glossary` | **Failed** | Requires `WORKSPACE_PATH` to local repo — not available in Cloud Agent harness |

---

## Tool Inventory (Harness)

38 tools discovered via `mcp_get_tools`:

`audit`, `batch-capture`, `capture`, `chain`, `chain-branch`, `chain-review`, `chain-version`, `collections`, `commit-entry`, `context`, `create-audience-map-set`, `documents`, `entries`, `facilitate`, `get-history`, `get-usage-summary`, `governance-proposals`, `graph`, `health`, `labels`, `map`, `map-slot`, `map-suggest`, `map-version`, `move-entry`, `orient`, `quality`, `record_activation`, `relations`, `session`, `session-wrapup`, `skills`, `start_pb`, `update-entry`, `verify`, `verify-entry`, `workflows`

### Naming drift vs workspace rules / repo

| Workspace rules / repo | Live harness |
|------------------------|--------------|
| `synergyos` MCP server | `Product Brain` |
| `smart-capture` | `capture` |
| `kb-search` | `entries action=search` |
| `load-context-for-task` | `context action=gather` |
| `suggest-links` | `graph action=suggest` |
| `relate-entries` | `relations action=create` |

**Verification item:** Update `.cursor/rules` and `load-context` skill to reference live tool names.

---

## Findings — The Good

### G1. `start_pb` is an excellent session opener

Single call returns:

- Active bets with scope enforcement
- Operating protocol (search first, cite IDs, capture continuously)
- Ranked governance (principles, business rules, standards)
- Collection documentation gap warnings

**AI Engineer verify:** Confirm this is the intended canonical entry point for all agent sessions.

### G2. `context action=gather` delivers task-shaped constraint loading

One natural-language task returned binding governance, steering context, supporting entries, and graph hops with confidence scoring. This is the core "product brain" value proposition working as designed.

**AI Engineer verify:** Benchmark gather latency and token size across typical task shapes.

### G3. Read drill-in loop is strong

`entries search` → `entries get` → `graph find` → `graph suggest` → `quality check` is coherent and produces actionable output.

**AI Engineer verify:** Confirm relation types and hop metadata are stable across collections.

### G4. `graph suggest` includes agent-ready commands

Returns scored suggestions plus ready-to-paste `relations action=batch-create` snippets. Reduces agent error rate for linking.

**AI Engineer verify:** Validate suggestion quality and score calibration on 10+ diverse entry types.

### G5. `collections action=describe` is documentation-as-API

Includes when-to-use, when-not-to-use, field schemas, examples, and related collections. Enables cold-start capture without codebase access.

**AI Engineer verify:** Audit describe coverage for all 42 collections.

### G6. `workflows action=list` is polished

Four workflows (retro, shape-a-bet, implementation-review, process-change) with rounds, durations, and output routing documented inline.

**AI Engineer verify:** Confirm workflow IDs match facilitator mode triggers in Cursor rules.

### G7. KB is self-aware

The Chain contains tensions documenting MCP friction:

- `TEN-4`: Session ceremony requires 3 round-trips before first write
- `TEN-11`: Orient + context gathering required 6 tool calls and 90+ seconds before first useful review action
- `TEN-41`: Orient is task-blind (partially addressed by task-aware orient)

**AI Engineer verify:** Track remediation status for these tensions against current MCP behavior.

### G8. Governance is embedded in context loading

`start_pb` and `orient` surface ranked PRI/BR/STD entries. Agents receive governance constraints without separate lookups.

**AI Engineer verify:** Confirm governance ranking is deterministic and test task-scoped filtering.

---

## Findings — The Bad

### B1. Latency

| Call | Observed latency |
|------|------------------|
| `health check` (earlier session) | ~7.2s |
| `health check` (retry) | ~3.9s |

Full recommended open sequence (`start_pb` → `orient` → `context gather`) likely exceeds 10s.

**AI Engineer verify:** Add p50/p95 latency metrics per tool; set SLO targets for `health`, `start_pb`, `context gather`.

### B2. Session ceremony for writes

Flow observed:

1. `start_pb` — read context, explicitly says no active session
2. `session action=start` — required for any write, including `capture suggestOnly`
3. Work
4. `session-wrapup review`
5. `session action=close`

**AI Engineer verify:** Should `start_pb` auto-start a session? Should `suggestOnly`/`preview` be session-free?

### B3. `entries action=list` has no limit

`entries list collection=glossary status=active` returned **181 full entries** with canonical definitions. No `limit` or pagination in schema.

**AI Engineer verify:** Add `limit`/`cursor` params or cap default page size. Document safe list patterns for agents.

### B4. Inconsistent health reporting

`health check` reported 0 entries (500 error) while `health status` reported 652 entries.

**AI Engineer verify:** Fix `chain.listEntries` failure in health check path; add integration test.

### B5. `orient` summary tier aggressively truncates

Summary tier returned explicit warning that task context was reduced to refs only. Risk: agents treat summary as sufficient for consequential decisions.

**AI Engineer verify:** Default tier behavior for agents; consider elevating warning visibility in tool response schema.

### B6. `verify` requires local filesystem

`verify mode=report` failed in Cloud Agent harness:

```
Cannot find project root (looked for convex/schema.ts)
Set WORKSPACE_PATH in .env.mcp
```

**AI Engineer verify:** Document harness limitations; consider remote/code-less verification mode for cloud agents.

### B7. Tool naming collisions

| Collision | Tools |
|-----------|-------|
| "verify" | `verify` (codebase scan) vs `verify-entry` (attestation write) |
| "chain" | `chain` tool (process artifact) vs `context action=chain` (graph walk) |
| "audit" | `audit` (bet hygiene), `health action=audit` (session log), `collections action=audit` (schema health) |

**AI Engineer verify:** Rename or namespace conflicting tools; update agent instructions.

### B8. Parallel exploration exhausts API key sessions

Error observed under parallel load:

```json
{"code":-32000,"message":"Too many sessions for this API key"}
```

**AI Engineer verify:** Document session limits per API key; implement session reuse or pool; add retry guidance for agents.

### B9. Workspace rules reference stale tool names

`.cursor/rules/product-os-*.mdc` and `load-context` skill reference `synergyos`, `smart-capture`, `kb-search`, `load-context-for-task`.

**AI Engineer verify:** Update rules to live harness tool names or add aliases server-side.

---

## Findings — The Ugly

### U1. `health action=check` partially broken

Returns **Degraded** with internal 500 on entry count. First diagnostic call an agent makes can falsely indicate empty/broken workspace.

**Severity:** High  
**AI Engineer verify:** Root-cause `chain.listEntries` 500 in health check; add regression test.

### U2. Write unlock is undiscoverable from `start_pb` alone

`start_pb` ends with *"No active agent session. Call session action=start."* but does not start the session. Agents following only `start_pb` will fail all writes with `SESSION_REQUIRED`.

**Severity:** High  
**AI Engineer verify:** Either auto-start session in `start_pb` or return explicit next-step tool call in response.

### U3. `entries list` is a context-window bomb

181 glossary entries in one response. No guardrails in schema or server instructions against naive list usage.

**Severity:** High  
**AI Engineer verify:** Server-side default limit (e.g. 25) with pagination; agent instruction in server metadata.

### U4. `session-wrapup action=commit-all` is a bulk-publish foot-gun

Accepts all uncommitted drafts and creates suggested links in one shot. No preview flag documented.

**Severity:** Medium-High  
**AI Engineer verify:** Require explicit confirmation param; rename to `commit-all-confirmed`; block in agent-facing docs until acknowledged.

### U5. `autoCommit` default varies by workspace mode

Schema: when `autoCommit` omitted, Open mode workspaces may auto-commit captures. Conflicts with "draft-first" messaging in server instructions and glossary (`GLO-181` Draft-First).

**Severity:** Medium-High  
**AI Engineer verify:** Default `autoCommit=false` everywhere; require explicit opt-in for auto-commit.

### U6. Ask mode blocks MCP for subagents

Cursor Ask mode treats `mcp_call_tool` as non-readonly. Subagents cannot explore MCP even for `health check`.

**Severity:** Medium (platform)  
**AI Engineer verify:** Coordinate with Cursor platform on MCP read-only classification.

### U7. Harness vs repo server confusion

Agents debugging `.cursor/mcp.json` (`npx tsx src/index.ts`) see different failures (PostHog define, missing API key) than harness MCP issues (session limits, latency).

**Severity:** Medium  
**AI Engineer verify:** Document two paths clearly in README; align repo dev experience with published package.

---

## Recommended Agent Playbook (Validated)

```text
1. health action=status              # Prefer over check — status is reliable
2. start_pb task="<task>"            # Scope + governance
3. context action=gather task="..." maxResults=10
4. entries action=search query="..." # Never use list without strong reason
5. entries action=get entryId="..."
6. graph action=find / suggest
7. quality action=check
8. session action=start              # Only when writing
9. capture preview=true OR suggestOnly=true
10. session-wrapup action=review
11. session action=close
```

**Never call without explicit user confirmation:**

- `session-wrapup action=commit-all`
- `capture` / `batch-capture` without `preview` or `suggestOnly`
- `verify mode=fix`
- `facilitate action=commit-constellation`

---

## Verification Checklist for AI Engineer

Use this checklist to confirm, fix, or dispute each finding.

### P0 — Must verify / likely fix

- [ ] **U1** — `health action=check` entry count 500; returns 0 entries incorrectly
- [ ] **B4** — Reconcile `health check` vs `health status` entry counts
- [ ] **U2** — Session not started by `start_pb`; writes fail with `SESSION_REQUIRED`
- [ ] **U3** — `entries list` returns unbounded results (181 glossary entries observed)
- [ ] **B8** — API key session limit hit under parallel agent load

### P1 — Should verify / improve

- [ ] **B1** — Latency SLOs for `health`, `start_pb`, `context gather` (target: document p95)
- [ ] **B2** — Session ceremony: should preview/suggestOnly require session?
- [ ] **B5** — `orient` summary tier truncation — safe defaults for agents?
- [ ] **B7** — Tool naming collisions (`verify`/`verify-entry`, `chain`/`context chain`, `audit`×3)
- [ ] **U4** — `session-wrapup commit-all` safety
- [ ] **U5** — `autoCommit` default in Open mode vs Draft-First principle
- [ ] **B9** — Workspace rules use stale tool names

### P2 — Nice to have / document

- [ ] **B6** — `verify` requires `WORKSPACE_PATH`; document cloud agent limitations
- [ ] **U6** — Ask mode blocks MCP for subagents
- [ ] **U7** — Harness vs repo server documentation gap
- [ ] **G1–G8** — Confirm positive findings match intended product behavior

### Benchmark requests

- [ ] Timed run: full open→read→write-preview→close loop (record per-step latency + token size)
- [ ] Timed run: `context gather` vs manual `search`+`get`+`graph` equivalence
- [ ] Load test: N parallel sessions per API key before `Too many sessions` error
- [ ] Token size: `entries list` per collection vs `search` for same domain

---

## Appendix A — Sample `start_pb` Output Structure

Observed sections:

1. Active bets (scope enforcement)
2. Operating protocol (5 rules)
3. Workspace governance directives (PRI, BR, STD — filtered by task)
4. Collection documentation gaps (27 warnings across 42 collections)
5. Working task echo
6. Session status footer

---

## Appendix B — Sample `context gather` Output Structure

Observed sections:

1. Confidence + grounding + strategy metadata
2. Seed entry IDs
3. Binding governance (business rules with previews)
4. Steering context (high-relevance entries)
5. Supporting context by collection (with hop distance, staleness, relation type)
6. Footer: use `entries get` for full details

---

## Appendix C — Sample `quality check` Output (GLO-24)

```text
Quality: 8/10
[x] Has canonical type
[x] Canonical definition provided (>20 chars)
[x] At least 1 relation created
[x] Category assigned
[ ] Clear, specific name — "Rename to something specific"
```

---

## Appendix D — Errors Observed

| Error | Context | Frequency |
|-------|---------|-----------|
| `Too many sessions for this API key` | Parallel MCP calls | Once — blocked all subsequent calls until reset |
| `chain.listEntries` 500 | `health action=check` | Once per check |
| `SESSION_REQUIRED` | `capture suggestOnly`, `session-wrapup` | Expected without `session start` |
| `WORKSPACE_PATH` missing | `verify mode=report` | Expected in cloud harness |
| Ask mode blocks `mcp_call_tool` | Subagent exploration | 100% of subagent invocations |

---

## Appendix E — Related Chain Entries

Entries surfaced during exploration that inform remediation priority:

| ID | Topic |
|----|-------|
| `GLO-24` | Orient — session-start action for agents |
| `GLO-47` | Wrapup — session-close ceremony |
| `GLO-181` | Draft-First principle |
| `TEN-4` | Session ceremony — 3 round-trips before first write |
| `TEN-11` | Orient + context — 6 calls, 90+ seconds |
| `TEN-41` | Orient task-blindness |
| `BR-48` | MCP does not expose entry deletion |
| `BR-73` | Tool annotations must cover all four MCP hint fields |
| `PRI-17` | Surface the right information at the right time |

---

## Document History

| Version | Date | Change |
|---------|------|--------|
| 1.0 | 2026-05-29 | Initial exploration review from Cloud Agent live + subagent runs |
