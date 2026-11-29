# Contributing

This repository holds a **design**, not a product. Contributions are edits to a specification and its registers. There is nothing to build, install, run, or test here, and a pull request cannot change the project's authorization state.

## What a contribution may be

- A correction to a rule, definition, or register entry.
- A clarification of an ambiguity in the specification.
- A proposed alternative for an open design decision (OD-01…OD-27), stated as a proposal with its trade-offs.
- A citation of prior work, labelled with its evidence class (documented capability, vendor benchmark claim, independent research, or design decision) and the date it was read.

## What a contribution may not be

- Code, fixtures, seeded defects, scripts, databases, adapters, skills, or tests for the engine. Implementing any of these requires an explicit owner authorization for Stage 1, which has not been granted.
- A change to a task definition, acceptance criterion, expected result, fixture, reference patch, grading rule, weight, rubric, or threshold. These belong to the owner (§18, §21).
- A change that converts a gate from UNVERIFIABLE to PASS, or a prerequisite from unsatisfied to satisfied. Only evidence the owner inspected can do that, and only the owner may record it.
- A claim of measurement, baseline, target, or improvement. There is no measured builder performance data in this project, and inventing one violates §15 and §42.
- Secrets, private paths, machine names, credentials, internal record counts, or identifiers of private systems. Every published file is sanitized.

## Rules the specification imposes on the text itself

1. **One verdict vocabulary.** Every outcome word in the document must be `PASS`, `FAIL`, `UNVERIFIABLE`, or `KNOWN-GAP` as defined in §7.7. Words such as "unverified", "partial", "mostly passed", or "acceptable risk" are not verdicts and must not be used as check outcomes.
2. **No silent deletion.** If something is removed or withheld, the text says so and says why.
3. **Snapshot integrity.** A count, size, or hash is always dated and tied to the moment it was measured; counts from different snapshots are never merged (§11.1).
4. **Claims carry labels.** A number without a source, a date, and an evidence class is not evidence (§34.3).
5. **Authorship.** A change to the standard is approved by the owner before it is merged, even if the text was drafted by a builder or a reviewer.

## Process

1. Open an issue stating which section, rule, or register entry is affected and what evidence supports the change.
2. Propose the smallest text change that resolves it. Surgical edits, not rewrites.
3. Record the change in `CHANGELOG.md`, and if it resolves or adds an open decision, update `docs/decisions/open-design-decisions.md`.
4. Owner review is required before merge for anything that touches a gate, a prerequisite, a verdict definition, a weight, or an authorization boundary.
5. Do not push to `main` without that review.

## Style

- British/Commonwealth spelling is used consistently in the specification text; match the surrounding file.
- Tables are the primary format for registers.
- Headings are numbered `## n.` and `### n.m` and must stay contiguous; every `§` reference must resolve to a section that exists.
- Line endings: LF. Encoding: UTF-8.

## Licence

No licence has been chosen for this design. Until the owner selects one, contributions are made under the owner's existing rights and no reuse permission is implied. Do not add a `LICENSE` file without explicit owner authorization.
