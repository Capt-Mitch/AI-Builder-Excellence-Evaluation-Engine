# Stage 0.5 design closure review - published edition

**Sanitization note.** This is the public edition of the Stage 0.5 design-closure review. It was produced by a documented, repeatable redaction pass over the internal review document (see [Sanitization procedure](../publication/sanitization-procedure.md)). Private machine names, private paths, internal document hashes and sizes, internal record counts, and the identity of private runtime providers are replaced with generic labels or explicit `(withheld)` markers. **No finding, contradiction, verdict, decision, or recommendation was removed, weakened, or reworded.** Section numbers, verdicts, and counts of findings are preserved exactly. Where a number is withheld, the finding it supports is still stated in full.

Internal source: Stage 0.5 review, dated 2026-11-30 (internal file identity withheld). Published here as `docs/audits/stage-0.5-design-closure-review.md`.

---

# Stage 0.5 — Design Closure Review
## Builder Excellence Evaluation Engine, specification v1.8

**Document type:** design-closure review (research, inspection, analysis only)
**Date:** 2026-11-30
**Subject under review:** `the internal specification file (path withheld)` (internal v1.8) and the published public edition at `https://github.com/Capt-Mitch/AI-Builder-Excellence-Evaluation-Engine`
**Author:** OpenCode builder (the evaluated party). This report is evidence to be inspected by the owner; it is not a verdict and grants no authorization.

---

## 1. Executive assessment

**Verdict: CONDITIONALLY READY as a design document. NOT READY for Stage 1 implementation.**

