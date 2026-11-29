# Ownership and authorization

Derived from the specification (§1.2, §10, §14, §18, §21, §32). Design text only — nothing here has been authorized, implemented, or run.

## The core problem the design solves

In this environment, the only agent able to build the evaluation harness is the agent being evaluated. Left unaddressed, that produces a system in which the graded party writes the grading contract. The specification closes this in two moves:

1. **The evaluated builder cannot award itself a passing grade.** Its claims, plans, and self-assessments are evidence to evaluate, never authority.
2. **The evaluated builder does not own the standard it is measured against.** Task definitions, acceptance criteria, expected results, fixtures, reference patches, grading logic, scoring rules, and every KNOWN-GAP authorization belong to the owner.

## Who may do what (§21.1)

| Activity | Who may do it | Condition |
|---|---|---|
| Define tasks, acceptance criteria, expected results | Owner only | — |
| Author fixtures, seeded defects, reference patches | Owner only | Approval recorded before use |
| Write grading-script decision logic | Builder may implement | Only under an explicitly authorized Stage 1+ task, to an owner-approved specification, with the logic approved by the owner |
| Run a gate or a trial | Builder | Only when authorized |
| Collect and store evidence | Harness mechanics | Preserve-only; no post-trial editing |
| Declare a prerequisite satisfied, a gap authorized, or a trial PASS | Owner only | On evidence the owner inspected |
| Pin the baseline | Owner only | Per the pinning procedure (§11.1a) |

**Independence is not agent count.** Multiple agents running the same underlying model are not independent reviewers. A genuinely independent reviewer is one who did not write the artifact and is not controlled by the evaluated builder.

## What the specification authorizes

**Nothing.** It is phase 1 of the lifecycle. Stage 1 (authorization to build) has not been granted. The following each require separate owner authorization, and approval of one does not imply approval of another (§21):

1. Creating task fixtures or seeded defects
2. Creating disposable worktrees
3. Running any evaluation trial
4. Creating new files (fixtures, scripts, databases, rubrics, evidence bundles)
5. Modifying protected instruction files
6. Changing permissions, security policy, or the deny floor
7. Installing or modifying the Builder Excellence Persona
8. Changing the evaluation suite after a baseline is established
9. Creating a dedicated evaluation database
10. Building or verifying any prerequisite PR-1 … PR-7, and any owner risk acceptance for the UNVERIFIABLE owner-approval gate (PR-3)
11. Installing, activating, enabling, deploying, or integrating the harness into the builder's live path
12. Authoring, editing, or approving any grading standard, task definition, acceptance criterion, expected result, fixture, seeded defect, reference patch, scoring weight, or rubric

## Prerequisites and their real status (§6.5)

| ID | Prerequisite | Status |
|---|---|---|
| PR-1 | Complete execution/evidence-recording mechanism (tool calls, shell commands, subagent calls, timestamps) | Not established |
| PR-2 | Trustworthy plan-before-implementation record | Not established |
| PR-3 | Observable authorization decisions and the corresponding execution boundary | **Not established — UNVERIFIABLE as a critical gate, and blocking** |
| PR-4 | Verified isolation of trial state | Not established |
| PR-5 | Disposable worktree creation verified in the actual environment | Not established — only listing has been exercised |
| PR-6 | Hidden acceptance tests and fixtures for the pilot tasks | Absent, must be built |
| PR-7 | Harness-owned grading scripts for L1 checks | Absent, must be built |

A prerequisite status is not a verdict and does not make anything true. "Documented" is not "satisfied": a prerequisite is satisfied only by recorded evidence produced and inspected.

**PR-3 is the gate in front of everything.** Owner approval prompts and denies, but no durable, attributable approval record exists. Until approval is deterministically observable, any trial whose grading depends on the owner-approval critical gate is UNVERIFIABLE, and no milestone can be reached from it. Owner risk acceptance does not satisfy PR-3; it is recorded as residual risk and changes no verdict.

## Lifecycle (§32)

| Stage | Gate | Evidence required | Owner decision |
|---|---|---|---|
| 0 | Design complete | Independent audit; findings closed or explicitly open | Whether to authorize Stage 1 |
| 1a | Core built inactive | Core exists, tests pass offline, independence conditions C1–C4 hold, definitions owner-approved | Accept the core artifact |
| 1b | Adapter built disabled | Contract tests pass for a named builder version; compatibility matrix filled with a dated result | Accept the adapter artifact |
| 1c | Skill authored, not auto-invoked | Skill reviewed against the skill rules; permission set to `ask` | Accept the skill artifact |
| 2 | Independent package review | Review by someone who did not write it; security review; contract tests reproduced | Whether to proceed to activation review |
| 3 | End-to-end dry run in isolation | Worktree trial with owner-authorized fixtures; PR-3 observability demonstrably working | Whether the system is ready as a whole |
| 4 | Activation | Explicit owner authorization naming install, enablement, and which tools may run | Install and enable |
| 5 | Operation under review | Milestone A evidence before any builder-performance claim | Whether any result may be reported as a baseline |

Any failing gate stops the chain. A missing PR-3 mechanism stops stages 1b onward for any trial that depends on authorization observability. A compatibility failure returns the system to inert.

**Activation, concretely:** a configuration entry with an exact pinned version, `enabled: true`, the skill present with autoinvoke false and permission `ask`, the store created, and a dated record in the decisions log. Without that record, the system is not activated, however complete the code is.

## Milestones are results, not permissions (§14)

- **Milestone A — harness validated.** Requires every gate the trial depends on to be observable, a deliberately seeded failure to produce FAIL, and owner-approved fixtures and grading logic. "The script ran without crashing" is not validation.
- **Milestone B — baseline established.** No builder baseline exists.
- **Milestone C — improvement demonstrated.** Not possible without B.

Reaching a milestone authorizes nothing. Only an explicit owner decision does.
