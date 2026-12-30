# Round 01 · What the released FBI file is

**The FBI Vault's D. B. Cooper file is 123 PDF parts — 2,608,545,957 bytes, about 44,755 page images — and the Internet Archive's OCR mirror of it does not follow the Vault's part numbering for the first thirteen parts. The mirror's "D.B. Cooper 02–07" are byte-identical copies of Vault Parts 08–13, and the current Vault Parts 01–07 (the 161-page opening file) are not in the mirror at all; two legacy 161-page scans stand in their place.** Cite Vault part numbers and pages, using the [per-part manifest](../sources/fbi-vault-parts.csv) to find the mirror's OCR for a given part. [S001](../SOURCES.md#s001), [S002](../SOURCES.md#s002), [S003](../SOURCES.md#s003), [S004](../SOURCES.md#s004)

## Findings

| # | Finding | Evidence and limit |
|---|---|---|
| 1 | The Vault lists **123 parts**, numbered 01–123 with no gaps, across four 40-item listing pages. | Read the four listing pages of [S001](../SOURCES.md#s001) in a browser session, 2026-12-29. The Vault rejects plain `curl` (HTTP 403, browser check); a browser loads the pages. |
| 2 | The 123 Vault PDFs total **2,608,545,957 bytes** (2.61 GB). | PDF byte sizes read from each of the 123 Vault part view pages ("PDF document, … (N bytes)"), 2026-12-29. Recorded per part in [S004](../SOURCES.md#s004). Sizes are as displayed by the Vault; we did not download the 116 large parts to re-measure them. |
| 3 | Total extent is **44,755 page images**: Parts 01–07 = **161 pages**; Parts 08–123 = **44,594 pages**. | Parts 01–07: PDFs downloaded from the Vault, page counts read from the files — Part 01 (35), 02 (22), 03 (23), 04 (25), 05 (6), 06 (25), 07 (25). Parts 08–123: Internet Archive leaf counts for the 116 components that match Vault byte sizes exactly. Page count counts scanned leaves, including covers and blank versos; it is not a count of "documents". |
| 4 | The mirror holds **124 PDF/OCR components, 47,449 leaves**, and its early names mislead. | [`archive.org/details/D.B.Cooper`](https://archive.org/details/D.B.Cooper) metadata and per-component page-number JSON, 2026-12-29. 116 components match Vault Parts 08–123 by **exact byte size** (Parts 08–13 each have a second byte-identical copy under the names "D.B. Cooper 02"–"07"; MD5 match). Two further components are 161-page legacy scans, "Cooper, D.B.pdf" (28,774,122 bytes) and "D.B. Cooper 01.pdf" (48,492,432 bytes). Arithmetic: 44,594 + 2,533 (six duplicate pairs) + 322 (two 161-pp legacy scans) = 47,449. |
| 5 | **No mirror component matches Vault Parts 01–07** by byte size; the mirror's OCR therefore does not cover the current opening parts. | Searched all 245 PDF entries in the mirror metadata for the seven Vault sizes (4,167,160 / 5,189,215 / 4,333,369 / 4,894,303 / 826,943 / 4,020,717 / 4,115,769 bytes): no match. The two 161-page legacy scans share the opening parts' combined page count and open with the same FOI/PA cover sheet, but whether either is a straight concatenation of Vault Parts 01–07 was **not** established (the Vault's text layer for Parts 02–07 is too garbled to align). |
| 6 | The opening parts are the 1971–72 paper trail of the **ransom money** itself. | Part 01 opens with the FOI/PA cover sheet ("SUBJECT: D. B. COOPER"; "UNKNOWN SUBJECT; HIJACKING OF NORTHWEST AIRLINES FLIGHT 305 PORTLAND, OREGON 11/24/71") and a December 1971 announcement of the "ransom list". Part 04 carries a 1972 criminal information naming "JOHN LEWIS and DONALD SYLVESTER MURPHY" and a scheme to copy $20 bills from serial numbers on the ransom list to defraud Karl Fleming of *Newsweek*; Part 06 contains a clipping describing publication of "the complete list of serial numbers of 10,000 $20 bills" and "34 pages of numbers in the FBI's official list". All from the Vault PDFs' text layer, which is clean for Part 01 but garble-heavy for Parts 02–07 — **OCR-only, to be verified against page images in a later round**. |
| 7 | OCR state differs by source. | The mirror's Internet Archive OCR is searchable across Parts 08–123. The Vault's own text layer is readable for Part 01 and badly garbled for Parts 02–07. The mirror `*_djvu.txt` files carry no page breaks, so page locators come from `*_page_numbers.json` / `*_scandata.xml`. |
| 8 | The released file reaches the 2016 litigation era. | Mirror OCR for Part 123 opens with an FOI/PA "Deleted Page Information Sheet" citing "FOI/PA# 1:16-cv-01790-03" and 26 deleted pages (duplicates). OCR-only. |

### Vault Parts 01–07 (opening file) — measured

| Part | Vault PDF bytes | Pages | Mirror match |
|---|---|---|---|
| 01 | 4,167,160 | 35 | none (mirror: two legacy 161-pp scans) |
| 02 | 5,189,215 | 22 | none |
| 03 | 4,333,369 | 23 | none |
| 04 | 4,894,303 | 25 | none |
| 05 | 826,943 | 6 | none |
| 06 | 4,020,717 | 25 | none |
| 07 | 4,115,769 | 25 | none |
| **Total** | **27,547,476** | **161** | |

## What this changes / what it does not settle

- **Changes:** anyone citing the Internet Archive copy by its filename ("D.B. Cooper Part 03", "D.B. Cooper 02") risks citing the wrong Vault part. From this round on, citations use Vault part numbers, with [sources/fbi-vault-parts.csv](../sources/fbi-vault-parts.csv) as the crosswalk. It also establishes the scale of the corpus (123 parts, 44,755 pages) for planning rounds.
- **Does not settle:** the history of the release. Whether the Vault's 123 parts were released in stages, and when the opening parts were re-scanned, is not recorded in the documents we read. Whether the mirror's two legacy 161-page scans are concatenations of Vault Parts 01–07 remains open. No content claim in this round (finding 6) is image-verified yet.
- **Not a claim:** nothing here bears on who the hijacker was or what happened to the money.

## Checked without a match

- Exact byte-size match in the Internet Archive mirror for each of Vault Parts 01–07 (all 245 mirror PDF entries checked by size): none.
- Vault part numbering: no gaps in 01–123.

## Blocked

- None. The Vault's 403 is a browser check, not a paywall: the listing and part pages read normally in a browser session.
- Not attempted: downloading the 116 large Vault PDFs (2.58 GB) to verify page counts and MD5 against the mirror; the mirror matches by exact byte size only.

## Not checked

- NARA or court copies of the same records; anything dated after the last documents in the file.
- The Vault's own page-level images for Parts 02–07 (needed for readable quotation) — next round.
- Whether the mirror's OCR for Parts 08–123 omits any pages present in the Vault PDFs (byte-size equality makes omissions unlikely but does not prove page-for-page identity of content).

No people, witnesses or archives were contacted; no records were ordered and no fees were paid. No page images or PDFs were committed to this repository; all working OCR and downloaded parts live in the git-ignored `private/` directory.
