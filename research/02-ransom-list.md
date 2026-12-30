# Round 02 · The ransom list and the Tena Bar serial numbers

*Evidence: [E02](../EVIDENCE.md#e02) (the ransom list; status now `read`) and [E03](../EVIDENCE.md#e03) (the $5,800 recovered at Tena Bar; status now `read`, partial). Issue [#4](https://github.com/Clevis22/db-cooper/issues/4).*

**The released FBI file contains the 34-page ransom list — Vault Part 55, PDF pp. 159–192, printed pages 1–34 — under a 29 November 1971 cover letter (p. 158). Four $20 bills documented as FBI Laboratory specimens Q60–Q63 (18 March 1980 report) carry serial numbers that all appear on that 1971 list, character for character: G03072381B, L10919321A, L55066857A and L32987392A (list pp. 4, 11, 30 and 19; series 1969). The 4 November 1982 letter lists the same four serials among bills said to have been found on 10 February 1980 in Columbia River sand (the Tena Bar recovery), but the custody link is not yet settled: the Lab report says specimens were received on 3 February 1980, seven days before that discovery date (DC-01), and no submission/receipt record was found. The serial comparison stands. The limit is scope: it verifies four documented serials, not the other ~286 bills; it shows they are on the Bureau's list of bills paid, not that a particular bill could not have been copied or counterfeited, and it says nothing about how the money reached Tena Bar.**

## Documents read

| Document | Vault locator | What it is / says | Image-verified? |
|---|---|---|---|
| Ransom-list cover letter | **Part 55, PDF p. 158** | FBI, Office of the Director, **29 November 1971**, "LIST OF RANSOM BILLS PAID IN AIR PIRACY CASE": $20 Federal Reserve Notes; series year shown by last two digits after the serial number; instructs holders to check currency and telephone the nearest FBI office. Signed John Edgar Hoover. | Yes (full page) |
| The ransom list | **Part 55, PDF pp. 159–192** = printed pages **1–34** | Headed "$20 FEDERAL RESERVE NOTE — PAGE N"; columns of prefix + 8-digit serial + suffix + series year (`69` or `63A`). Headers read on images at printed pp. 1, 4, 11, 19, 30 and 34; the run is 34 leaves. | Yes (target rows and sampled headers) |
| FBI Laboratory report, 18 March 1980 | **Part 70, PDF p. 175** (duplicate copy p. 182) | Lab. No. 00304057 D LL VJ; specimens received **3 February 1980** (conflicts with 10 Feb discovery, DC-01); "Four United States Twenty Dollar Bills" **Q60–Q63**, each with serial number. Report concerns mineralogical material; Q60–Q63 “were photographed and will be returned with the results of the fingerprint examination.” The report records a planned return, not confirmation of delivery (AI-004). | Yes (p. 175; p. 182 lower quality — see AI-001) |
| Letter to Richard T. Tosaw, 4 November 1982 | **Part 97, PDF p. 21** | William M. Baker, SAC Portland: on **10 February 1980** approximately 290 $20 bills were located in Columbia River sand, in packets and serial-number sequence; serials obtained only from the top portion of each bundle; lists **13 serial numbers with series year**, the first four being Q60–Q63. Links the four serials to the find; receipt-before-discovery conflict is DC-01. | Yes (full page) |
| 1986 physical inventory of recovered money | **Part 97, PDF p. 100** (inventory continues pp. 101–104, OCR only) | Inventory taken 2–16 January 1986 of serial numbers legible on "money recovered … in 1981" [sic; see DC-02]; first heading **"CLEAR SMALL PLASTIC FOLDER - FOUR $20.00 BILLS"** lists L55066857A, L32987392A, G03072381B, L10919321A. | Yes (p. 100) |

## The four matches

Serial format on the printed list is **letter + 2 digits + 3 digits + 3 digits + suffix letter**, followed by the series year. Spacing is typographic; the normalized serial is the letter, eight digits, suffix.

| Specimen | Serial read on 1980 report (Part 70 p. 175) | Printed list entry (as spaced) | Series | List locator (Vault Part 55) | Match |
|---|---|---|---|---|---|
| Q60 | **G03072381B** | `G03 072 381B 69` | 1969 | PDF p. 162 = printed list p. 4 | exact, 10/10 characters |
| Q61 | **L10919321A** | `L10 919 321A 69` | 1969 | PDF p. 169 = printed list p. 11 | exact, 10/10 characters |
| Q62 | **L55066857A** | `L55 066 857A 69` | 1969 | PDF p. 188 = printed list p. 30 | exact, 10/10 characters |
| Q63 | **L32987392A** | `L32 987 392A 69` | 1969 | PDF p. 177 = printed list p. 19 | exact, 10/10 characters |

- **Result: 4 documented serials checked; 4 exact matches; 0 mismatches; 0 unresolved characters in the matched rows.** No character was filled from the expected match. This is cross-document serial agreement between the list image and the recovered-bill report image, not an independently scored transcription-accuracy result.
- The 1982 letter records the same four serials and the same series year (1969) for each; it may repeat the Laboratory's earlier work and is not counted as an independent reading.
- The 1986 inventory records the same four serials in the "clear small plastic folder" group; it also is not counted as an independent reading (three records, dependence not established).

## Method and search record

- **OCR search:** all 118 Internet Archive mirror OCR components in the git-ignored `private/fbi-vault-ocr/` (Parts 08–123, including duplicate components) plus the Vault PDF text layer extracted from Parts 01–07 (161 pages). Terms: `ransom list`, `Tena Bar`, `Tena`, `serial`, `5,800`, `294`, `Q58`, `Q60`, `legible`, `MONEY IN PLASTIC FOLDER`, `Oregon Journal`, `republish`, and numeric serial fragments. The list was not labelled "ransom list" on its own pages (it says "LIST OF RANSOM BILLS" on the cover); it was found by following the 1982/1986 recovered-money records (Part 97) and then searching adjacent military-style serial formatting in Part 55.
- **Page images:** mirror PDFs that byte-size-match the Vault parts (Round 01 manifest): Part 55 (`D.B. Cooper Part 55 of 55.pdf`, 13,237,777 bytes, 241 pp.), Part 70 (`D.B. Cooper Part 70 of 70.pdf`, 20,992,271 bytes, 352 pp.), Part 97 (`D.B. Cooper Skyjacking Part 97.pdf`, 18,255,063 bytes, 352 pp.). Pages rendered locally with PyPDFium2 at 3× (~216 dpi) and read on cropped regions; no page images were committed.
- **Matching rule (fixed in issue #4):** full serial (prefix if any, eight digits, suffix letter if any) must be equal after removing printed spacing; a damaged character is never filled from the expected match. A partial or damaged field is logged as unresolved, not matched.
- **Related copies (OCR only, not used as match evidence):** the same list entries also appear in the 1973/1970s *Oregon Journal* reprint clippings (e.g. Part 54 p. 21 clipping "Cooper Bill List, Sparks New Leads"; part of the list in Parts 54 and 79 OCR at pp. 160–166, 172, 175, 187–188, 248, 258). Only the original Nov 1971 list in Part 55 is used for the headline match.

## What this changes / what it does not settle

- **Changes:** R02's premise that the list pages were not located is superseded — the complete 34-page printed list and its 29 November 1971 cover letter are in **Part 55**. E02 moves from `index hit (OCR)` to `read`. E03 moves to `read` (partial: recovery records and three item documents read; the 1980 recovery FD-302s and full inventory are still OCR/index-level). C02 gains an image-verified primary record.
- **Adds new documented facts:** the four Q60–Q63 serials (Part 70 p. 175), the 13-serial 1982 letter (Part 97 p. 21), the four-serial 1986 folder-0 inventory (Part 97 p. 100), and the four exact list matches (Part 55 pp. 162, 169, 188, 177).
- **Adds a custody-date conflict (DC-01):** the 18 March 1980 Lab report says its four specimens were received on 3 February 1980, while the 1982 letter says the bills were located on 10 February 1980. Both dates are image-verified; the link between the four specimens and the find is qualified pending a submission/receipt record. The inventory's 1981 date is a second open date conflict (DC-02).
- **Does not settle:** whether all ~290 recovered bills match the list (only four serials were transcribed here from the clearest 1980 document; the 1986 inventory has more legible serials but was only OCR-screened); whether a listed serial was counterfeited or copied (the file separately documents a 1972 prosecution over copied serials, E12); how or when the packets reached Tena Bar; or who the hijacker was.
- **A match is not the same as authenticity:** the list is the Bureau's list of serial numbers of the $200,000 paid out. Finding the same serials on a recovered bill confirms the 1980 bills answer to that list; it does not by itself prove the specific paper is genuine, nor rule out an official bookkeeping error.

## Checked without a match

- **None.** All four target serials sought on the 1971 list were found; no candidate failed to appear.

## Blocked

- **Tosaw, *D.B. Cooper, dead or alive?* (1984), serial-number appendix.** Internet Archive item `dbcooperdeadoral0000tosa` is lending/access-restricted (not readable or searchable via the public full-text endpoints tried); not borrowed, not used. Now that the original 1971 list has been found in Part 55, it is not needed for the demonstration.
- **Exact bill count.** The 1982 letter states the Laboratory could not determine the exact number of bills because of deterioration (approx. 290). The 1986 inventory lists only legible fields, and many entries are partial or blank; a complete per-bill match is not possible from those records.
- **Page-image verification of all 1986 inventory rows.** Only the first inventory page (Part 97 p. 100) was rendered and read; pp. 101–104 remain OCR-level.
- **Submission/receipt record for Q60–Q63.** Not located; would address why the Lab report says specimens received 3 February 1980, before the 10 February 1980 discovery (DC-01). Recorded as blocked/next check, not resolved.

## Not checked

- The remaining **nine** serials in the 4 November 1982 letter (aside from Q60–Q63) were not individually image-checked against the list. OCR candidates appear on Part 55 pages 160, 166, 172, 175, 187 and 188, but that is an unverified search aid, not a result.
- The remaining legible serials in the 1986 inventory (Part 97 pp. 100–104) were not audited. An OCR-only exact-string pass over 108 full-serial tokens yielded 19 strings also present in OCR text of the list pages; OCR substitutions (for example "£55" for "L55") make that an undercount, so it is a lead list only, not a match claim.
- Full page-by-page transcription or collation of the 34 list pages (nominally 10,000 entries) was not attempted; only the four target entries and six page headers were checked on images.
- Parts 01–02, 06 and 08 announcements and clippings about the list were not image-read in this round; their OCR wording is carried from Round 01 as OCR-only.
- The 1973/1970s *Oregon Journal* reprint clippings (Parts 54, 79) were not image-read for this report beyond the header/row OCR noted above.

## AI evaluation (prospective case study, Round 02)

Fixed-sample agent log: [02-sample-log.md](02-sample-log.md) (page-level OCR/text-layer results for all 40 sample pages, including no-hit pages, preserved before human review).

```text
Task / issue / model and tools: Match documented Tena Bar serials to a contemporary ransom list; issue #4; model deepseek-v4.1-flash; tools terminal/Python (pypdfium2, PIL), Internet Archive metadata/OCR files, and the vision image reader.
Revisions: first reviewable draft 3d46e99; first review corrections ab9e9f5; second review corrections in the AI-004 commit on PR #5.
Scope / sample / matching rule / deviations: All 123 Vault parts via OCR search; image inspection targeted on Parts 55, 70 and 97. Fixed manual sample from the issue (Part 01 pp. 1–10; Part 02 pp. 1–5; Part 06 pp. 1–10; Part 43 pp. 1–10; Part 63 pp. 1–5; 40 pages) was fixed before searching; agent page-level results are in 02-sample-log.md; human read still pending. Matching rule: full serial equality after removing printed spacing; no filled damaged characters. No departure from search boundaries; the list was found in Part 55 (inside the stated scope).
Human review scope / blind or not / pending checks: Pending. The owner PR review by Clevis22 is an agent review, not the pending human audit. No independent human read of the sample or of citation pairs yet; blind status not established and not claimed.
Scorecard counts and exclusions: Coverage — OCR full-text of 118 mirror components (Parts 08–123) + text layer of Parts 01–07 (161 pp; 123 parts / 44,755 leaves in scope); 11 unique page images visually inspected (Part 55 pp. 158, 159, 162, 169, 177, 188, 192; Part 70 pp. 175, 182; Part 97 pp. 21, 100); 0/40 fixed-sample pages image-read. Citation support — agent self-check: 4/4 target serial claim–citation pairs resolve on the page images; human citation support unmeasured (0 human-checked pairs; pending review). Reading accuracy — unmeasured pending independent human transcription; the 4/4 figure is cross-document serial agreement between two image readings by the same agent/vision pipeline, not an independently measured accuracy score. Agent-side raw-OCR-vs-image corrections are in AI-001 (raw OCR alone did not cleanly resolve three of four list rows); 0 human-scored fields. Missed evidence — not measured; 02-sample-log.md records the agent's page-level results (1 list-format statement, Part 06 p. 2 OCR; 2 recovery-context mentions, Part 63 pp. 3, 5 OCR; 0 serial entries); human blind read pending. Discrepancy detection — 2 open date conflicts logged from image-read records (DC-01 receipt 3 Feb vs discovery 10 Feb; DC-02 inventory 1981 vs 1980), 0 false alarms adjudicated; DC-01 was missed in the first draft and caught by review (AI-002). Claim tracing and novelty — 4/4 target serials traced to three records (1980 Lab report, 1982 letter, 1986 inventory) and the 1971 list; the three recovered-bill records are not assumed independent (1982 letter may repeat earlier work); no novelty claim beyond this repository. Reproduction — page locators, search terms and image-crop route above. Effort — not logged/measured.
Error IDs / changes / corrected revision: AI-001 (OCR substitutions caught before first draft), AI-002 (missed custody-date conflict, caught by owner review), AI-003 (scorecard mislabelled cross-document agreement as accuracy and omitted the fixed-sample log); AI-004 (planned return described as completed, caught by second agent review). Serial comparison unchanged.
Reproduction instructions / effort / limitations: See Method above and 02-sample-log.md; fixed-sample human check remains pending; no page images committed; private working files are git-ignored.
```

Link the [error register](../AI-ERRORS.md). This is a single targeted case, not a general benchmark; no claim of AI reliability beyond this task is made.

No people, witnesses or archives were contacted; no records were ordered and no fees were paid. No page images or PDFs were committed; working OCR, PDFs, rendered pages and crops live in the git-ignored `private/` directory.
