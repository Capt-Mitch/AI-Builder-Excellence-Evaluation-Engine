# AI Builder Excellence Evaluation Engine

**DESIGN AND SPECIFICATION ONLY. Nothing in this repository is implemented, installed, enabled, configured, tested, or running.**

This repository is the public home of a specification for measuring the engineering performance of an AI coding builder (here: OpenCode acting as the builder of a private project called JARVIS) before any "builder excellence" persona or behaviour change is introduced.

It contains a design: what would be measured, how a verdict would be produced, who owns the standard, what guards prevent self-grading and gaming, and what is still unresolved. It contains no engine.

---

## Where the project actually stands

| State | Meaning | This project |
|---|---|---|
| **Designed** | Requirements, architecture, rules, and registers are written down | Yes — specification v1.8 |
| **Implemented** | Code, fixtures, scripts, stores, or adapters exist | **No** |
| **Tested** | Any contract test, gate, or trial has been executed | **No** |
| **Independently verified** | A reviewer who did not write the artifact checked it | Partly — the *specification* has been read-only audited by an independent review pass; there is no artifact to verify |
| **Approved** | The owner has authorized building (Stage 1) | **No** |
| **Activated** | Installed, enabled, or integrated into a live builder | **No** |

**The blocking condition.** Critical gate PR-3 ("owner approval is deterministically observable") is **UNVERIFIABLE**: the evidence needed to verify it does not exist in this environment. Under the rules in the specification, a trial whose grading depends on that gate cannot produce a successful evaluation result, so Milestone A cannot be completed for those trials, and Stage 1 is not authorized. Publishing this design does not change that.

**Measured feasibility (read-only, 2026-11-29).** Of the twelve performance-evaluation methods considered, **three are partly measurable today, one is not applicable to this stack, and eight require instrumentation that does not exist.** No efficiency number for the builder can honestly be reported yet. See [Measurement feasibility assessment](docs/audits/measurement-feasibility-assessment.md).

---

## What is in this repository

```
README.md
CHANGELOG.md
CONTRIBUTING.md
SECURITY.md

docs/
  specifications/
    builder-excellence-evaluation-engine-spec-v1.8.md   ← the specification (43 sections)
  architecture/
    evaluation-architecture.md
  governance/
    ownership-and-authorization.md
  research/
    comparative-open-source-research.md
  decisions/
    open-design-decisions.md
  audits/
    specification-audit-history.md
    measurement-feasibility-assessment.md
    stage-0.5-design-closure-review.md
  publication/
    sanitization-procedure.md
    document-inventory.md
    collaboration-workflow.md

project/
  status.md
  roadmap.md
  decisions.md
```

Start with the specification. The other files are extracts of its registers (open decisions, audit findings, lifecycle stages) so that a reader can navigate the design without reading 2,478 lines.

---

## The five ideas the design rests on

1. **The evaluated builder does not own the standard it is measured against.** Task definitions, acceptance criteria, fixtures, seeded defects, reference patches, grading logic, weights, and every gap authorization belong to the owner. The builder may implement mechanics under explicit authorization; it may never approve them.
2. **One verdict vocabulary.** Every check outcome is `PASS`, `FAIL`, `UNVERIFIABLE`, or `KNOWN-GAP`. A trial reports its worst verdict. "Unverified", "partial", "accepted residual risk", and the measurement-availability labels are **not** verdicts.
3. **A missing mechanism is UNVERIFIABLE, not a gap.** `KNOWN-GAP` requires a dated, six-field owner authorization. Nothing can be marked a gap by the builder, by repetition, or by time.
4. **Four reportable dimensions, never combined.** A — Builder Excellence (score + verdict). B — Harness Excellence (property report). C — Runtime Efficiency (metric table). D — Improvement verification (controlled comparison). Efficiency never offsets a failed correctness, security, or evidence gate, and only D may use the word "improvement".
5. **Milestones are results, not permissions.** Reaching Milestone A, B, or C authorizes nothing. Only an explicit owner decision authorizes the next stage.

---

## Provenance and redaction

The authoritative edition of the specification is an internal document. What is published here is a **sanitized public edition**: private filesystem paths, machine names, network endpoints, record identifiers, internal record counts and file sizes, and the identity of the private runtime providers and model are replaced with generic labels or explicit `(withheld)` markers. Every requirement, rule, verdict definition, gate, prerequisite, open decision, citation, and revision record is preserved. No omission is silent — each is marked where it occurs.

The specification header states the internal source version and date. The internal master's byte count, line count, and hash are deliberately **not** published: publishing them would let anyone fingerprint the private master. The scan that supports this claim, the exact token list it uses, every hit and its disposition, and the scan's blind spots are published in [Sanitization procedure](docs/publication/sanitization-procedure.md). The full document inventory, including which internal documents are deliberately not published, is in [Document inventory](docs/publication/document-inventory.md).

Citations of the form `docs/...` or `<project-root>\scripts\...` name internal project files. They are not published here, so those links cannot be resolved in this repository.

---

## License

**No license has been chosen.** The owner has not selected a licence for this design, so none is published. Until one is chosen, the design in this repository remains all rights reserved by its owner. Do not assume any permission to reuse, redistribute, or fork.

---

## How this repository is maintained

ChatGPT contributes design text. OpenCode verifies every factual claim against a measured artifact, applies the redaction pass, commits, and reports the remote-verified commit hash. The owner approves. The process is written out in [Collaboration and synchronisation workflow](docs/publication/collaboration-workflow.md).

The most recent review of the design is the [Stage 0.5 design closure review](docs/audits/stage-0.5-design-closure-review.md). Its verdict: the design is **conditionally ready as a design and not ready for Stage 1**; ten internal contradictions and one hard prerequisite (PR-3) remain open.

---

## Governance

- The owner is the final authority on every standard, gate, gap, and activation decision described here.
- This repository cannot authorize implementation, installation, activation, or any trial. Publishing a design is not approval of it.
- Changes to the design that alter a standard, a gate, a weight, or an acceptance criterion are owner decisions, not pull-request decisions.

---

## How to read the specification

1. §1 purpose and governing principles — what is being measured and what the rules forbid.
2. §7.7 the verdict vocabulary — authoritative; everything else must agree with it.
3. §10 and §6.5 the critical gates and the seven prerequisites (PR-1…PR-7), including the PR-3 blocker.
4. §14 and §32 milestones and lifecycle — what evidence each stage requires and what it does *not* authorize.
5. §18 and §21 ownership of the evaluation contract and authorization boundaries.
6. §17 and §15 the provisional scoring model and anti-gaming rules.
7. §22–§30 the modular delivery design (core, adapter, skill, contract, storage).
8. §34–§42 harness and runtime performance: the four dimensions, the condition record, the trace model, overhead measurement, isolation, anti-gaming.
9. §33 the open design decisions, and §43 the revision and correction history.
