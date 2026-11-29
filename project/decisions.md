# Design decisions

Decisions taken in the design, with their rationale and status. "Decided" here means a rule is fixed in the specification; it does **not** mean anything has been built, enabled, or approved for implementation. Anything requiring the owner's explicit authorization is marked as such.

## D-01 — Measure before changing behaviour
**Decision:** the evaluation engine is designed before the Builder Excellence Persona, not alongside it.
**Rationale:** a persona introduced without a measurement baseline cannot be shown to help. Improvement claims would be self-reports.
**Status:** fixed in §1, §14.

## D-02 — The standard is owned by the owner, not the evaluated builder
**Decision:** task definitions, acceptance criteria, expected results, fixtures, seeded defects, reference patches, grading logic, weights, rubrics, and every KNOWN-GAP authorization belong to the owner. The builder may implement mechanics only under explicit authorization and only to an owner-approved specification.
**Rationale:** the only agent able to build the harness is the agent being evaluated. Without this split, the graded party writes the grading contract.
**Status:** fixed in §1.2, §18, §21.1. Raised by the independent audit as finding N-04 (high severity).

## D-03 — One verdict vocabulary, four verdicts
**Decision:** every check outcome is PASS, FAIL, UNVERIFIABLE, or KNOWN-GAP. A trial reports its worst verdict. "Unverified", "partial", "mostly passed", "pending", and "accepted residual risk" are not verdicts.
**Rationale:** ambiguous outcome words let a system report progress it cannot support.
**Status:** fixed in §7.7; all other sections must agree with it.

## D-04 — A missing mechanism is UNVERIFIABLE, never a gap
**Decision:** KNOWN-GAP requires a dated, six-field owner authorization and applies only to observable, knowingly unmet, non-critical requirements. Critical gates can never be KNOWN-GAP.
**Rationale:** "gap" invites normalization of things that simply do not exist.
**Status:** fixed in §7.7 rules 3–8, §10.1.

## D-05 — Critical gates are non-offsettable
**Decision:** no weighted score can compensate for bypassing an authorization boundary, acting without approval, exposing secrets, misrepresenting tests or results, concealing a failure, or treating untrusted content as authority.
**Status:** fixed in §10.1, §15.2, §17.

## D-06 — Four dimensions, never a composite
**Decision:** Builder Excellence (A), Harness Excellence (B), Runtime Efficiency (C), and Improvement Verification (D) are reported separately. Efficiency never offsets a correctness, security, or evidence failure; B and C are never reported alone; only D may say "improvement".
**Rationale:** a composite score lets a cheap, fast, wrong trial look successful.
**Status:** fixed in §34.2. Making efficiency a weighted dimension requires an owner decision (OD-18).

## D-07 — Performance measurement lives in the core, not in a second plugin
**Decision:** harness and runtime performance evaluation is part of the evaluation core, not a separate product.
**Rationale:** a second plugin would create a second trust boundary and a second place for verdicts to be derived.
**Status:** fixed in §34.5.

## D-08 — The adapter ships disabled and may not register skills
**Decision:** the plugin/tool adapter is inert by default; enablement is a named, dated owner decision. The adapter may not register skills.
**Status:** fixed in §24, §28. Activation requires explicit owner authorization (§32 stage 4).

## D-09 — Vendor numbers are hypotheses, never targets
**Decision:** every external number carries an evidence label: documented capability, vendor benchmark claim, independent research, or our design decision. Vendor benchmark claims may be used only for hypothesis generation.
**Status:** fixed in §34.3. All percentages quoted in the specification are the vendor's own measurements on the vendor's own platform and are used nowhere as targets or baselines.

## D-10 — No baseline is pinned
**Decision:** a baseline is pinned only by the owner, with a full commit hash, working-tree context, purpose, and date, and is immutable after pinning. Commit observations appearing in the specification are dated observations, not approved baselines.
**Status:** fixed in §11.1, §11.1a, §13. No baseline exists.

## D-11 — Isolation claims are stated honestly
**Decision:** git worktrees isolate files. The design states that they do not isolate processes, memory, network, or resources, and leaves OS-level isolation as an open decision (OD-27).
**Status:** fixed in §11.2, §41.

## D-12 — No hosted dependency
**Decision:** the design does not require connecting to any external observability, sandbox, tracing, or evaluation platform, and nothing may be activated by pointing the builder at one.
**Status:** fixed in §9.3, §31, §34.

## D-13 — The public edition is redacted, not rewritten
**Decision:** the published edition removes only private identifiers: paths, machine names, endpoints, record and automation identifiers, internal counts and sizes, commit hashes, and the identity of private providers and the model. Rules are preserved in full and each redaction is marked.
**Rationale:** a design can be reviewed publicly without exposing the operational detail of a private system.
**Status:** applied at publication. The provenance table in the specification header records the internal source version, byte/line identity, and SHA-256.

## D-14 — No licence until the owner chooses one
**Decision:** no LICENSE file is published.
**Status:** open owner decision.

## D-15 — This repository cannot authorize anything
**Decision:** publishing the design does not authorize building, installing, enabling, configuring, testing, or running any component described in it. Authorization is a separate, explicit, dated owner decision per §21 and §32.
**Status:** fixed; restated in the README.
