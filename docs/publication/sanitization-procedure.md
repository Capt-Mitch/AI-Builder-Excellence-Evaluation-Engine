# Publication sanitization procedure

**Version:** 1.0 · **Effective:** 2026-11-30 · **Applies to:** every file in this repository.

This is the only procedure that backs any claim in this repository that the published edition is free of private identifiers. Earlier claims ("65-token pass", "48-token pass", "60 then 54") are superseded: no token list was published with them, so they could not be reproduced. Where a claim and this procedure disagree, this procedure is authoritative.

## What "private identifier" means here

Anything that lets a reader who is not the owner identify, locate, fingerprint, or reconstruct the private environment: machine and host names, account names, absolute or network paths, ports and endpoints, record and file counts, internal document hashes and sizes, provider and model identities used at runtime, names of private data stores, source-file line citations, and any credential-shaped string.

Design vocabulary is not private. Section numbers, verdicts, gate names, and the existence of a mechanism are part of the published design.

## The scan

A single pass over every file in the repository (excluding the `.git` directory), case-insensitive, over the following 60 tokens and 6 pattern classes.

**Machine, host, and account identity:** `serenity`, `dragon1`, `daniw`, `onedrive`, `jarvis-sim`, `jarvis`

**Runtime provider and model identity:** `ollama`, `groq`, `strata`, `hermes`, `nomic`, `minilm`, `qwen`, `llama-server`, `hermes3`, `gpt`, `claude`, `gemini`

**Network endpoints and ports:** `7341`, `17341`, `8080`, `8081`, `18081`, `11434`, `4747`

**Internal counts and sizes:** `105,420`, `105420`, `248,965`, `248965`, `1,911`, `2,803`, `225,280`, `167,936`, `1,041`, `1,002`, `39,866,368`, `2,146,304`, `2,453`, `10,162`, `10,230`, `649`, `2,465`, `2465`

**Internal hashes and commit identifiers:** `8bcff69`, `b450b50b`, `145de77eff68f0ec`, `59585c7e`

**Internal file and component names:** `ws.py`, `orchestrator.py`, `brain.py`, `nervous_system`, `config.yaml`, `SOUL.md`, `CORE.md`, `opencode.json`, `.opencode`, `auth_decisions`, `guard_boundaries`, `watchdog.json`, `core_integrity_audit`

**Pattern classes:**

1. any 40-character hexadecimal string (a git commit hash);
2. any 64-character hexadecimal string (a SHA-256);
3. any absolute Windows or network-share path;
4. any `:NNNN` token that is not part of an arXiv identifier;
5. any `file.py:NNN` or `file.ts:NNN` source citation;
6. any credential-shaped string (`gsk_`, `sk-` followed by 12 or more characters, `xox[baprs]-`, `ghp_` followed by 20 or more characters, `api_key=` or `api key:`).

The procedure document itself is exempt from the token pass, because it contains the token list by design.

## Disposition of every hit

A hit is not automatically a leak. Each hit is classified as one of: **redacted**, **retained with reason**, or **false positive**. The classifications below are the current, dated state.

| Hit | Disposition | Reason |
|---|---|---|
| internal master size, line count, and hash in the spec header and the §43 audit row | Redacted | Publishing the internal master's fingerprint lets anyone identify and compare the private file |
| one internal record count in the §43 audit row | Redacted | It is operational data about the private environment, not a design value |
| a specific internal port in the §34 sandbox table | Redacted | Endpoint identity |
| local model-server provider named twice | Redacted | Runtime provider identity |
| `file.py:line` citations in §12 and §25 evidence rows | Redacted | Unverifiable by a reader and exposes internal source structure |
| private data-store and configuration file names in §2.5 | Redacted to generic descriptions | The design needs to know the store exists and what it holds, not its filename |
| the project name "JARVIS" (106 occurrences in the spec, 11 in the review, 1 in the README) | **Retained, owner decision** | The README already states the engine measures "the builder of a private project called JARVIS". The name distinguishes the builder from the runtime and carries no data. Whether the project name appears publicly is the owner's choice, recorded in the review's owner-decision list |
| `opencode.json`, `.opencode/`, `AGENTS.md`, `SOUL.md`, `CORE.md`, `config.yaml` | Retained with reason | Generic configuration and instruction-file names required for the design to be checkable; no contents or values are published |
| gate script names in §2.3 (`smoke.py`, `golden_suite.py`, `eval.py`, `guard_boundaries.py`, `core_integrity_audit.py`) | Retained with reason | Identifies which deterministic gates the harness reuses; exposes structure, not content |
| the public repository's own commit hash | Retained | It is a public artifact, and reporting it is the point of remote verification |
| the SHA-256 of the published specification file | Retained | Identity of a public file, useful for integrity checking |
| `:2606`, `:2607` matches | False positive | arXiv identifiers (`arXiv:2606.22678`, `arXiv:2607.06624`), not endpoints |
| "Claude" in the vendor-comparison table | Retained with reason | A public vendor product name inside a claim explicitly labelled VENDOR; not a runtime provider of this project |
| "GPT" in the collaboration workflow | Retained with reason | Refers to the external contributor role, not a model used by the system |

## Blind spots — what this scan cannot detect

1. **Anything not in the token list.** The scan finds known tokens. A new machine name, a new path, or a new count is invisible unless someone adds it to the list. The list grows when a new identifier class is discovered; it is not exhaustive.
2. **Semantic disclosure.** A sentence can describe internal architecture, operational state, or personal context in words that contain no listed token. The scan cannot see meaning. Only a human read can.
3. **Git history.** The scan reads the working tree. Earlier commits remain on the remote. If an identifier was published once and later redacted, the old blob is still retrievable from the commit history. Redaction after publication does not erase publication.
4. **Cross-file inference.** Two individually harmless facts can combine to identify a system. The scan cannot detect that.
5. **Encoding tricks.** Unicode confusables, split tokens (`ser·enity`), base64, and zero-width characters defeat literal matching.
6. **Binary and non-text files.** Text is read with replacement of undecodable bytes; an identifier inside a binary would not reliably match.
7. **Numbers that look generic.** A count such as "15 files" or "43 sections" describes a public artifact and is not flagged. A count that describes the private environment is only flagged if it is in the list.

The honest claim is therefore narrow: **the working tree of this repository contains no identifier from the published token list except the hits dispositioned above, and the scan that proves it is reproducible.** It is not a claim that no private information is present.

## Reproducing the scan

Run over the repository root, excluding `.git`:

1. build the 60-token list above, lowercased;
2. for each file, count each token and record the line numbers of every match;
3. apply the six pattern classes and record line numbers;
4. compare the hit list against the disposition table above; any hit not in the table is a new finding and must be dispositioned before publishing;
5. record the date, file count, and total hit count in the audit history.

No script is committed here because this repository is design-only: committing a scanner would be an implementation artifact. The procedure is written so any contributor can reproduce it in any language.
