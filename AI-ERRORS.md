# AI error register

Round 02 has four corrections logged (AI-001–AI-004: one pre-publication OCR fix and three caught by review), and Round 03 adds AI-005 (a Round 02 announcement-attribution error caught while checking Round 02 follow-up items). Round 04 adds AI-006 and AI-007 (caught before the first draft) and AI-008 (caught in PR review). No prospective rounds have been scored yet. An incomplete log is not evidence of perfect accuracy.

Log material errors even if caught before merge. A material error changes a claim, locator, interpretation, search result or decision. A disagreement between historical records belongs in the [case register](CASE.md); misrepresenting that disagreement belongs here. Link both if applicable.

Use a permanent `AI-001` style ID. Keep suspected errors separate from confirmed errors. Record false alarms and preserve superseded readings without repeating sensitive details.

```text
ID / round / issue / first affected revision:
Status: suspected | confirmed | corrected | dismissed
Type: invented claim or source | OCR | mistaken linkage | duplicate source |
      missed evidence | bias | unsupported inference | calculation | other
Original claim and public locator:
How detected and by whom (agent, human, script):
Evidence for the correction or dismissal:
Impact on other claims, datasets and reports:
Correction PR / revision / independent recheck:
Prevention step and how to test it:
```

Correct affected records together, link back to the original revision and note any unresolved impact. If a previously published conclusion changes, flag the correction in its report and the research index. Do not silently remove a failed result.

## Log

### AI-001

```text
ID / round / issue / first affected revision: AI-001 / Round 02 / #4 / pre-publication working OCR (no committed reading)
Status: corrected
Type: OCR
Original claim and public locator: OCR-derived readings of recovered serials and list rows contained substitutions: 1982 letter OCR "F 20209868 A" vs image "J 20209868 A" (Part 97 p. 21); OCR "E 20301456 A" vs image "L 20301456 A" (Part 97 p. 21); list row OCR "LEO 919 321A" vs image "L10 919 321A" (Part 55 p. 169); "£55 066 857A" vs image "L55 066 857A" (Part 55 p. 188); "G03 072 38CB"/"972 3818" vs image "G03 072 381B" (Part 55 p. 162); and the duplicate lab-report copy (Part 70 p. 182) gave inconsistent image readings for Q61–Q63 (vs the clean copy p. 175).
How detected and by whom (agent, human, script): Agent image inspection of rendered page crops (vision reader), 2026-12-29.
Evidence for the correction or dismissal: Page images at Part 55 pp. 162, 169, 177, 188; Part 70 p. 175; Part 97 p. 21.
Impact on other claims, datasets and reports: None on the published draft — readings were corrected before the first commit; the report relies on image-verified readings only. Raw OCR would not have established three of four list matches.
Correction PR / revision / independent recheck: This Round 02 PR; independent human recheck pending with owner review.
Prevention step and how to test it: For any serial, name or date claim, crop and read the page image; never fill a damaged character from an expected match; treat duplicate copies as the same source and compare image quality. Test: re-read the four match rows and the 13-serial 1982 letter from the images without using OCR.
```

### AI-002

```text
ID / round / issue / first affected revision: AI-002 / Round 02 / #4 / 3d46e99
Status: corrected
Type: missed evidence
Original claim and public locator: First draft linked the Q60–Q63 specimens to the 10 Feb 1980 Columbia River find without flagging that the 18 Mar 1980 Lab report says "Specimens received February 3, 1980" (Part 70 pp. 175, 182), placing receipt seven days before the stated discovery; C05 and the summary stated the custody link unqualified.
How detected and by whom (agent, human, script): Owner PR review (Clevis22 agent review, not the pending human audit), 2026-12-30.
Evidence for the correction or dismissal: Image-verified dates: Part 70 p. 175 "Specimens received February 3, 1980"; Part 97 p. 21 "On February 10, 1980, approximately 290 $20 bills were located in the sand of the Columbia River."
Impact on other claims, datasets and reports: C05 qualified; DC-01 logged in CASE.md; summary and documents table qualify the custody link pending a submission/receipt record. Serial comparison C06 unchanged.
Correction PR / revision / independent recheck: This Round 02 PR, second commit; independent human recheck pending.
Prevention step and how to test it: Extract and compare every date in a custody chain (receipt, discovery, transfer, inventory) before asserting a link; record conflicts as separate DC entries. Test: re-read the Lab report and 1982 letter dates from the images and confirm DC-01 remains open.
```

