# AI error register

No prospective rounds have been scored yet; Round 02 has one pre-publication correction logged (AI-001). An incomplete log is not evidence of perfect accuracy.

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
