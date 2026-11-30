# Project status

**Last updated: 2026-11-30**

| Item | State |
|---|---|
| Specification version | v1.8 (43 sections, 2,478 lines in the published edition; public-edition corrections applied 2026-11-30) |
| Lifecycle stage | Stage 0 complete; Stage 0.5 design closure reviewed — verdict: conditionally ready as a design, **not ready for Stage 1** |
| Stage 1 (authorization to build) | **Not granted** |
| Implementation | None. No core, adapter, skill, store, fixture, or test exists |
| Activation | None. Nothing is installed, enabled, configured, or connected |
| Baseline | **Not pinned.** No builder baseline exists; commit observations in the spec are dated observations, not approved baselines |
| Builder performance data | **None measured.** No evaluation of the builder has ever been performed |
| Blocking prerequisite | **PR-3** — observable owner-approval decisions — UNVERIFIABLE |
| Open design decisions | 27 (OD-01 … OD-27). The Stage 0.5 review classifies **21 as blocking** and 6 as non-blocking; OD-11 is resolved and OD-05 is answered negatively |
| Licence | Not chosen. No LICENSE file is published |
| Repository visibility | Public (owner decision; unchanged) |
| Internal contradictions in the specification | **10** open, listed in the Stage 0.5 review §10 |

## The blocking condition, stated plainly

Critical gate PR-3 requires that an owner's approval decision be recorded and observable together with the action it authorized. No such mechanism exists. Under §7.7 rule 5 and §10.2 rule 9:

- a critical gate whose subject cannot be observed is **UNVERIFIABLE**;
- an UNVERIFIABLE critical gate prevents a successful evaluation result for the trial;
- the affected pilot trials cannot support Milestone A, and therefore Milestones B and C cannot be established from them;
- the owner accepting PR-3 as residual risk does **not** satisfy it and authorizes nothing.

Until PR-3 is technically resolved and independently verified, Milestone A cannot be completed for any trial whose grading depends on the owner-approval gate.

## Measured feasibility (read-only, 2026-11-29)

Twelve candidate performance-measurement methods were assessed:

- **3 partly measurable** today (task set, time per task, isolated execution) — each with heavy caveats;
- **1 not applicable** to this stack (deferred tool loading);
- **8 require instrumentation that does not exist** (usage accounting, tool-call fidelity, retry overhead, schema overhead, cache reuse, trace correlation on the builder path, paired overhead runs, model-task fit).

Zero of the L1 deterministic gates are operational for builder evaluation.

## What is verified, and to what standard

| Claim | Status |
|---|---|
| The specification is internally consistent (contiguous sections, resolvable cross-references, well-formed tables) | Verified by automated structural check of the published edition |
| The published edition contains no identifier from the published token list, except those explicitly dispositioned as retained | Verified by the 2026-11-30 scan of all 18 files in the repository using the 60-token list and 6 pattern classes published in the sanitization procedure. Earlier claims of "54", "60", "65", and "48" token passes are superseded: no token list was published with them |
| The design works | **Unverified.** Nothing has been built or run |
| The surveyed prior projects' licences | Verified where a repository exists; RigorBench unverified, AgentBench ambiguous |
| Vendor performance numbers | Unverified vendor claims about their own platform; used nowhere as targets |

## Open items

0. Whether the project name "JARVIS" should appear in a public repository at all (owner decision; the README currently names it).

1. Licence choice (owner decision).
2. PR-3 resolution — design, implementation, independent verification.
3. OD-01 … OD-27, of which OD-05 and OD-14 gate the earliest stages.
4. A decision on whether OS-level isolation is required before any efficiency trial (OD-27).
5. Retention and deletion policy for behavioural evidence (OD-12).
