# Changelog

Every revision of this specification is documentation-only: no code, fixture, script, database, worktree, trial, configuration change, or runtime behaviour is created or changed by any of these entries. Dates are the dates the revision was written, not the date anything was implemented.

## 2026-11-30 — publication integrity corrections (design documents only)

No design rule changed. What changed is the record of what was published and how it was verified:

- Published the **Stage 0.5 design closure review** (`docs/audits/stage-0.5-design-closure-review.md`): PR-3 shown to be unsatisfiable with builder-native mechanisms, ten internal contradictions in v1.8, a four-option comparison for the authorization mechanism, version drift measured (2.2.0 installed against 2.4.3 published), and fifteen owner decisions.
- Published the **sanitization procedure** with the exact 60-token list, the disposition of every hit, and the scan's blind spots. The earlier scan claims (65/48, 60/54, 54 tokens) are superseded as unreproducible.
- Published the **document inventory** and the **collaboration workflow**.
- Redacted from the specification: the internal master's identity (bytes, lines, hash) in the header and the §43 audit row, one internal record count, a specific internal port, the local model-server provider name, internal `file:line` citations, and private data-store names.
- Re-measured the published specification: 251,165 bytes, 2,478 newlines, 0 CR.

Nothing was implemented, installed, enabled, configured, tested, or run. No stage was authorized.

## v1.8 — 2026-11-29 (current)

Adds harness and runtime-performance evaluation:

- §34 scope: why harness performance belongs to this engine; the four reportable dimensions and the hard non-combination rules; evidence classes for performance claims; measurement-availability labels; placement of the performance logic inside the core; the twelve-method feasibility inventory.
- §35 the condition record every comparison must carry.
- §36 Dimension B — Harness Excellence (HB-01…HB-08).
- §37 Dimension C — Runtime Efficiency (CE-01…CE-09) and its normalization rules.
- §38 Dimension D — improvement verification: the experiment matrix, isolation of model from harness, difficulty normalization.
- §39 the task-level trace and correlation model, including coverage and no-double-counting rules.
- §40 instrumentation overhead must be measured, not assumed.
- §41 isolated, reproducible execution: what hosted sandbox models teach, and what worktrees do not provide.
- §42 protections against optimization gaming.
- §33 extended with OD-18…OD-27.
- Revision history renumbered from §34 to §43.

Vendor numbers quoted in §34–§42 are recorded as **vendor benchmark claims about the vendor's own platform**. They are used nowhere as a target, baseline, or acceptance threshold.

## v1.7 — 2026-11-29

Adds the modular delivery architecture: §22 three-layer design and inherited invariants, §23 the evaluation core, §24 the plugin/tool adapter, §25 the dedicated skill, §26 the core ↔ adapter contract, §27 independence and update resilience, §28 the enable/disable state model, §29 security and governance boundaries, §30 evidence-storage isolation and retention, §31 comparative open-source research (Inspect AI, AgentLens, RigorBench, AgentBench), §32 the build → review → test → activation lifecycle, §33 the open design decision register.

Licence status of the surveyed projects was verified where a repository exists: Inspect AI (MIT) and AgentLens (Apache-2.0) verified; RigorBench licence unverified; AgentBench licence ambiguous.

## v1.6 — 2026-11-29

Corrects the residual findings N-01…N-11 raised by the independent v1.5 audit:

- N-01 snapshot counts were merged across measurements; each snapshot now carries its own dated count.
- N-02 the plans-directory description did not match measurement.
- N-03 no single authoritative verdict vocabulary existed; §7.7 is now the only one.
- N-04 (**high**) ownership of the harness was undefined; §18 and §21.1 now define who may write, approve, and run each part of the evaluation contract.
- N-05 milestones could be read as authorizations; §14 now states they are results and records the PR-3 blocking condition.
- N-06 the scoring table read as a capability inventory; §17.1b states the measured status — zero of the L1 gates are operational for builder evaluation.
- N-07 a mis-cited line in a gate script was corrected and recorded as a correction.
- N-08 an "exit 0" claim was unsupported by the artifact; provenance now lists what the artifact actually stores.
- N-09 a specific commit had been named as "the proposed baseline" while HEAD had moved; §11.1a defines how a baseline is pinned, and no baseline is approved.
- N-10 "unverified" and UNVERIFIABLE were used interchangeably; §7.7 section D separates them.
- N-11 the seven feasible tests are product-side checks; the table now states explicitly that none of them test the evaluated builder directly.

## v1.5 audit — 2026-11-29

An independent, read-only audit of v1.4 returned **CONDITIONAL PASS**. Findings L-09, L-10, L-11, M-11, M-12, L-12, L-13 were confirmed resolved; residual findings N-01…N-11 were raised. The audit modified no file.

## v1.4 — 2026-11-29

Preserved the owner-approval critical gate as UNVERIFIABLE rather than removing it; clarified the L1/L3 boundary; created the prerequisites section (§6.5); preserved the historical Stage 0 snapshot.

## v1.3 — 2026-11-29

Introduced evidence classification: product-test evidence (A), builder-evaluation evidence (B), harness-validation evidence (C). Clarified the scope of deterministic versus rubric grading.

## v1.2 — 2026-11-29

Separated pilot validation from performance measurement; reconciled the grading-layer model with the four-layer L1–L4 model; added the temporal-integrity evidence gate.

## v1.1 — 2026-11-28

Corrected architecture and evaluation weaknesses found in independent review: pilot planning and failure/recovery handling, evidence-source feasibility, the storage decision, baseline versioning, scoring and anti-gaming review; recorded unresolved technical questions.

## v1.0 — 2026-11-28

Initial specification: 15-task target suite, three-task pilot, grading layers, security gates, git isolation, baseline comparison.

## Public edition — 2026-11-29

The specification was published in this repository as a sanitized public edition of v1.8: private paths, machine identifiers, record identifiers, internal counts and sizes, and the identity of private providers and the model were replaced with generic labels or explicit `(withheld)` markers. No rule was removed. No licence was published because none has been chosen. Publication-day corrections (2026-11-29): the audit history and status pages now state the identifier-scan procedure precisely — a broad 60-token pass followed by a 54-token pass over the committed files, with the handful of generic terms retained after review listed explicitly.