### AI-003

```text
ID / round / issue / first affected revision: AI-003 / Round 02 / #4 / 3d46e99
Status: corrected
Type: other (evaluation-score misclassification)
Original claim and public locator: First-draft scorecard in research/02-ransom-list.md presented the 4/4 image match as "Reading accuracy — 4/4 exact" and "Citation support — 4/4 target serials matched to images", and described the 1982 letter and 1986 inventory as independent repeats; it also lacked page-level agent results for the fixed sample before review.
How detected and by whom (agent, human, script): Owner PR review (Clevis22 agent review), 2026-12-30.
Evidence for the correction or dismissal: AI-EVALUATION.md defines reading accuracy against independent human transcription and separates source checks from agent-only checks; the review noted the three recovered-bill records may share origin.
Impact on other claims, datasets and reports: Scorecard now marks independent reading accuracy and human citation support unmeasured; treats the three records as records, not independent readings; adds research/02-sample-log.md with page-level OCR/text-layer results for the 40-page fixed sample before human review; unchanged serial comparison.
Correction PR / revision / independent recheck: This Round 02 PR, second commit; human review still pending.
Prevention step and how to test it: Do not label cross-document agreement as reading accuracy; state the denominator and who measured it; preserve agent page-level sample results (including no-hits) in the repo before human feedback. Test: check every scorecard row has an explicit measured/unmeasured/pending label and a denominator.
```

### AI-004

```text
ID / round / issue / first affected revision: AI-004 / Round 02 / #4 / 3d46e99
Status: corrected
Type: interpretation (custody)
Original claim and public locator: The documents table said the bills were photographed and returned with fingerprint results (Part 70 p. 175).
How detected and by whom: Second agent review of ab9e9f5, https://github.com/Clevis22/db-cooper/pull/5#pullrequestreview-6554385469
Evidence: Q60–Q63 “were photographed and will be returned with the results of the fingerprint examination.” Only photography is described as completed.
Impact: Return is not established by this report. Serial matches unchanged; DC-01 and DC-02 remain open.
Correction PR / revision / independent recheck: PR #5, AI-004 correction commit; human review pending.
Prevention: Preserve verb tense in custody summaries. Check for a dated transfer or receipt before recording a planned return as completed.
```

### AI-005

```text
ID / round / issue / first affected revision: AI-005 / Round 02 and Round 03 / #4, #6 / 8e88342 (Round 01 C02/DC-c3 attribution; carried into Round 02 at 3d46e99; Round 03 main baseline: 4889a9c)
Status: corrected
Type: mistaken linkage (record attribution)
Original claim and public locator: Round 02's C02/E02 rows and report described "Dec 1971 announcements" of the ransom list in Vault Parts 01, 02 and 08 and listed an "earlier OCR announcement" in Part 06; Round 02 said the Parts 01–02, 06 and 08 announcement/clipping images were not read.
How detected and by whom (agent, human, script): Agent image check of the cited parts during Round 02 follow-up work, 2026-12-30.
Evidence for the correction or dismissal: Part 08 p. 36 is an 8 Dec 1971 FBI NITEL teletype transmitting the Attorney General / Director Hoover press release ("RANSOM LIST," THIRTY FOUR PAGES IN LENGTH); Part 08 p. 73 is a San Diego Union clipping dated 30 Dec 1971. Part 06 pp. 2 and 12 are FBI FD-350 mounts of The Oregon Journal (Portland) clippings about publishing the list; the year digits on the mounts are partly cut, but the article text dates them two years after the hijacking (Thanksgiving Day start; p. 12 refers to a Tuesday — 27 Nov 1973 was a Tuesday), so they are 1973 reproductions, not Dec 1971 announcements. Part 06 pp. 3–6, 8–9, 13–14 are reproduced list pages. Part 01 pp. 7–8 (Feb 1972 / Jan 1972 magazine pages) and Part 02 p. 8 (13 Apr 1972 clipping) are not list announcements.
Impact on other claims, datasets and reports: C02 and E02 wording corrected; DC-c3 closed as consistent (both sides image-verified as 34 pages). The list's location (Part 55) and the four serial matches are unchanged.
Correction PR / revision / independent recheck: Round 03 PR; human recheck pending.
Prevention step and how to test it: Date and identify a clipping from its own mount and article text on the page image before assigning it to an announcement year or a part. Test: re-read Part 06 p. 2 and p. 12 mounts and the Part 08 p. 36 header without OCR.
```

