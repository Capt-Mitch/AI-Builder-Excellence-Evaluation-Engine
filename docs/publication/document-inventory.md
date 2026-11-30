# Document inventory

**Measured 2026-11-30.** Every file in this repository, and every internal document that feeds it, with its status and publication disposition. Sizes and line counts are measured from the files themselves at the time of writing.

## Documents published in this repository

| File | Bytes | Lines | Purpose | Status | Publish-safety |
|---|---|---|---|---|---|
| `README.md` | 6,786 | 105 | What the repository is, what it is not, and where the project stands | Authoritative entry point | Safe; names the private project by design (owner decision) |
| `CHANGELOG.md` | 5,807 | 71 | Revision history of the design | Supporting; duplicates §43 of the spec | Safe after the 2026-11-30 correction of its scan-count claim |
| `CONTRIBUTING.md` | 3,577 | 45 | What a contribution may and may not be | Authoritative for contribution rules | Safe |
| `SECURITY.md` | 3,852 | 42 | Vulnerability reporting and the stated trust model | Authoritative for security reporting | Safe |
| `docs/specifications/builder-excellence-evaluation-engine-spec-v1.8.md` | 251,165 | 2,478 | The specification itself, public edition | **Authoritative** (public edition of the internal master) | Safe after redaction; internal master identity withheld |
| `docs/architecture/evaluation-architecture.md` | 8,549 | 122 | Three-layer architecture: core, adapter, skill | Supporting, derived from §22–§27 | Safe |
| `docs/audits/measurement-feasibility-assessment.md` | 5,786 | 27 | Which of the twelve measurement methods are feasible today | Supporting | Safe |
| `docs/audits/specification-audit-history.md` | 7,075 | 54 | Audit trail of every review pass and its findings | Supporting | Safe after the 2026-11-30 rewrite of the scan claim |
| `docs/audits/stage-0.5-design-closure-review.md` | 48,672 | 451 | Stage 0.5 design-closure review, sanitized edition | **Authoritative** for Stage 0.5 findings | Safe; produced by the documented redaction pass |
| `docs/decisions/open-design-decisions.md` | 6,123 | 41 | OD-01 … OD-27 register | Authoritative register | Safe |
| `docs/governance/ownership-and-authorization.md` | 6,718 | 82 | Who may write, approve, and run each part of the evaluation contract | Authoritative | Safe |
| `docs/research/comparative-open-source-research.md` | 4,597 | 55 | Prior work surveyed, with licences verified from source | Supporting | Safe |
| `docs/publication/sanitization-procedure.md` | 7,714 | 83 | The scan, its token list, dispositions, blind spots | Authoritative for publication safety | Safe; the token list is published by design |
| `docs/publication/collaboration-workflow.md` | 4,246 | 48 | How ChatGPT, OpenCode, and the owner work together | Authoritative for process | Safe |
| `docs/publication/document-inventory.md` | this file | — | Mapping of internal to public documents | Supporting | Safe |
| `project/decisions.md` | 5,964 | 70 | Design decisions taken, with rationale | Authoritative register | Safe |
| `project/roadmap.md` | 3,634 | 69 | Lifecycle stages and their gates | Authoritative | Safe |
| `project/status.md` | 3,427 | 56 | Current verified state | Authoritative snapshot | Safe |
| `.gitignore` | 364 | 15 | Excludes local artifacts from publication | Supporting | Safe |

## Internal documents that are not published

| Internal document | Status | Why it is not published | Could it be published? |
|---|---|---|---|
| The internal specification master (v1.8) | **Authoritative source** of the public edition | Contains machine names, paths, record counts, provider identities, and code citations | Only through the documented redaction pass; the public edition is that pass's output |
| The internal Stage 0.5 review | Authoritative source of the published review | Same reason | Yes — the sanitized edition is published here |
| Builder-skills inventory in the project's own `docs/` | Supporting | Lists internal skills, agents, and their locations | Not without redaction |
| Session progress log entries covering this engine | Historical provenance | Records dated operational observations of the private environment | Not published; the design record in this repository replaces it |
| The project decision register | Authoritative register for the project, **missing an entry for this engine** | A register gap, recorded as a finding | The gap should be closed internally before any Stage 1 decision |

## Documents that do not exist and are needed

1. **Historical specification editions v1.0–v1.7.** They exist only as rows in the §43 revision table. The repository claims a revision history it cannot show. Reconstructing the files requires the owner to supply the earlier artifacts.
2. **The full v1.5 audit report.** Only its verdict and finding identifiers are recorded. The report text itself is not in the repository.
3. **A baseline definition.** No baseline is pinned, and none can be without owner authorization. The roadmap says so; there is no artifact.
4. **A licence.** The owner has not chosen one; the repository has no LICENSE file.
5. **A worked example of the condition record (§35) and the trace schema (§39)** as schemas, not prose. These are design artifacts, not implementation, and can be written without authorization.

## Mapping rule

Each public document names its internal source and the date of the pass that produced it. If a public document has no named internal source, it was written for the public repository directly — that applies to `README.md`, `CONTRIBUTING.md`, `SECURITY.md`, and the three publication documents.
