# Open design decisions

Extracted verbatim from specification §33. Each row is an **unresolved** decision: a question the design deliberately does not answer, the analysis needed to answer it, and whether resolving it is a precondition for a specific stage.

None of these are resolved by publishing this repository. Resolving one is an owner decision, not a merge.

| ID | Question | What it requires | Blocks which stage |
|---|---|---|---|
| OD-01 | Core language: Python (repo-native) or TypeScript (plugin-native)? | Owner decision; §23.2 C2 favours Python subprocess isolation | No |
| OD-02 | Transport: subprocess CLI or in-process import? | Test both against §23.2 C1/C4 on this machine | No |
| OD-03 | Store location and format: bundles plus a SQLite index under `data/builder-eval/`? | Owner approval; §8.3 requires it | Yes for stage 1a |
| OD-04 | May the adapter read session transcripts for evidence, and under what consent? | Privacy and contamination analysis; project data is family data (§30.6) | Yes for P2/P3 evidence |
| OD-05 | How is owner approval made **deterministically observable** (PR-3)? Approval prompts and deny, but a durable, attributable approval record must be produced and verified | Design + implementation + independent verification | **Yes — PR-3 is UNVERIFIABLE and blocking (§6.5, §14)** |
| OD-06 | Where are version pins and approval records stored: the decisions log, the store, or both? | Convention decision consistent with the project's agent manual | No |
| OD-07 | Who authors the core: owner, or builder under explicit Stage-1 authorization with owner-approved logic (§18.3)? | Owner decision | Yes for stage 1a |
| OD-08 | May the skill instruct running a gate at all, or only reading status and reports? | Risk analysis: a skill that instructs execution can induce unauthorised runs (§21) | No |
| OD-09 | Where does the engine run: the dev machine (OpenCode v2.2.0 measured) or the backend host? | §11.2 isolation model plus §27.2 matrix per machine | Yes for stage 1b |
| OD-10 | How is an automatic update handled: block version ranges entirely, or require contract tests before enabling? | Policy decision; documentation confirms a 24-hour auto-check for unpinned plugins | Yes for activation |
| OD-11 | Does the builder provide a headless or scripted test mode adequate for contract tests (§27.3)? | Documentation and hands-on verification; unverified here | Yes for stage 1b |
| OD-12 | Retention period and deletion authority for evidence containing behavioural traces | Owner policy; §30.6 leaves it open | No |
| OD-13 | Interaction with existing guard plugins (loop governor, permission guard, protected files, bypass warning): ordering, conflicts, double-denial? | Read their documented behaviour and test the enabled combination | Yes for stage 2 |
| OD-14 | How is the definition digest "approved" and by whom, and where is the approved digest list kept? | Needs the §18.3 approval record mechanism, which depends on PR-3 | **Yes** |
| OD-15 | How are weights calibrated (§17.2) without violating §9.3's local-only constraint? | A calibration procedure using existing local models or owner judgment | Yes for Milestone B |
| OD-16 | Is the Abstention Quality dimension needed in the pilot, or only after Milestone A? | Design decision; RigorBench precedent (§31.3) | No |
| OD-17 | What exactly counts as "no side effects when disabled", and how is it tested? | Contract test §27.3 item 6 must define observable side effects | Yes for stage 1b |
| OD-18 | Are efficiency metrics (B, C) reported only, or do they become a weighted scoring dimension? | Owner decision. §34.2 rule 5 currently forbids scoring them; §17 would have to change | Yes for Milestone B |
| OD-19 | Which hardware and runtime metrics can be measured locally without a new dependency (CPU time, peak RSS, VRAM, GPU presence)? | Hands-on measurement on both machines. Local GPU use is **not established** in this environment | Yes for CE-09 |
| OD-20 | How is task difficulty normalized so different task classes can be compared? | A normalization scheme with owner-approved definitions. Until it exists, only same-task comparisons are admissible (§38.3) | Yes for cross-task claims |
| OD-21 | How many repeat trials per condition are required before an improvement claim is admissible, and what variance is acceptable? | Owner decision plus empirical variance data (§38.2 rule 3) | Yes for Milestone C |
| OD-22 | Who may run a model-swap experiment, and may its results ever influence builder scoring or persona design? | Policy decision consistent with §18.6 and §34.2 rule 4 | Yes for any model change |
| OD-23 | Does performance telemetry live in the §30 evidence store, or in a separate store? | Storage decision subject to §8.3 and OD-03 | Yes for stage 1a |
| OD-24 | How many paired runs (N) are required for instrumentation overhead, and what overhead is acceptable? | Owner decision; §40.3 states explicitly that no threshold is invented here | Yes for any instrumented trial |
| OD-25 | Which providers actually expose usage and cache fields, and in what shape? | Must be measured, not assumed. Currently unverified for our providers | Yes for CE-01 and CE-06 |
| OD-26 | How is gaming of efficiency metrics detected and audited over time? | An audit procedure built on §42 rules; not yet defined | Yes for Milestone C |
| OD-27 | Is OS-level isolation (separate process, restricted user, path allowlist, resource ceiling) required before any efficiency trial, or is worktree isolation sufficient? | Risk decision. §41.1 records that worktrees isolate files only | Yes for stage 1b |

## Reading the register

- **Two entries are blocking in the strongest sense:** OD-05 (PR-3 observability) and OD-14 (definition-digest approval), because both depend on an approval-record mechanism that does not exist.
- **Four decisions change the scoring model** (OD-15, OD-16, OD-18, OD-21) and cannot be made before the owner authorizes calibration work.
- **Three decisions are safety decisions, not performance decisions** (OD-08, OD-13, OD-27).
