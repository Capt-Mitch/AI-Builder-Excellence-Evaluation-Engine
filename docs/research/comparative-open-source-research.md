# Comparative open-source research

Surveyed during the design of the engine (§31, §34.1, §34.3). Reading a project is not adopting it: nothing surveyed here is installed, depended upon, or required by the design. Licence status was verified where a repository exists.

## Licence status of the surveyed projects

| Project | Licence | Verification |
|---|---|---|
| Inspect AI | MIT | Verified via GitHub API |
| AgentLens | Apache-2.0 | Verified via GitHub API |
| RigorBench | Unverified | Paper only; no repository found — licence **UNVERIFIED** |
| AgentBench | Ambiguous | README states Apache-2.0; the LICENSE file is inconsistent; GitHub reports `NOASSERTION` |

## What each project contributes to the design

| Requirement | Inspect AI | AgentLens | RigorBench | AgentBench | This design |
|---|---|---|---|---|---|
| Trajectory, not just outcome | Partial (solvers/limits, logs) | Yes, core design | Yes, explicitly | Partial | §3 B, §6 P2/P3 |
| Deterministic + rubric split | Yes (scorers vs model-graded) | Yes (verifiers vs judges) | Weighted mix | Mostly deterministic | §7.1 four layers |
| Verdict carries evidence | Yes (Score + explanation) | Yes (written review) | Unknown | Partial | §7.7 mandatory |
| Owner-controlled standard | Not modelled | Not modelled | Not modelled | Not modelled | §18, §21, §23.8 |
| External harness integration | Agent Bridge | External agent REST adapter | No | No | §24, §26 |
| Re-scoring/calibration later | Yes (`inspect score`) | Partial | Unknown | No | §26.6, §17.2 |
| Isolated execution | Sandbox/conditions | IDE runner per task | Unknown | Sandbox layer | §11.2 |
| Failure root-cause taxonomy | Not built in | Partial (telemetry) | Implicit in pillars | Yes | §31.4 pattern to adopt |
| Runs without paid services | Provider SDKs required | Judge LLM required | N/A | Local model-server option | §9.3 constraint |
| Licence clarity | MIT | Apache-2.0 | Unverified | Ambiguous | n/a |

## The gap all four leave open

None of them models **who owns the standard the evaluated system is measured against**. That is the design's central contribution: the evaluated builder writes none of the task definitions, acceptance criteria, fixtures, reference patches, grading logic, weights, or gap authorizations, and cannot approve the mechanics it implements.

## Harness-performance research (§34.1, §34.3)

Published material read on 2026-11-29 on a hosted agent platform makes the case empirically that the harness, not only the model, determines outcomes:

- adding a backend MCP server to an agent that already had a skill changed wall time from 107 s to 99 s and cost from $0.56 to $0.54 in a 320-run, 16-task evaluation;
- adding a documentation MCP server **without** the backend MCP made the agent worse than the baseline: 0.85 pass / 110 s / $0.66, and 0.87 pass / 136 s / $0.73 with skill plus docs MCP, against a no-augmentation baseline of 0.89 pass / 107 s / $0.56.

Both numbers are **vendor-reported and unverified**. They are recorded as hypotheses to test, never as targets.

## Evidence classes (§34.3)

Every performance claim in the specification carries one of four labels, and the label determines what the claim may be used for:

| Label | Meaning | May be used for | May never be used for |
|---|---|---|---|
| **DOCUMENTED CAPABILITY** | Vendor documentation states the mechanism exists and how it behaves | Architectural reference, design reasoning | Proof of benefit here; an acceptance threshold |
| **VENDOR BENCHMARK CLAIM** | A number a vendor publishes about its own product | Hypothesis generation only | A baseline, target, SLA, or "we should reach this" |
| **INDEPENDENT RESEARCH** | Third-party or peer-reviewed source | Pattern adoption, comparison of approaches | Direct applicability without local verification |
| **OUR DESIGN DECISION** | A rule invented in this specification | An implementation requirement once authorized | A description of existing behaviour |

Examples of vendor benchmark claims recorded in the specification — deferred tool loading described as "62.5% cheaper, 26.2% faster" on coding benchmarks and "51.1% cheaper, 14.9% faster" on agentic benchmarks; a tool-kit combination described as "7.5% average, up to 57%" savings — are **the vendor's own measurements on the vendor's own platform**. They are not reproduced here, are not applicable to this builder's providers, and are used nowhere as a target or baseline.

**Recording rule:** a claim enters a report only with its label, source, and date read. A number without a label is not evidence.