### AI-006

```text
ID / round / issue / first affected revision: AI-006 / Round 04 / #8 / pre-publication working OCR (no committed reading)
Status: corrected
Type: OCR
Original claim and public locator: Before image checks, the mirror text layer supplied dates that did not match the page images: FD-302 dictated date read "2/29/80" on Part 96 p. 336 vs image "2/19/80"; report dates/years read "February 3, 1986" / "March 18, 1986" on copies in Parts 43, 66 and 96 vs images "1980"; Part 43 p. 422 year glyph is damaged.
How detected and by whom (agent, human, script): Agent image inspection of rendered pages and crops, 2026-12-30, before drafting.
Evidence for the correction or dismissal: Page images at Part 96 pp. 336, 338, 339 (date dictated 2/19/80); Part 43 pp. 422–423; Part 66 p. 324; Part 96 p. 342; Part 70 pp. 175, 182; Part 44 pp. 4–5 (clean copies: 18 Mar 1980 / received 3 Feb 1980; Part 43 p. 422 year damaged).
Impact on other claims, datasets and reports: No published claim affected — the draft uses only image-verified dates. The OCR date traps are recorded so later searches do not cite "1986" or "2/29/80".
Correction PR / revision / independent recheck: This Round 04 PR; independent human recheck pending.
Prevention step and how to test it: Treat mirror OCR dates as search aids only; read the date and year on the page image from a clean duplicate copy. Test: re-read the dictated date on Part 96 pp. 336–339 and the received year on Part 66 p. 324 without OCR.
```

### AI-007

```text
ID / round / issue / first affected revision: AI-007 / Round 04 / #8 / pre-publication working locator (no committed reading)
Status: corrected
Type: other (finding-aid page mapping)
Original claim and public locator: Using the mirror `_hocr_searchtext` plus `hocr_pageindex` offsets placed the 20 Feb 1980 teletype text at Part 96 p. 15. Image inspection showed Part 96 p. 15 is an Oregonian clipping of 22 Nov 1973 (DB Cooper-42913), not the teletype.
How detected and by whom (agent, human, script): Agent rendered and vision-read Part 96 p. 15 while checking the candidate page, 2026-12-30, before drafting.
Evidence for the correction or dismissal: Part 96 p. 15 image (1973 clipping) vs Part 96 pp. 302–307 (the six-page 20 Feb 1980 teletype, DB Cooper-43236 to -43241), confirmed on page images; mirror `_text.pdf` per-page extraction placed the same text at pp. 302–307.
Impact on other claims, datasets and reports: No published claim affected; page locators in Round 04 use the per-page `_text.pdf` and image checks. hOCR page-index offsets are not used for page citations.
Correction PR / revision / independent recheck: This Round 04 PR; independent human recheck pending.
Prevention step and how to test it: Do not map search-text character offsets to scan pages for citation; use the mirror `_text.pdf` per-page text or render the candidate page image before citing a page. Test: confirm the 20 Feb 1980 teletype on Part 96 pp. 302 and 307 images.
```

### AI-008

```text
ID / round / issue / first affected revision: AI-008 / Round 04 / #8 / 9692a01
Status: corrected
Type: verification status and overstatement of evidence
Original claim and public locator: CASE.md C08 and DC-01 treated Part 96 p. 340 as image-read. Round 04 also overstated the damaged year on Part 43 p. 422, actual delivery times, Q58 return and the scope of negative searches.
How detected and by whom (agent, human, script): Agent PR review against the source table, coverage log and Part 96 p. 290 image.
Evidence for the correction or dismissal: Part 96 pp. 336–339 were image-read, p. 340 text-layer only. Part 96 p. 290 gives an ETA; Part 70 p. 194 gives a date. Part 96 pp. 341, 344 describe return arrangements, not delivery. No intake record was located in the search; existence elsewhere is unknown.
Impact on other claims, datasets and reports: Qualified the report, registers, index and PR summary. Provenance unchanged; DC-01 remains open. Original sample log preserved.
Correction PR / revision / independent recheck: PR #9 review follow-up; independent human check pending.
Prevention step and how to test it: Compare each cited page with the image log, mark damaged fields separately, and check custody verbs against the exact wording before publication.
```
