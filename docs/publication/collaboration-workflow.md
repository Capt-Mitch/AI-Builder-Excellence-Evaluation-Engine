# Collaboration and synchronisation workflow

How ChatGPT, OpenCode, and the owner work on this specification without anyone's memory being the source of truth.

## Roles

| Role | What they do | What they do not do |
|---|---|---|
| **Owner** | Decides. Approves or rejects. Chooses licence, visibility, stage authorisation. | Writes or reviews detail personally. |
| **ChatGPT** | Designs, drafts, critiques, reconciles text. Produces document content as text in conversation. | Commits, pushes, edits the repository, or changes any file on the build machine. No access to the codebase or the runtime. |
| **OpenCode** | Keeper of the repository. Verifies every claim against a measured artifact, applies approved text changes, runs the publication-safety scan, commits, pushes, and reports the resulting commit hash and its remote verification. | Decides anything that belongs to the owner. Publishes anything unverified. |

The split is deliberate: the party that writes the design is not the party that verifies it, and neither is the party that authorises it.

## The cycle

1. **Owner states a goal** in one sentence, with the constraint that matters.
2. **ChatGPT drafts** the change as document text. Every claim in the draft is labelled with its evidence class (documented capability, vendor benchmark claim, independent research, or design decision).
3. **OpenCode verifies** each factual claim against a file, a command output, or a dated measurement. Claims that cannot be verified are marked UNVERIFIABLE, not deleted and not asserted.
4. **OpenCode applies the verified text** to the internal working edition, then produces the public edition by the documented redaction pass.
5. **Publication-safety scan** runs over every file in the repository (see the sanitization procedure). Hits are dispositioned one by one: redacted, retained with reason, or false positive.
6. **Owner approves** before anything is pushed. Anything touching licence, visibility, branch protection, stage authorisation, or implementation goes to the owner and stops there.
7. **Commit and push**, then verify the remote HEAD hash through the GitHub API. The hash reported to the owner is the hash returned by the remote, not the hash of the local commit.
8. **Record** in CHANGELOG.md, project/status.md, and the audit history: what changed, what was measured, what remains open.

## Where the documents live

- **Internal working edition** — the authoritative, unsanitised text, kept in the project's own `docs/` tree. It is not pushed to this repository.
- **Public edition** — this repository. Every public file is produced from the internal edition by the redaction procedure, and the mapping between the two is published in the document inventory.
- **Registers** — open design decisions, decisions taken, and audit history live in this repository so both contributors see the same state.

## Rules that keep the two editions from drifting

1. A change is made in the internal edition first, then published. Publishing a change that exists only in the public edition is a drift incident and is recorded as such.
2. Every public document names its internal source and the date of the redaction pass.
3. The version number in the public edition is the version of the internal edition. Redactions never create a new version number; they are recorded as a "public-edition corrections" row in the revision history.
4. If a number is withheld in the public edition, the finding it supports is still stated in full. Redaction removes identifiers, never conclusions.
5. Nothing in this repository is a baseline, a target, or an acceptance threshold unless the owner has approved it as one.

## What ChatGPT needs to contribute effectively

ChatGPT has no access to the repository, the machine, or the runtime. To contribute usefully it needs, supplied by OpenCode in the conversation:

- the current version, section numbers, and the exact text of the section under discussion;
- the open-decision register and the decision register as text;
- the measured facts relevant to the claim being made, with the measurement date.

It does not need, and must not be given, file paths, machine names, record counts, hashes, provider identities, or credentials.
