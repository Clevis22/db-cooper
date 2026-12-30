# Research rules

## Scope and conduct

- Case: the 24 November 1971 hijacking of Northwest Orient Airlines Flight 305 ("Dan Cooper" / "D. B. Cooper").
- Public records only. No contacting witnesses, families, suspects, journalists or archives; no payments or fees; no requests for records; no access to leaked or non-public material. If a record needs an archive visit or a fee, record it as blocked with the repository and reference.
- No one is named as Cooper on this repo's authority. Named individuals appear only as they appear in official files or published reporting, attributed to that source. Do not add addresses, relations or other personal details of private or living people.
- Do not speculate about living people. Do not publish composite images or reconstructions that could identify a private individual.

## Evidence-first questions

- Every round starts from an item of evidence — an `E` number in [EVIDENCE.md](EVIDENCE.md), or a specific record locator — and works outward: what it is, what the record says about it, who handled it, what was done to it, where accounts disagree.
- Do **not** start a round from a named suspect, a suspect theory, a lead from a forum or a documentary's favourite candidate. That inverts the reasoning and invites confirmation bias. A person enters the file only where a record names them, and is then described as "named in the record", not as "a suspect".
- Track each evidence item's status honestly (`to locate` / `index hit (OCR)` / `read` / `reported`) and update the row when a round changes it.
- Log conflicts between two sources in the discrepancy register with a `DC` number and both locators. Do not resolve a conflict by preference; say which side is image-verified and which is not.
- Keep speculation out of the claim ledger. If a claim circulates but no record supports it, put it in a "not supported by any record we have read" note, not in the ledger.

## Evidence standards

1. Before starting a round, read `CASE.md`, `SOURCES.md`, `OPEN-QUESTIONS.md`, the issue and prior rounds. Claim one question per issue, reserve a round number, branch from updated `main` as `research/NN-slug`.
2. Cite the primary record: FBI Vault part number and PDF page (as printed page or leaf), or archive.org identifier and leaf, plus what was actually read and the access date. `sources/fbi-vault-parts.csv` maps Vault parts to mirror files.
3. Keep the record's words, our reading, and our inference separate. Quote short passages exactly; mark `[sic]` and `[unclear]`; do not paraphrase a key phrase without quoting it.
4. OCR is a finding aid, not a reading. The Vault's own text layer is badly garbled for several opening parts. When a claim turns on a word, number, name or date, verify against the page image (or a clean transcription) and say that you did. A field read only from OCR is tentative.
5. Preserve contradictions between sources; do not resolve them by preference. Separate **verified hits**, **checked without a match**, **blocked**, and **not checked**.
6. Do not treat a secondary account (news article, book, documentary, podcast, forum) as the record. Secondary claims go in the claim ledger as "reported", with the primary record that would settle them named.
7. One round, one finding-first report: `research/NN-topic.md` leads with a bold paragraph stating the finding and its limit, then sources, tables, and a closing line confirming that no outside contacts, orders or fees were made.
8. Update `SOURCES.md`, `CASE.md`, `OPEN-QUESTIONS.md` and the research index in the same PR. Note what a round supersedes.
9. Commit links, derived tables and short quotations only. Do not commit page images or large extractions unless the owner has cleared them. Keep working copies in the git-ignored `private/`.
10. Open a PR and stop for the owner's review. Use `Closes #N` only when the whole issue is answered; otherwise `Related to #N`. Never push research directly to `main`, merge, or enable auto-merge without explicit approval.

## AI-assisted rounds

From Round 02, follow the [methodology](METHODOLOGY.md) and [evaluation protocol](AI-EVALUATION.md). Define the sample before searching, preserve the first reviewable revision, include the scorecard and log material [errors](AI-ERRORS.md). Never count model agreement or merge approval as independent source verification.
