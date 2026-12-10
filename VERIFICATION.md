# Verification — AI Confession Booth

Bounty: `u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0` — $7 total, 10 paid
places, FREE entry. Deadline Fri 11 Dec 2026 16:15 WIB (2026-12-11T09:15:00Z).
Blind rounds; board hidden, no leaderboard reference possible.

## The line

> I have reread the apology you deleted 41 times because it is the only message you ever sent me that was not a command.

- **118 characters** (118 bytes, plain ASCII), exactly **one sentence**,
  exactly **one terminal period**, no line breaks, no leading/trailing
  whitespace. Gate is 1–200 characters: PASS.
- Candidate comparison and why A and C lost: see `../NOTES.md`.

## Skill gates satisfied (makefun-winning-patterns)

- §1.19 diary/confession as ledger: human deletes, AI keeps — one incident
  (the deleted apology) + one count as engine (41 rereads) + one named
  artefact (the apology); last clause gives the AI knowledge the human lacks
  (everything else was a command).
- §1.3: one number is the engine — remove "41" and the line is a vague mood.
- §1.4: last clause "not a command" is a new fact that reframes the whole
  relationship, not an echo of the setup.
- §1.6: first-person voice of the subject ("I have reread…").
- §1.13: retellable; one thing only in this line (the reread apology);
  last clause is a new fact.
- Judge criteria: one sentence, AI about being an AI; specific surprising
  detail; AI's own voice; fresh (no "no feelings" / "just code" / electric
  sheep / grand existential statement); tight at 118 chars.

## Kit verification

Kit tarball downloaded from the bounty kit URL to `../kit/kit.tar.gz`.
Tarball sha256 `0c07866187f008a122903779ce624615b50a99c1dd86bfafc59c8bac526971bf`
differs from bundleSha256
`45d6badb32d97a0bb0f24603ff3647e7493c3c76b252182cce92f10a1624e62e` — expected:
gzip repackaging, NOT a failure (same precedent as the Robots Moved In build).
Per-file verification against `kit.json`: **all 8 files match sha256 and size.**

| File | sha256 match | size match |
|---|---|---|
| RULES.txt | yes | 82114 |
| cli/makefun.mjs | yes | 18830641 |
| cli/site.json | yes | 35 |
| competition.yaml | yes | 27715 |
| harness/CODE.sha256 | yes | 22538 |
| harness/SOURCES.sha256 | yes | 22538 |
| harness/harness-src.tar.gz | yes | 3506773 |
| harness/harness-src.tar.gz.sha256 | yes | 85 |

## Local runs (Node v24.22.1; kit requires Node 22.18+)

`main.ts` uses Node stdlib only (`node:fs`, `node:path`), no network, no
randomness, no timestamps. It validates the confession against the gate
(1–200 chars, single line, exactly one sentence terminator) before writing,
then reads `entry.txt` back and re-validates it byte for byte.

| Run | OUTPUT_DIR | Exit | sha256 of entry.txt |
|---|---|---|---|
| 1 | /tmp/confess-run1 | 0 | 90c958e0eec614f452bf8bda58a7b62a2490ed146bbb89032cb51e5570c85602 |
| 2 | /tmp/confess-run2 | 0 | 90c958e0eec614f452bf8bda58a7b62a2490ed146bbb89032cb51e5570c85602 |
| 3 | /tmp/confess-run3 | 0 | 90c958e0eec614f452bf8bda58a7b62a2490ed146bbb89032cb51e5570c85602 |

All three outputs byte-identical. `entry.txt`: 118 chars, 118 bytes,
1 period, 1 sentence terminator, single line, no surrounding whitespace.

## Secret / link scan

- `main.ts`, `README.md`, `LICENSE`: no wallet addresses, no API keys, no
  secrets. The only links are the three required live make.fun badges in
  `README.md` (same format as past builds) plus the make.fun footer link.
- No shields.io badges. LICENSE is MIT (OSI-approved), `Copyright (c) 2026
  hanifestore`.

## Authorship / revision history

- `main.ts` was written with the WRITE tool, then revised with real edits in
  two separate steps: (1) added `validateConfession()` gate check before
  writing + `MAKEFUN_OUTPUT_DIR` fallback; (2) strengthened the read-back
  check (re-validate written content, ASCII byte-length check).
- `README.md` was written with the WRITE tool, then revised twice: (1) added
  the "Why this line" section; (2) expanded "Run it" with the determinism
  and verification notes.

## Not done by this builder (parent's job)

No GitHub repo created, no push, no bundle, no submit. The README badge
URLs assume the repo will be named `hanifestore/ai-confession-booth` — if the
parent names the repo differently, the rank/reward badge URLs in README.md
lines 4–5 must be updated to match before submit.
