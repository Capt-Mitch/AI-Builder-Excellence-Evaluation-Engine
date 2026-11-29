# Specification audit history

The specification has been revised through design, independent audit, and correction. Every entry below is a documentation change: no audit or revision created code, fixtures, tests, databases, worktrees, trials, configuration, or runtime behaviour.

## Stage 0 — design validation (2026-11-28)

A read-only design pass produced v1.0 and validated the architecture against the environment it would run in: what infrastructure already exists, what evidence sources are actually reachable, and what cannot be measured. The Stage 0 report was returned in-session and not saved as a file, per the task's constraints.

## Independent read-only audit of v1.4 (2026-11-29)

**Verdict: CONDITIONAL PASS.**

Scope: evidence classification, grading architecture, pilot design and temporal integrity, scoring and critical gates, security and authorization, implementation and lifecycle authorization, cross-document consistency, terminology.

Findings L-09, L-10, L-11, M-11, M-12, L-12, L-13 were confirmed resolved. Eleven residual findings (N-01…N-11) were raised and became the v1.6 correction register. The audit modified no file.

## Correction register (§43.1)

| Finding | Severity | What was wrong | Corrected in v1.6 |
|---|---|---|---|
| N-01 | Medium | A snapshot count from one measurement was reported as though it applied to another; counts were merged across snapshots | Each snapshot keeps its own dated, labelled count; an explicit rule forbids merging |
| N-02 | Medium | The plans-directory description did not match measurement | The measurement is recorded (names, sizes, timestamps withheld in the public edition) and the text states plainly that file presence proves nothing about plan capture |
| N-03 | Medium | No single authoritative verdict vocabulary; "unverified", "not feasible", "requires new implementation", "pending" used interchangeably with gate outcomes | §7.7 defines the only vocabulary: PASS / FAIL / UNVERIFIABLE / KNOWN-GAP at check level, derived trial verdicts; §12 classifications are declared non-verdicts |
| N-04 | **High** | The specification never said who owns the harness. The evaluated builder is the only agent able to build it, and §21 authorized it to build PR-1…PR-7 with no independence requirement | §1.2 second fundamental rule; §18 rewritten as ownership of the evaluation contract (owner-owned standards, builder-implemented mechanics, approval-before-use for every grading artifact, a definition of a genuinely independent reviewer, explicit statement that same-model agents are not independent); §21.1 authorization table; §18.4 no retroactive grading |
| N-05 | Medium | §14 listed milestone evidence without stating that a milestone is a result, not a permission; Milestone A could be read as achievable once the harness runs while PR-3 blocks dependent trials | §14 blocking condition: milestones are results; Milestone A requires seeded-failure FAIL behaviour and owner-approved fixtures; any trial depending on the owner-approval gate is UNVERIFIABLE and cannot support A, B, or C; owner risk acceptance does not satisfy PR-3 |
| N-06 | Medium | §17.1 mapped gates to dimensions with no indication of whether any gate exists, so the table read as a capability inventory | §17.1 availability warning plus §17.1b: prerequisite, mechanism exists, independently verified, usable today for every mapped gate. Measured status: **zero of the L1 gates are operational for builder evaluation** |
| N-07 | Low | A wrong line in a gate script was cited as the result-recording reference; that line is inside a credential-prose scan | Corrected to the actual recording functions, re-verified 2026-11-29, with the mis-citation recorded as a correction |
| N-08 | Low | "exit 0" was asserted for a suite run as though artifact-backed; the artifact stores no exit code | Provenance row lists the keys the artifact actually contains; "exit 0" is labelled an operator console observation; a harness needing exit status must capture it itself |
| N-09 | Low | A specific commit was named "the proposed baseline" while HEAD had moved | §11.1 rewritten: no baseline is approved; the observed commit is a historical observation; §11.1a defines the pinning procedure (owner selection, full 40-character hash, working-tree context, purpose, date, immutability) |
| N-10 | Low | "Unverified" and UNVERIFIABLE used as if identical | §7.7 section D defines "unverified" as a prose adjective in the §12 source taxonomy only, never a check outcome |
| N-11 | Low | The seven feasible tests are product-side checks, but the table did not say so, leaving room to read them as evidence of the builder's approval behaviour | A column "tests the evaluated builder directly?" added to every row (all **No**), plus an explicit paragraph mapping the tests to evidence class A and stating that a builder-side approval test requires PR-3, which does not exist |

## What the corrections explicitly do **not** do

No revision of this specification has:

- implemented PR-1 … PR-7, created fixtures, tests, scripts, databases, evidence directories, or worktrees;
- run a gate, a suite, a trial, or a contract test;
- changed any code, configuration, permission, agent, plugin, or automation;
- staged, committed, pushed, or reset anything in any repository;
- pinned a baseline;
- authorized Stage 1 or activation;
- resolved PR-3;
- claimed that any weight, threshold, or rubric is empirically validated.

## Publication sanitization (2026-11-29)

The public edition was produced by a repeatable sanitization pass over the internal v1.8 document. It redacts private paths, machine identifiers, record and automation identifiers, internal counts and sizes, network endpoints, and the identity of private providers and the model.

**Structural verification of the published edition (measured 2026-11-29):** 250,078 bytes, 2,477 lines, 0 carriage returns, UTF-8 intact; 43 top-level sections contiguous 1–43; 138 subsections; 124 distinct section references, none dangling; no malformed table lines; 46 lines carry an explicit `withheld` marker.

**Identifier scan (measured 2026-11-29).** Two passes were run over all 15 published files: a broad 65-token first pass, then a 48-token pass over the committed files restricted to private identifiers. The final pass returned **zero hits** on machine names, account names, network endpoints and ports, record and automation identifiers, internal counts and sizes, commit hashes, provider and model identities, and credential patterns. Terms flagged by the broad pass, reviewed individually, and deliberately **retained** because they are public package names, generic technical vocabulary, or the size of a design document rather than private operational data: `opencode-mem` (8 occurrences across the edition, including the plugin's config filename `opencode-mem.jsonc`, 3), `VRAM` (4), the ordinary word "token" (39), and `105,420` (2) — the byte size of the v1.4 document, recorded in the revision history. No forty-character commit hash appears in any published file.