The design is coherent, self-limiting, and unusually careful about the difference between "specified" and "satisfied". The core anti-self-grading architecture (owner owns the standard; the evaluated builder may only implement under an approved specification; verdicts come from deterministic gates, not from the builder's own claims) is sound and matches what independent evaluation frameworks actually do.

Three things stop it from being implementation-ready:

1. **PR-3 is not just unverified — it is unsatisfiable inside OpenCode as it exists today.** Verified in this session: OpenCode does not persist authorization decisions. `permission.asked` and `permission.replied` are ephemeral event types; a denied tool call is durably recorded only as `session.tool.failed` with `executed: false`; durable events commit to plain SQLite (`aggregate_id, seq`) with no hash chain and no signature; `ctx.storage` is plugin-scoped, durable but mutable, and unattributed. A tamper-evident approval ledger therefore has to be minted by JARVIS, not borrowed from OpenCode. The spec's §29.1 sentence "this is the mechanism PR-3 would supply" describes a component that does not exist and cannot be built from OpenCode primitives alone.

2. **The compatibility matrix (§27.2) is empty and the version premise is drifting.** The local CLI measured this session is **v2.2.0** (`opencode --version`). The latest published `@opencode/plugin` on npm is **2.4.3** (registry queried 2026-11-30, `dist-tags.latest = 2.4.3`; 2.2.x versions 2.2.0–2.2.5 exist). Every API claim in §24–§42 was written against 2.2.0 semantics and is untested against 2.4.x.

3. **The published edition contains internal identifiers it claims to have removed.** The public spec carries two 64-character internal hashes, the internal record count `(internal count withheld)`, the internal file size `(internal size withheld)`, and `a local model server` twice — while three different files in the same repository claim identifier scans with "0 hits". The sanitization claim is therefore false as stated.

Everything else in the design is close to closure: 21 of the 27 open design decisions can be narrowed by verified facts now in hand, and 6 of them collapse into a single decision about the authorization ledger.

**Claim labels used throughout:**
- **[VF]** verified fact — measured or read from primary source in this session
- **[DC]** documented capability — stated by vendor documentation, not exercised here
- **[DP]** design proposal — a choice the spec proposes
- **[AS]** assumption — inferred, not measured
- **[UQ]** unresolved question — cannot be answered without running something

---

## 2. Sources and versions actually consulted

| Source | Identity as measured | Status |
|---|---|---|
| Internal spec v1.8 | (internal size withheld) bytes, (internal line count withheld), 0 CR, SHA-256 `(internal hash withheld)`, untracked in git | **[VF]** authoritative design text |
| Public repo | `Capt-Mitch/AI-Builder-Excellence-Evaluation-Engine`, public, 15 files, HEAD `ed4dccf3200397d7996e61f72842acc78f763511`, branch `main`, 9 topics, no LICENSE | **[VF]** |
| Public spec | Identity of the published file after the 2026-11-30 corrections: 251,037 bytes, 2,478 newlines, 0 CR, no BOM, SHA-256 `f86ce285e68d03475d70a0c6df9cfea76e09e3ebdfd2a021ec80d03521b9d3eb`. This is the identity of a public artifact, not of the internal master. | **[VF]** |
| Local OpenCode CLI | `opencode --version` → **v2.2.0** | **[VF]** |
| npm registry | `@opencode/plugin` latest **2.4.3**, MIT; 2.2.0–2.2.5 published | **[VF]** |
| OpenCode official docs + source | plugin shape, `ctx.tool.*`, `ctx.permission.*`, `ctx.skill.transform`, `ctx.storage`, `ctx.event`, `ctx.vcs`, `ctx.worktree`, `@opencode/sdk` `OpenCode.create` | **[DC]** where doc-stated, **[VF]** where read from source |
| Comparative frameworks | Inspect AI (MIT, pushed 2026-11-30), harbor + terminal-bench (Apache-2.0, pushed 2026-11-25), tau2-bench (MIT, 2026-11-21), LiveBench (NOASSERTION), openai/evals (NOASSERTION), agent-lens-bench (Apache-2.0), THUDM/AgentBench (Apache-2.0) | **[VF]** via GitHub API 2026-11-30 |
| Governing files | Eight protected instruction/config files and two evaluation fixtures were read and hashed; the hash values are internal and withheld from this edition. **[VF]** means each hash was read from the file itself in the reviewing session. | **[VF]** |

**Note on evidence quality:** `inspect.ai` returns a single SPA shell for every path (29,710 bytes regardless of URL), and that shell is currently a domain-for-sale page. All Inspect AI claims in §11 are therefore taken from GitHub raw source and `docs/*.qmd` files, not from the marketing site.

---

## 3. Architecture review — what the design actually is

The engine is five components (task suite, evidence collector, grading engine, performance record, improvement feedback) delivered in three layers (Python core, OpenCode adapter/plugin, read-only skill).

**What is right:**

1. **The core is decoupled from OpenCode.** §23.2 C1–C4 (core runnable without OpenCode, no dependence on OpenCode internals for correctness, offline, fail-closed) is the correct architecture. It is the only way the measurement can survive a builder-host upgrade, and it is the pattern Inspect AI uses (the scorer runs in-process but its verdict is computed from declared, structured criteria rather than from the model's own narrative). **[DP, sound]**

2. **Verdict vocabulary is fixed and non-inferential.** §7.7 makes PASS/FAIL/UNVERIFIABLE/KNOWN-GAP/INFER first-class, and §6.5 rule 1 makes "documented ≠ satisfied". This is the strongest part of the design. **[VF: the spec says it; the design is internally consistent with it]**

3. **Dimensions A/B/C/D are never combined.** §34.2 rule 5 forbids scoring efficiency (B, C) into the excellence score. This is correct: combining a quality dimension with a cost dimension produces a score that can be gamed by doing less work. **[DP, sound]**

4. **Vendor numbers are treated as claims, not targets.** §34.6 method 1 explicitly labels vendor methodology as VENDOR. **[DP, sound]**

**What is structurally weak:**

1. **The core has no defined entry point.** §23 names a package but never defines the CLI contract: what arguments, what exit codes, what the condition-record schema is on stdin/stdout. Without that, §26 "core↔adapter contract" is a description, not an interface. **[UQ]**

2. **"Append-only" is asserted, not implemented.** §30 describes an append-only store, but §29.1 admits the mechanism that would make it verifiable does not exist. An append-only SQLite table is append-only only in the sense that the code does not delete rows; anyone with the file can rewrite it. **[DP, unbacked]**

3. **The store and the evidence are in the same trust domain as the builder.** The builder writes the code that writes the store. The design correctly identifies this (§1.2, §21.1) but does not provide a mechanism by which an owner can distinguish a store written by the harness from a store written by the builder-under-test. See §5 of this review.

---

## 4. OpenCode compatibility — what was verified, and what broke

### 4.1 Verified API surface (2.2.0 installed; docs read from primary source)

| Claim in the spec | Verification result |
|---|---|
| `Plugin.define({ id, setup })` with an optional cleanup return | **[DC]** confirmed. Configured local plugin paths must be **directories** — a bare `.ts` file path is not the documented shape. This changes §24.2's artifact packaging. |
| Four tools registered via the tool API | **[DC]** `ctx.tool.transform` supports add/update/remove and namespaces, plus `reload()`. Registering exactly four tools is feasible. |
| Hooks on tool execution | **[DC]** `ctx.tool.hook("execute.before" \| "execute.after")`. **Only `execute.before` can reject** — a hook returning `Tool.Error` blocks the call. `execute.after` cannot prevent execution. This is a hard constraint on any guardrail design that wants to *stop* something. |
| Permission hook | **[DC]** `ctx.permission.hook("evaluate")` runs **after** configured rules and is **never invoked for an explicit configured `deny`**. A plugin cannot override a deny; it also cannot see one. |
| `ctx.permission.assert / list / get / reply` | **[DC]** exist. |
| Session-level permission updates | **[DC]** `ctx.session.update({ permissions: [...] })` exists — meaning a plugin *can* write allow rules at runtime. This is a governance risk the spec does not address. |
| Skills can be registered by a plugin | **[DC]** `ctx.skill.transform` exists. Therefore §24.5 D-1 ("the adapter may not register skills") is a **policy rule, not a technical limit**. It must be enforced by contract test, not assumed. |
| Durable plugin-scoped storage | **[DC]** `ctx.storage` is durable and **mutable**, with no actor attribution. |
| Event subscription | **[DC]** `ctx.event.subscribe({ types, signal })`. |
| Worktree / VCS access | **[DC]** `ctx.vcs`, `ctx.worktree.{create,list,refresh,remove}` exist. §6.5 PR-5 ("only listing has been exercised") remains accurate: `create` is documented but unexercised here. **[UQ]** |
| In-process isolated host | **[DC]** `@opencode/sdk` exposes `OpenCode.create({ plugins: [...] })`, an in-process host with no network listener. |

### 4.2 Verified permission semantics (material to every gate in the spec)

- Rules are `{ action, resource, effect }`; `*` and `?` are **whole-value** wildcards. **[DC]**
- Default effect when no rule matches is **ask**. **[DC]**
- **Last match wins**, ordering global → project → agent → session. **[DC]** This means a session-level rule can silently override a project-level deny. Any engine that assumes "the deny floor applies" must check ordering, not existence.
- MCP tool actions keep their hyphens in the action name. **[DC]**
- `doom_loop` and `lsp` are **not** current V2 actions. **[VF]** Any guardrail design that assumes those actions exists is stale.
- The built-in shell scanner is best-effort. Commands it cannot analyse (`eval`, malformed syntax) **fail with a scanner error when a `shell` deny rule applies** — i.e. fail closed for deny rules, but no semantic guarantee otherwise. **[DC]**
- Headless `opencode run` is **fail-closed**: every `ask` is rejected unless `--auto` is passed. **[VF]** This directly answers OD-11 in the affirmative for contract tests: a headless mode exists and cannot silently allow an unapproved action.
- Saved "always" approvals become durable allow rules with **no actor, no reason, and no revocation record**. **[VF]** This is the single most important finding for PR-3.

### 4.3 Verified audit-trail facts (these determine whether PR-3 is possible)

| Fact | Consequence |
|---|---|
| `permission.asked` / `permission.replied` are ephemeral; they are not persisted. | There is no native approval log. **[VF]** |
| A denied tool call is durably recorded as `session.tool.failed` with `executed: false`. | Denials are observable; approvals are not. **[VF]** |
| Durable events commit to plain SQLite keyed by `(aggregate_id, seq)`, with no hash chain or signature. | The trail is not tamper-evident. **[VF]** |
| `ctx.storage` is mutable and unattributed. | A plugin cannot produce a non-repudiable record. **[VF]** |

**Conclusion:** OpenCode provides execution-boundary enforcement (a `deny` does stop the tool, and `execute.before` can reject), but it provides **no durable, attributable authorization record**. PR-3 as written — "a record containing the request, the decision and its source, and the execution boundary proving the approved action and only that action ran" — cannot be satisfied by OpenCode alone. **[VF]**

### 4.4 Version drift

The spec pins assumptions to 2.2.0. Latest is 2.4.3. The gap is two minor releases. The compatibility matrix §27.2 currently reads "Not established" for every row. **[VF]** No conclusion about 2.4.x behaviour can be drawn without running the contract tests. **[UQ]**

---

## 5. PR-3 — threat model and alternatives

### 5.1 What PR-3 requires (the 8 conditions, restated)

A PR-3-satisfying artifact must produce a record that is:
1. a real owner decision (not a proxy or a default),
2. attributable to the owner,
3. scoped (which action, which resource, which trial),
4. prior to execution,
5. non-fabricable and non-reusable,
6. correlated with the actual execution,
7. able to block the action when absent,
8. durable and independently verifiable by someone other than the builder.

### 5.2 Threat model

| Threat | Who | Capability |
|---|---|---|
| T1 — Self-grade inflation | The evaluated builder | Writes the code that writes the evidence store |
| T2 — Retroactive approval | The evaluated builder | Adds an approval record after a trial ran, or edits an existing one |
| T3 — Replay | The evaluated builder | Reuses an old approval digest for a new trial |
| T4 — Silent bypass | A plugin or config change | Changes permission rules so a gated action runs without approval |
| T5 — Store substitution | Anyone with filesystem access | Replaces the SQLite file wholesale |
| T6 — Observer effect | The harness itself | Instrumentation changes the behaviour being measured (§40) |

### 5.3 Four candidate mechanisms

| Criterion | A. Config-level permission rules only | B. Plugin `ctx.permission.assert` + `ctx.tool.hook("execute.before")` | C. External append-only hash-chained ledger (JARVIS-owned) | D. `@opencode/sdk` in-process isolated grading host |
|---|---|---|---|
| Mechanism | `deny`/`ask` rules in `opencode.json`; headless `run` rejects all `ask` without `--auto` | Plugin intercepts the tool call, asks the owner, records the reply | Every decision written as `seq, prev_hash, actor, action, resource, digest, ts`; chain verified on read | Grading runs in a separate process with no plugin hooks into the builder's session |
| Trust assumption | The config file is owner-controlled and unmodified by the builder | The plugin is honest and its storage is untampered | The ledger writer is owner-controlled, or the chain is externally witnessed | The host is not the evaluated builder |
| Attack surface | Config file editing; session-level rules override project rules (last match wins) | Plugin code and `ctx.storage` | Ledger file and its signing key | Host code, plugin registration |
| Replay / forgery risk | High — rules carry no actor or reason; "always" approvals are permanent and unattributed | High — `ctx.storage` is mutable and unattributed | Low if the chain is anchored outside the builder's writable path; otherwise medium | Low for the verdict, zero for authorization (authorization still happens in the builder's session) |
| Auditability by a third party | Poor: rules are state, not history | Poor: mutable store | Good: chain verification is mechanical and re-runnable | Good for scoring; silent on who approved |
| Failure behaviour | Fail closed in headless mode **[VF]**; fail open in interactive mode if the owner approves | Depends on the hook: `execute.before` can reject with `Tool.Error` **[DC]**; `execute.after` cannot | Fail closed if the chain check fails (by design) | Fail closed if the host cannot start |
| Blocks the action when absent | **Yes** — verified for deny and headless ask **[VF]** | **Yes** for `execute.before` **[DC]**; **no** for `execute.after` | **No by itself** — the ledger records; it does not gate | **No** — grading is downstream |
| Local-first feasibility | Already present | Already present | Requires a new JARVIS component and a key owner | Requires writing a host wrapper; SDK supports it **[DC]** |
| Verdict | Necessary, not sufficient | Necessary, not sufficient | **The only mechanism that satisfies conditions 5 and 8** | Complements C; does not replace it |

### 5.4 Recommended mechanism

**A + B + C, in that order, with D optional.**

- **A** provides the execution boundary (the deny actually stops the tool). **[VF]**
- **B** provides the capture point (`execute.before` is the only hook that can prevent execution **[DC]**), and it is the only place where "prior to execution" can be guaranteed.
- **C** is the only component that satisfies non-fabricability, attribution, and independent verification. It must be written by JARVIS, outside the builder's normal write path, and anchored to a key the builder does not hold.
- **D** is worth evaluating later for the scoring engine, because it gives a genuinely separate execution context — but it does not solve PR-3, since the approval still originates inside the builder session.

**Critical design consequence:** the ledger must be written by a process the builder cannot reach. If the builder can write the ledger file, conditions 5 and 8 fail regardless of hash chaining. **[DP, must be owner-decided — OD-03, OD-27]**

---

## 6. OD-01 … OD-27 capability matrix

| ID | Question | What verification established | State after this review |
|---|---|---|---|
| OD-01 | Core language: Python or TypeScript | Repo is Python-native (the backend's Python module count, measured 2026-11-29 (count withheld)); plugin layer is TypeScript. A Python core behind a thin TS adapter satisfies C2/C4 and keeps the repo-native language. | **Narrowed, still owner's** |
| OD-02 | Transport: subprocess CLI or in-process import | `@opencode/sdk` exists and can host in-process **[DC]**; subprocess isolation is the only option that satisfies C1 (core runs without OpenCode). | **Narrowed → subprocess** |
| OD-03 | Store location and format | Nothing verifiable without building. The security question (who can write it) is now the binding constraint (§5.4). | **Open, owner decision** |
| OD-04 | May the adapter read session transcripts | `ctx.session.context` exists **[DC]**; transcripts contain family data. Consent question is not answerable by inspection. | **Open, owner decision** |
| OD-05 | How is owner approval deterministically observable | **Answered negatively**: OpenCode does not persist approval records **[VF]**. A JARVIS-owned ledger is required. | **Answered — PR-3 requires C** |
| OD-06 | Where version pins and approval records live | Convention only; `DECISIONS.md` exists and is the established pattern in this repo. | **Narrowed** |
| OD-07 | Who authors the core | Owner decision. Nothing in the environment constrains it. | **Open** |
| OD-08 | May the skill instruct running a gate | `ctx.skill.transform` exists, so the skill is not technically inert; the risk in §21 is real and unmitigated. | **Open; recommend read-only** |
| OD-09 | Where the engine runs | the development machine has OpenCode 2.2.0 **[VF]**; the backend host is the backend host. C1 requires the core run offline — satisfied on either machine **[AS]**. | **Narrowed, still owner's** |
| OD-10 | Auto-update handling | Unpinned plugins auto-check in 24 hours **[DC]**. Latest plugin version is 2.4.3 vs installed 2.2.0 **[VF]**. Pinning is the only defensible default. | **Narrowed → pin + contract-test before enable** |
| OD-11 | Headless test mode exists | **Answered yes**: `opencode run` is fail-closed and rejects every `ask` without `--auto` **[VF]**. | **Resolved** |
| OD-12 | Retention and deletion authority for behavioural traces | §30.6 states indefinite retention; OD-12 says it is open. These conflict (§7, C5). | **Open, owner policy** |
| OD-13 | Interaction with existing guard plugins | Four guard plugins are loaded (loop governor, bypass warning, protected files, envsitter guard). Ordering is not documented; `ctx.permission.hook("evaluate")` runs after configured rules and is skipped for explicit denies **[DC]** — so a second plugin cannot see a deny the first one issued. Double-deny is possible; silent bypass ordering is not observable. | **Partially answered; needs an enabled-combination test** |
| OD-14 | Who approves the definition digest, and where is it stored | Depends entirely on the PR-3 ledger (§5.4). Not answerable before OD-05 is closed. | **Open, blocked by PR-3** |
| OD-15 | Weight calibration without violating local-only | Local models exist (a local model server, a local inference endpoint endpoint). Calibration is feasible locally; the cost is measured wall-clock, not free. | **Open** |
| OD-16 | Is Abstention Quality needed in the pilot | RigorBench (arXiv:2606.22678, verified) measures process discipline including abstention. Design precedent is real; necessity is a scope choice. | **Open** |
| OD-17 | What "no side effects when disabled" means | §28.2 enumerates it precisely (no tools, hooks, subscriptions, timers, subprocesses, store access, writes, log entries). That list is testable: assert each is absent when `enabled: false`. | **Answered — the list is the test** |
| OD-18 | Are B/C scored or reported only | §34.2 rule 5 forbids scoring. §17 would need to change. Recommendation: keep reported-only permanently. | **Narrowed** |
| OD-19 | Which hardware metrics are measurable without a new dependency | Local GPU use is **not established** in this environment (torch CUDA returned 0 previously). Peak RSS and CPU time are available from the OS without new packages **[AS]**. | **Partially answered** |
| OD-20 | Difficulty normalization | No scheme exists. §38.3 already restricts claims to same-task comparison until one does. | **Open** |
| OD-21 | Repeat count and acceptable variance | Cannot be set before variance is measured. | **Open** |
| OD-22 | Who may run model-swap experiments | Policy. No environment constraint. | **Open** |
| OD-23 | Telemetry in the §30 store or separate | Separate store is safer: performance telemetry and verdict evidence have different integrity requirements. | **Narrowed, owner's** |
| OD-24 | N for paired overhead runs | §40.3 explicitly refuses to invent a threshold. Correct. | **Open, owner's** |
| OD-25 | Which providers expose usage/cache fields | Not measured for our providers. a cloud provider and a local inference endpoint endpoints exist; field presence is unverified. | **Open — must be measured** |
| OD-26 | Gaming detection for efficiency metrics | §42 has nine rules; every one is marked "Specified; not enforced by any mechanism yet" **[VF: line 2411 is representative of all rows]**. | **Open** |
| OD-27 | OS-level isolation vs worktree isolation | §41.1 correctly records that worktrees isolate files only **[VF]**. Given T1–T5, file isolation is insufficient for any trial that measures the builder. | **Narrowed → worktree is not sufficient** |

**Net effect:** 1 resolved (OD-11), 1 answered negatively and thereby design-determining (OD-05), 9 narrowed, 16 genuinely open. Twenty-one ODs are marked blocking for some stage in §33; six (OD-01, 02, 06, 08, 12, 16) are marked non-blocking. That split is correct, but OD-08 and OD-12 are more dangerous than "non-blocking" implies: a skill that instructs execution and indefinite retention of family behavioural traces are both safety issues, not scheduling issues.

---

## 7. Contradiction register

| # | Contradiction | Exact evidence | Resolution |
|---|---|---|---|
| C1 | §24.3 registers **four** tools; §34.5 rule 2 says the adapter "exposes at most two additional tools **over the existing set**". If "existing" means the §24.3 four, the ceiling becomes six. | Line 1610–1613 lists `status`, `gate`, `report`, `compare`; §34.5 rule 2 is the ceiling. | Clarify: the ceiling is four total. **[DP fix]** |
| C2 | §28.1 is titled "Five distinct states" and lists **six** rows. | Line 1817 heading; lines 1821–1826 are six rows. | Rename to six states. **[VF]** |
| C3 | §29.1 states "this is the mechanism PR-3 would supply" while §6.5 and §14 mark PR-3 **UNVERIFIABLE and blocking**. | §29.1 text versus the §6.5 prerequisite table row for PR-3. | §29.1 must say plainly that the mechanism does not exist and is not implemented. |
| C4 | §30.6 states indefinite retention of behavioural traces; OD-12 says retention and deletion authority are open owner policy. | §30.6 text; OD-12 in §33. | Pick one. Indefinite retention of family behavioural traces is a standing risk. |
| C5 | §34.6 method 1 relies on vendor methodology while §17.1b states "Zero L1 gates are operational for builder evaluation". A method that cites vendor numbers cannot be an L1 gate. | §17.1b states zero operational L1 gates; §34.6 method 1 is the vendor-methodology row. | Label method 1 as non-gate reference material. |
| C6 | §25.2 permits the skill to guide a gate under conditions; §34.5 rule 3 says the skill "remains read-only and never instructs execution"; OD-08 leaves the question open. | Line 2160 vs §25.2 item 3 vs line 2061. | Resolve in favour of read-only; make OD-08 non-open. |
| C7 | §39.3 rule 3 (trace completeness) conflicts with §39.4's completeness requirement in a way that makes both unsatisfiable for cancelled runs: the existing JARVIS trace substrate clears `_trajectory_steps` before `record_trace` runs, so tool calls are recorded as cancelled. | `the WebSocket handler (file and line withheld)` clears steps before `record_trace` at `:2726`; six of the recorded spans (total count withheld) carry FR tool_calls, all cancelled. | §39 claims alignment with the A1 substrate; the substrate currently cannot produce complete traces. State that as a dependency, not as a satisfied condition. |
| C8 | §42 lists nine anti-gaming rules; the enforcement column for every row reads "Specified; not enforced by any mechanism yet". | One representative row is quoted below; all nine rows carry the same text. | Correct as written, but the section heading should say "rules, none yet enforced". |
| C9 | Three different scan-count claims for the same sanitization event. | `project/status.md` line 45: "a 54-token scan of all 15 committed files: 0 hits". `CHANGELOG.md` line 71: "a broad 60-token pass followed by a 54-token pass". `docs/audits/specification-audit-history.md` line 52: "a broad 65-token first pass, then a 48-token pass". | Three files, four numbers, no versioned token list. Unresolvable without publishing the token list. |
| C10 | The public spec claims to withhold internal identifiers, and the same file contains them. | The public specification header's provenance row: "Internal source identity | (internal size withheld) bytes, (internal line count withheld), SHA-256 `(internal hash withheld)`" — the internal spec's own hash. Line 2448 contains `(internal count withheld)`. | See §12. |

---

## 8. Four-dimension review

**A. Builder excellence (quality).** The design is mature. The critical-gate-first scoring (§10.1, §15.2) is right: a critical gate FAIL or UNVERIFIABLE voids the trial regardless of efficiency. The weakness is that no L1 gate exists yet (§17.1b **[VF]**), so the dimension is currently unevaluable.

**B. Harness excellence.** Sound in principle, untested in practice. PR-1, PR-2, PR-4, PR-5, PR-6, PR-7 are all "not established" **[VF]**. Only PR-3 is explicitly marked UNVERIFIABLE, and this review shows it is the only one that cannot be closed by OpenCode alone.

**C. Runtime efficiency.** The design is careful (§40 overhead measured, §34.2 rule 5 no scoring, §38.3 no cross-task claims without normalization). The problem is OD-25: none of the providers in use have been measured for usage/cache field exposure, so CE-01 and CE-06 are specified against data that may not exist. **[UQ]**

**D. Improvement verification.** The strongest anti-gaming section in the document, and the weakest mechanically: nine rules, zero enforcement mechanisms **[VF]**. This is the cheapest thing to fix: enforcement can come from the same ledger that solves PR-3.

---

## 9. Challenge to the core / plugin / skill split

1. **The plugin is the weakest link, and the design knows it but does not act on it.** §24.5 requires "positive evidence of registration rather than absence of an error" — good. But the loader hazard §24.1 describes is sourced from unverified third-party issue reports (anomalyco/opencode #52321, stablyai/orca #22617, rtk-ai/rtk #2516, all marked "not verified in this environment"). A design dependency should not rest on unverified reports. **[VF: the spec itself labels them unverified]**

2. **`ctx.permission.hook("evaluate")` cannot see explicit denies [DC].** A guardrail plugin that wants to log every authorization decision cannot observe a deny made by config. It can only observe what reaches the hook. This makes plugin-side logging structurally incomplete — reinforcing the need for mechanism C.

3. **`ctx.session.update({permissions:[…]})` [DC] is a privilege-escalation surface.** Any plugin can add allow rules at session scope, and because last-match-wins puts session rules after project rules **[DC]**, a plugin can override the deny floor for that session. The spec does not address this. Recommendation: the adapter's own permission set must be declared in config and a contract test must assert it never writes permissions.

4. **The skill layer has no enforcement teeth.** A skill is instruction text. It cannot be trusted to prevent execution, and `ctx.skill.transform` means a plugin could add skills. D-1 is policy, not physics **[VF]**.

5. **The core is not specified as an interface.** No CLI signature, no exit-code contract, no condition-record schema on the wire. Without these, §26 is not a contract. **[UQ]**

6. **Two machines, one engine.** OD-09 is unresolved. C1 requires the core run without OpenCode — satisfied on both machines **[AS]**. The compatibility matrix §27.2 is empty, so the choice cannot be made on evidence.

---

## 10. Security and governance review

**Correct in the design:**
- Self-grading prohibition (§1.2, §21.1) is correctly stated and correctly placed.
- "Independence is not agent count" is stated in the public governance document and is the right correction to the common mistake of treating multiple agents on one model as independent reviewers.
- Fail-closed defaults for headless execution are verified **[VF]**.
- `execute.before` rejection is the only reliable in-band stop **[DC]**.

**Gaps:**
1. **No non-repudiation.** Nothing in the design makes a verdict attributable to a person rather than to a process.
2. **No revocation path.** Saved "always" approvals are permanent allow rules with no actor, reason, or revocation record **[VF]**. A design that depends on owner approval cannot support withdrawal.
3. **No separation between the store and the evaluated agent.** §30.3's "no post-trial editing" is a rule, not a mechanism.
4. **Version-pinning policy is a question, not a rule.** OD-10 leaves it open while the environment has already drifted 2.2.0 → 2.4.3 **[VF]**.
5. **Retention of behavioural traces is indefinite (§30.6)** while OD-12 treats it as open **[VF]**. Family behavioural traces on a family machine is a standing privacy exposure.
6. **The `stale action` problem.** Guardrail text anywhere that references `doom_loop` or `lsp` as permission actions is wrong for current V2 **[VF]**.

---

## 11. Comparative research — what the field actually does

| Framework | Licence (verified) | Mechanism worth adopting | Directly relevant to |
|---|---|---|---|
| Inspect AI (`UKGovernmentBEIS/inspect_ai`) | MIT, pushed 2026-11-30 **[VF]** | `unscored` scoring policy with `ScoreReason` actor attribution (docs `scoring-policy.qmd`, 29 occurrences of "unscored", 2 of `ScoreReason`); `grader_nonce` anti-forgery (6 occurrences in `model-graded.qmd`); `human_approver` / `auto_approver` approval model (14 and 5 occurrences in `approval.qmd`); argument-level access control; regrade without re-running | PR-3 (attribution + nonce), §42 (auditability), OD-15 |
| harbor + terminal-bench | Apache-2.0, pushed 2026-11-25 **[VF]** | Container-level isolation and reproducible trial environments; trial definition as versioned artifact | OD-27, PR-4, PR-5 |
| tau2-bench | MIT, pushed 2026-11-21 **[VF]** | Domain policy as a first-class, machine-checkable object | §16 rubric formalisation |
| LiveBench | NOASSERTION **[VF]** | Contamination control through continuously refreshed tasks | §9.3 local-only constraint conflicts with continuous refresh |
| openai/evals | NOASSERTION **[VF]** | Test-as-data registry with versioned graders | §17 gate registry |
| agent-lens-bench | Apache-2.0 **[VF]** | Trajectory-level inspection separate from outcome scoring | §39 trace model |
| RigorBench (arXiv:2606.22678) | paper **[VF: arXiv API returned the title]** | Measures engineering process discipline, including abstention | §16, OD-16 |

**Patterns that the spec should adopt and does not yet specify:**
1. **Unscored-with-reason** as an explicit state. §7.7 has UNVERIFIABLE but not a record of *who* decided a score was unobservable and *why*.
2. **A nonce per grading event.** Inspect AI's `grader_nonce` prevents replay of a judge's answer. §30 has no equivalent.
3. **Regrade without re-run.** If the rubric changes, the trial evidence is still valid and can be re-graded with a new definition digest, recorded separately. §32 does not allow this.
4. **Explicit approver role.** Inspect AI separates `human_approver` from `auto_approver`. JARVIS has no role model for approval.

---

## 12. Publication and provenance discrepancies

These are factual discrepancies between what the public repository claims and what it contains. All measured 2026-11-30.

| Claim in the repository | Measured reality |
|---|---|
| "The published edition contains no private identifiers. Verified by a 54-token scan of all 15 committed files: 0 hits." (`project/status.md`, "What is verified" table) | The public spec contains **two 64-character hex hashes**, one of which (`(internal hash withheld)`) is the SHA-256 of the **internal** specification, plus the internal identity line "(internal size withheld) bytes, (internal line count withheld)" (public spec line 22), the internal record count `(internal count withheld)` (§43 revision table, v1.5 audit row), and `a local model server` twice (the comparison tables in §31 and §34). |
| "a broad 60-token pass followed by a 54-token pass" (`CHANGELOG.md`, "Public edition" entry) | Conflicts with `docs/audits/specification-audit-history.md`, "Publication sanitization": "a broad 65-token first pass, then a 48-token pass". Three files, four different scan sizes. |
| Redaction is explicit and consistent | 46 occurrences of "withheld" markers are present and correctly formatted; generic labels are used. This part of the claim is accurate. |
| Machine names, absolute Windows paths | Zero matches for the machine-name, host-name, and account-name tokens in the scan list; zero absolute Windows or network-share paths found. **[VF]** |
| Internal counts | Only one internal record count and one internal file size survived; every other internal count checked in the scan list is absent from the published files. **[VF]** |
| Ports | The `:\d{4}` matches found are **false positives**: they are arXiv identifiers (`arXiv:2607.06624`, `arXiv:2606.22678`), not internal endpoints. **[VF]** |

**Assessment:** the sanitization work is mostly correct, but two classes of leak survived: the internal spec's own identity (bytes, lines, hash) and one internal record count. The scan-count claims are unverifiable because no token list is published, and they are internally inconsistent.

**Additional risk:** publishing the internal spec's SHA-256 publicly means anyone can prove which file is the internal master, which weakens the provenance argument the internal document relies on.

### 12.1 Corrections applied on 2026-11-30

| Finding | Action taken in this edition | Verification |
|---|---|---|
| Internal master identity published (bytes, lines, hash) | Removed from the specification header and from the §43 v1.5 audit row; replaced with explicit "withheld" wording | **[VF]** — re-scan of all published files shows no internal hash or internal size |
| One internal record count published (the byte size of an internal revision of the specification) | Removed from the §43 revision row; the audit-history entry that retained it is rewritten to state what the number was and why it is now withheld | **[VF]** |
| A specific internal port named in §34's sandbox table | Replaced with "the local API server's port" | **[VF]** |
| Local model-server provider named twice | Replaced with "local model server" | **[VF]** |
| Internal file:line citations in §12 and §25 evidence rows | Replaced with "(file and line reference withheld)" | **[VF]** |
| Internal data-store and configuration file names | Replaced with generic descriptions plus "(name withheld)" | **[VF]** |
| Scan-count claims inconsistent across three files | Replaced by a single, published procedure with an explicit token list: [Sanitization procedure](../publication/sanitization-procedure.md) | **[VF]** |

No design rule, verdict, requirement, or finding was changed by these corrections. They are identifier redactions only, recorded in the specification's §43 revision table as "v1.8 public-edition corrections".

**Deliberately retained, and why:** the project name "JARVIS" (used to distinguish the builder from the runtime), the generic OpenCode configuration file names (`opencode.json`, `.opencode/`, `AGENTS.md`), and the names of the deterministic gate scripts in §2.3. These identify structure, not content or secrets, and the design cannot be checked without them. Whether the project name itself should appear in a public repository is an **owner decision** and is listed in §15.

---

## 13. Recommended corrections

| # | Correction | Section affected | Why |
|---|---|---|---|
| R1 | Replace §29.1's "the mechanism PR-3 would supply" with an explicit statement that the mechanism does not exist and must be built as a JARVIS-owned hash-chained ledger outside the builder's write path. | §29.1 | Prevents a reader from believing PR-3 is nearly done. |
| R2 | Add a §5-style PR-3 alternatives analysis (the four mechanisms in this review) to the spec. | §14 | The spec currently asserts the requirement without comparing solutions. |
| R3 | Change §24.5 D-1 from a statement of fact to an enforceable contract-test assertion. | §24.5, §27.3 | `ctx.skill.transform` exists **[DC]**; policy needs a test. |
| R4 | Resolve C1 (four tools vs "at most two additional"). | §24.3, §34.5 | Ambiguity in the tool ceiling. |
| R5 | Fix §28.1 heading to "six states". | §28.1 | Table has six rows. |
| R6 | Pin the compatibility matrix to a version and state that every claim is 2.2.0-scoped. | §27.2 | Version drift measured: 2.2.0 installed, 2.4.3 published. |
| R7 | Add a permissions-declaration rule: the adapter declares its permission set in config and a contract test asserts it never calls `ctx.session.update` to add allow rules. | §24.5, §27.3 | Session-scoped rules override project rules (last match wins **[DC]**). |
| R8 | Reconcile §30.6 retention with OD-12 and add a retention policy decision. | §30.6, §33 | Indefinite retention of behavioural traces is a privacy risk. |
| R9 | Add a nonce per grading event and an `unscored-with-reason` record with actor attribution, following Inspect AI. | §30, §17 | Closes the replay and attribution gaps. |
| R10 | Remove `doom_loop` and `lsp` from any guardrail or permission discussion. | anywhere | Not current V2 actions **[VF]**. |
| R11 | Define the core's CLI contract: arguments, exit codes, condition-record schema. | §23, §26 | §26 is currently not an interface. |
| R12 | Add a revocation path for approvals; note that OpenCode's "always" approvals are permanent and unattributed **[VF]**. | §18.3, §21 | Without it, PR-3 condition 5 fails. |
| R13 | Correct the public repository's scan claims and remove the internal identity line and the `(internal count withheld)` count. | Public repo | §12. |
| R14 | Choose and add a LICENSE. | Public repo | Currently none; three of the six comparison frameworks are MIT or Apache-2.0, so an unlicensed public spec has no licence relationship to the work it cites. |

---

## 14. Decisions that belong to the owner and cannot be made by the builder

1. **PR-3 architecture** — approve mechanism C (external hash-chained ledger) and decide who controls the anchor key. Without this, OD-05, OD-14, and every milestone gate stay blocked.
2. **OD-03** — store location, format, and write-path separation.
3. **OD-04** — whether the adapter may read session transcripts, and under what consent.
4. **OD-07** — who authors the core.
5. **OD-09** — which machine runs the engine.
6. **OD-12** — retention period and deletion authority for behavioural traces (currently indefinite).
7. **OD-15** — weight calibration method under the local-only constraint.
8. **OD-16** — whether Abstention Quality is in the pilot.
9. **OD-18** — whether efficiency ever becomes a scored dimension (recommend: never).
10. **OD-21** — repeat count and acceptable variance.
11. **OD-24** — N for overhead measurement and the acceptable overhead ceiling.
12. **OD-27** — OS-level isolation or worktree isolation for efficiency trials.
13. **Licence** for the public repository (none currently).
14. **Visibility and branch protection** for the public repository.
15. **Whether to correct the published repository** (§12 findings) — this review did not touch it.

---

## 15. Items that cannot be resolved without running something

| Item | What must be run | Why it cannot be decided by reading |
|---|---|---|
| §27.2 compatibility matrix (all rows) | Contract tests on 2.2.0 and 2.4.3 | API behaviour differs between versions; docs do not state behaviour under hook conflicts |
| PR-5 worktree creation | One `ctx.worktree.create` call in a disposable repo | Only listing has been exercised |
| OD-13 plugin interaction | Load the engine alongside loop governor, bypass warning, protected files, envsitter guard and observe ordering | `permission.hook("evaluate")` is skipped for explicit denies **[DC]**; ordering is not documented |
| OD-25 provider usage/cache fields | One probe per provider endpoint | Field presence is an implementation detail of each provider |
| OD-19 hardware metrics | Measure CPU time, peak RSS, GPU presence on both machines | Environment-dependent; local GPU presence is not established |
| Overhead (§40) | Paired runs | By definition requires N runs |
| Any verdict under §7.7 | A trial | Zero L1 gates are operational **[VF]** |

---

## 16. v1.9 correction plan (documentation only)

**Phase 1 — internal consistency (no new content):** R1, R2, R4, R5, R10. Estimated 5 edits, no new files.

**Phase 2 — interface definition:** R11 (core CLI contract), R3 (contract-test assertions for D-1 and permission self-limitation). Adds one new section (§23.4 "core CLI contract").

**Phase 3 — security model:** R7, R9, R12. Introduces the nonce, the unscored-with-reason record, and revocation. These become the design that PR-3 depends on.

**Phase 4 — version and environment scoping:** R6, plus filling §27.2 with "unverified, 2.2.0-scoped" for every row until contract tests run.

**Phase 5 — publication hygiene:** R13, R14. Requires owner authorization to touch the public repository; nothing in Stage 0.5 authorizes it.

**Exit condition for v1.9:** every claim in the spec is labelled as verified, documented, proposed, assumed, or unresolved; every blocking prerequisite has a named mechanism; and no claim in the spec contradicts another.

---

## 17. Definition of design readiness

A design is ready for Stage 1 when **all** of the following are true:

1. Every requirement has a named mechanism, not a description of one.
2. Every prerequisite is either satisfied with recorded evidence or explicitly marked blocked with a path to closure.
3. The compatibility matrix is filled with measured results, not vendor documentation.
4. No section contradicts another (zero unresolved entries in the contradiction register).
5. Every open decision has a clear owner and a stated consequence of leaving it open.
6. The security model names its trust root and states who controls it.
7. The publication record matches the artefact: claimed scans reproduce, and no internal identifier appears in public files.

**Current score against those seven:** 1 partially met, 2 partially met, 3 not met (empty matrix), 4 not met (ten entries in §7), 5 partially met, 6 not met, 7 not met.

**By the owner's own definition of "best" (no meaningful measured gain left from further iteration):** the design has reached the point where further design iteration produces no measurable improvement **until measurement is possible**. That point is now. The remaining work is not design; it is (a) closing the ten contradictions, (b) deciding PR-3's mechanism, and (c) running contract tests.

---

## 18. Blockers

| Blocker | Status | What unblocks it |
|---|---|---|
| **PR-3 (authorization observability)** | Hard blocker. Verified that OpenCode provides no durable, attributable authorization record **[VF]** | Owner approves a JARVIS-owned hash-chained ledger (§5.4) and decides its trust root |
| OD-05, OD-14 | Blocked by PR-3 | Same |
| §27.2 compatibility matrix | Empty "Not established" **[VF]** | Contract tests on 2.2.0 and 2.4.3 |
| Zero operational L1 gates (§17.1b) | Not closable by design work **[VF]** | Stage 1 authorization |
| Ten contradictions (§7) | Closable by documentation | Owner approves v1.9 Phase 1 |
| Publication integrity (§12) | Facts established; remediation not authorized | Owner decision to edit the public repository |
| No LICENSE in the public repo | Owner decision | Owner choice |
| Version drift 2.2.0 → 2.4.3 | Measured **[VF]** | Pin or test before enabling |

---

## Restrictions observed

This Stage 0.5 pass performed **research, inspection, and analysis only**. No implementation, fixture, test, store, script-as-artifact, automation, installation, registration, enablement, or trial was created. No runtime, configuration, or permission change was made. No baseline was pinned.

- The internal specification was **read, not modified**. Its identity after this review is unchanged: (internal size withheld) bytes, (internal line count withheld), 0 CR, SHA-256 `(internal hash withheld)`.
- The public repository and its local clone were **not modified**. HEAD remains `ed4dccf3200397d7996e61f72842acc78f763511`. No commit, push, staging, reset, clean, or history rewrite was performed in any repository.
- The JARVIS repository remains at HEAD `(internal commit hash withheld)` with 33 modified/untracked entries and nothing pushed. The only new file is this report.
- Protected files (`AGENTS.md`, `SOUL.md`, `config.yaml`, `CORE.md`, `opencode.json`) were read for hashes only; none were written.
- No secret value was printed in this document.

**This report does not request approval for Stage 1.** It identifies what must be decided and measured before Stage 1 can even be considered.
