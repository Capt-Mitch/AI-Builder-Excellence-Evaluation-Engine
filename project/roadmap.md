# Roadmap

The roadmap is the lifecycle from specification §32 plus the milestones from §14. Every stage is a **separate owner decision**. Completing a stage produces evidence; it never produces permission. No stage below has been started.

## Stage 0 — design (complete)

**Gate:** design complete and independently audited.
**Status:** done. Audit verdict: conditional pass; eleven residual findings corrected in v1.6; performance scope added in v1.8.
**Owner decision:** whether to authorize Stage 1. **Not granted.**

## Stage 1a — core built, inactive

**Gate:** the core exists, runs offline, satisfies the four independence conditions (C1–C4), and its definitions are owner-approved.
**Requires:** OD-01, OD-02, OD-03, OD-06, OD-07, OD-23.
**Evidence:** offline test results, an accepted core artifact.
**Not started.**

## Stage 1b — adapter built, disabled

**Gate:** contract tests pass for a named builder version; the compatibility matrix cell is filled with a dated result.
**Requires:** OD-09, OD-11, OD-17, OD-27, and PR-1.
**Evidence:** dated contract-test results for a specific version.
**Not started.**

## Stage 1c — skill authored, not auto-invoked

**Gate:** the skill text is reviewed against the skill rules and its permission is set to `ask`.
**Requires:** OD-08.
**Not started.**

## Stage 2 — independent package review

**Gate:** reviewed by a reviewer who did not write it, plus a security review, plus reproduction of the contract tests.
**Requires:** OD-13 (interaction with existing guard plugins).
**Not started.**

## Stage 3 — end-to-end dry run in isolation

**Gate:** a worktree trial using owner-authorized fixtures, with PR-3 observability demonstrably working.
**Requires:** PR-2 … PR-6, OD-04, OD-05, OD-14.
**Blocked by PR-3.** Not started.

## Stage 4 — activation

**Gate:** explicit owner authorization naming install, enablement, and which tools may run.
**Concretely:** a config entry with an exact pinned version, `enabled: true`, the skill present with autoinvoke false and permission `ask`, the store created, and a dated decision record.
**Not authorized.**

## Stage 5 — operation under review

**Gate:** Milestone A evidence before any builder-performance claim.

---

## Milestones (§14) — results, never authorizations

| Milestone | Meaning | Evidence required | Status |
|---|---|---|---|
| **A — harness validated** | The evaluation machinery itself works: tasks run in isolation, grading is reproducible, evidence is captured, isolation holds, a seeded failure produces FAIL, and the fixtures and grading logic were owner-approved before use | All gates the trial depends on are observable | Not achieved. Blocked for dependent trials by PR-3 |
| **B — baseline established** | OpenCode's engineering performance measured against defined tasks with a validated harness | A pinned baseline and its working-tree context; calibrated weights | Not established |
| **C — improvement demonstrated** | Repeatable, evidence-supported improvement against the immutable baseline under equivalent conditions | Repeat trials, variance data, difficulty normalization | Not possible without B |

## Sequencing note from the owner

The engine is built **before** the Builder Excellence Persona, and the persona is not introduced until the engine can measure the difference it is supposed to make. Measurement first; behaviour change second.

## What the roadmap explicitly excludes

Nothing on this roadmap has been implemented, installed, enabled, configured, tested, or run. A roadmap entry is a proposal for an owner decision, not a statement of progress.
