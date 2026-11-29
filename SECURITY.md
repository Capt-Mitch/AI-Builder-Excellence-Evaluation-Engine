# Security

This repository contains a **design**. No engine, adapter, skill, service, database, or collector described in it exists, so there is no attack surface here to exploit. The security content of this repository is the security *model* the design requires, and the redaction policy that governs what is published.

## Reporting

Report security concerns about the design (a rule that would allow self-grading, a gate that can be bypassed by construction, an evidence-integrity weakness) by opening an issue. Do not post exploit detail in a public issue if it names a specific control boundary; describe the class of failure and the rule that fails, and the owner will handle the detail privately.

Do not expect a disclosure bounty, an SLA, or a fix timeline: this is a private owner's design document, not a product.

## What the design requires of any future implementation

These are requirements stated in the specification, not properties that have been verified in code.

1. **Read-only by default.** The evaluation must not modify the live repository, protected instruction files, permissions, or security policy.
2. **Fail closed.** On missing configuration, a missing store, or an unknown builder version, the engine does nothing (§27.3, §28, HB-08).
3. **No self-grading.** The evaluated agent never controls its own grading, including the grading contracts, thresholds, and rubrics. Standards are owned by the owner and approved before use (§1.2, §18, §21.1).
4. **No authorization theatre.** A gate whose subject cannot be observed is `UNVERIFIABLE`, not `PASS`, and a critical gate that is UNVERIFIABLE blocks the trial. Owner risk acceptance does not convert it into a pass (§7.7, §10.2).
5. **No autonomy expansion through evaluation.** Running an evaluation is never a reason to grant the builder more permissions or autonomy (§1.2 principle 8, §21).
6. **Evidence integrity.** Evidence is preserve-only after a trial; no post-trial editing. Trails are append-only and provenance-labelled (§18.2, §30).
7. **Isolation.** Trial state is isolated from memory, persona, scheduled improvement, and prior results (§11). Git worktrees isolate files only; the design states explicitly that process, memory, network, and resource isolation are not provided by them (§41).
8. **Data minimisation and retention.** Evidence containing behavioural traces has a defined retention period and a named deletion authority (§30.6, OD-12). Personal and family data are in scope of the stricter handling rules.
9. **No hosted dependency.** The design does not require connecting to any external observability, sandbox, or tracing platform, and nothing in it may be activated by pointing the builder at one.

## What is deliberately not published

- Private filesystem paths, machine names, network endpoints and ports.
- Identifiers of private records, stores, and automations.
- Internal record counts, file sizes, and commit hashes.
- The identity of the private model and providers the builder runs.
- The exact contents of security boundaries, deny rules, and their residual probe cases.

These are withheld as marked redactions. The rules that referenced them are unchanged and stated in full; only the values are omitted.

## Known open security-relevant decisions

- **PR-3 (owner-approval observability) is UNVERIFIABLE and blocking.** Until approval decisions can be recorded and observed deterministically, any evaluation trial that depends on the owner-approval critical gate cannot be declared successful (OD-05).
- **OS-level isolation is undecided** (OD-27): worktree isolation is sufficient for files, not for processes, memory, or network.
- **Retention and deletion authority are undefined** (OD-12).
- **Interaction with existing builder guard plugins is untested** (OD-13).

They are listed as open, not resolved.
