# D. B. Cooper — public-record research

A source-cited research log on the 24 November 1971 hijacking of Northwest Orient Airlines Flight 305. We run numbered evidence rounds against the released FBI file and other public records to see how far public data alone can go. It is a research log, not a suspect theory and not an accusation against anyone.

## Start here

- [EVIDENCE.md](EVIDENCE.md) — evidence register (E-numbers): documents, physical items, statements, images, technical records — the starting point for every round
- [CASE.md](CASE.md) — the case, a claim ledger, a discrepancy register, and what is actually documented
- [SOURCES.md](SOURCES.md) — source register (stable `S` numbers)
- [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md) — what to check next
- [Research rounds](research/README.md) — one question per round; what was read, what was not, what is blocked

## The public corpus at a glance

The FBI Vault's D. B. Cooper file is **123 PDF parts**, **2,608,545,957 bytes** (2.61 GB), about **44,755 page images** — seven small opening parts (Parts 01–07, 161 pages) and 116 larger parts (Parts 08–123, 44,594 pages). The Internet Archive's `D.B.Cooper` mirror supplies OCR text for the bulk of the file, but its early file names do not match the Vault's numbering: its "D.B. Cooper 02–07" are byte-identical copies of Vault Parts 08–13, and the current Vault Parts 01–07 are not in the mirror at all. Full reconciliation, with the per-part manifest, is in [Round 01](research/01-corpus-map.md). **Always cite Vault part numbers and PDF pages, not mirror file names.**

## How we work

One question per GitHub issue; branch from `main` as `research/NN-slug`; add `research/NN-topic.md` that leads with the finding; update the case file, source register and open questions in the same PR; open the PR and stop for the owner's review. See [research rules](AGENTS.md).

**Evidence first, not suspect first.** Every round starts from an item of evidence in [EVIDENCE.md](EVIDENCE.md) — a document, an object, a statement, an image or a technical record — and works outward: what the record says, who handled it, where accounts disagree. A named suspect is never the starting point; a person enters only where a record names them. Findings are labelled documented / reported / inference / not supported, and conflicts between sources are logged as `DC` numbers.

**Evidence rules in one line:** primary record first; say what the record says, what we read from it, and what we infer; mark unread and illegible fields; preserve contradictions; log checked-without-match, blocked and not-checked lists.

**Rights:** FBI records are U.S. government works in the public domain. This repo commits links, derived tables and short quotations, not page images. Text written here is CC BY 4.0; quoted third-party material remains its owners'.
