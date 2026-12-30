# D.B. Cooper — an AI-assisted investigation

**What does the surviving evidence establish about the hijacking of Northwest Orient Flight 305 on November 24, 1971? Where do records disagree, and which familiar claims hold up?**

We may never know who Cooper was. Identifying him is not the goal. We start with a document, object, statement or measurement, never a suspect. We trace claims back to their sources, look for overlooked connections and explain what would resolve a disagreement. Showing that an apparently precise claim rests on an estimate is a useful result, even if we cannot improve the estimate.

## An AI research proof of concept

Can an AI agent help a human researcher audit a large historical archive without losing track of where each claim came from? We test that question alongside the case. Agents can search scans, compare accounts, write analysis code and draft findings. **AI output is never evidence.** A second model agreeing with the first is not independent corroboration.

Human reviewers can inspect the sources, challenge interpretations and request corrections before the owner approves a merge. We record what people actually checked separately from approval. Missed evidence, false alarms and corrections count toward the evaluation, not just successful searches.

## Research plan

- [Roadmap](ROADMAP.md) — seven phases, the next investigation and two final reports.
- [Methodology](METHODOLOGY.md) — how to test a claim and resolve a discrepancy.
- [AI evaluation](AI-EVALUATION.md) · [Error register](AI-ERRORS.md) — what we measure and how to challenge a result.

## Start here

- [EVIDENCE.md](EVIDENCE.md) — evidence register (E-numbers): documents, physical items, statements, images, technical records — the starting point for every round
- [CASE.md](CASE.md) — the case, a claim ledger, a discrepancy register, and what is actually documented
- [SOURCES.md](SOURCES.md) — source register (stable `S` numbers)
- [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md) — what to check next
- [Research rounds](research/README.md) — one question per round; what was read, what was not, what is blocked

## The public corpus at a glance

The FBI Vault's D. B. Cooper file is **123 PDF parts**, **2,608,545,957 bytes** (2.61 GB), about **44,755 page images** — seven small opening parts (Parts 01–07, 161 pages) and 116 larger parts (Parts 08–123, 44,594 pages). The Internet Archive's `D.B.Cooper` mirror supplies OCR text for the bulk of the file, but its early file names do not match the Vault's numbering: its "D.B. Cooper 02–07" are byte-identical copies of Vault Parts 08–13, and the current Vault Parts 01–07 have no individual size matches in the mirror; coverage by two older scans remains unresolved. Full reconciliation, with the per-part manifest, is in [Round 01](research/01-corpus-map.md). **Always cite Vault part numbers and PDF pages, not mirror file names.**

## How we work

One question per issue, one numbered report per research PR. Use public records only. No outreach, paid requests, private personal details or accusations. See the [research rules](AGENTS.md) for citations, privacy and review.

**Rights:** FBI records are U.S. government works in the public domain. This repo commits links, derived tables and short quotations, not page images. Text written here is CC BY 4.0; quoted third-party material remains its owners'.
