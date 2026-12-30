# Source register

Stable `S` numbers for records and finding aids cited in round reports. Links are locators; access dates say when we pulled them. Nothing here is a claim of ownership, and no page images are committed.

### S001

**FBI Vault — D. B. Cooper (file index).** Federal Bureau of Investigation, The Vault FOIA library, <https://vault.fbi.gov/D-B-Cooper%20>. Lists 123 parts ("D.B. Cooper Part 01" … "Part 123") across four listing pages (`?b_start:int=0/40/80/120`), no gaps in numbering. Case summary on the index page. Accessed 2026-12-29. The index pages sit behind a browser check: plain curl returns HTTP 403; a browser session loads them.

### S002

**FBI Vault — D. B. Cooper Parts 01–07 (PDFs).** Downloaded from the Vault's part view pages, 2026-12-29. These seven parts together are 161 page images: Part 01 (35 pp, 4,167,160 bytes), Part 02 (22 pp, 5,189,215), Part 03 (23 pp, 4,333,369), Part 04 (25 pp, 4,894,303), Part 05 (6 pp, 826,943), Part 06 (25 pp, 4,020,717), Part 07 (25 pp, 4,115,769). Part 01 opens with the bureau's FOI/PA cover sheet ("SUBJECT: D. B. COOPER", "UNKNOWN SUBJECT; HIJACKING OF NORTHWEST AIRLINES FLIGHT 305 PORTLAND, OREGON 11/24/71") and a December 1971 announcement of the "ransom list". Text layers: Part 01 is clean enough to search; Parts 02–07 are heavily garbled OCR and must be read from page images. Access date 2026-12-29.

### S003

**Internet Archive — "D. B. Cooper" (nsia-fbi-files).** <https://archive.org/details/D.B.Cooper> (metadata: <https://archive.org/metadata/D.B.Cooper>). Public Domain Mark 1.0 upload of the FBI file: 124 PDF components with Internet Archive OCR (`*_djvu.txt`, `*_page_numbers.json`, `*_scandata.xml`). Its parts 08–123 match the Vault's Parts 08–123 by exact byte size; its legacy names do not (see Round 01). Accessed 2026-12-29.

### S004

**Derived per-part manifest, this repository.** [`sources/fbi-vault-parts.csv`](sources/fbi-vault-parts.csv): part number, Vault PDF bytes (read from each Vault part page), page count (Vault PDF for Parts 01–07; Internet Archive page-number metadata for Parts 08–123), Vault URL, mirror filenames. Built 2026-12-29 from S001–S003. It is a research aid, not a record.

### S005

**FBI Vault Parts 55, 70 and 97 (working PDF copies).** Downloaded for Round 02 from the Internet Archive components of S003 that match the Vault parts by exact byte size (see [S004](sources/fbi-vault-parts.csv)): Part 55 (`D.B. Cooper Part 55 of 55.pdf`, 13,237,777 bytes, 241 pp.), Part 70 (`D.B. Cooper Part 70 of 70.pdf`, 20,992,271 bytes, 352 pp.), Part 97 (`D.B. Cooper Skyjacking Part 97.pdf`, 18,255,063 bytes, 352 pp.). Read on page images 2026-12-29: Part 55 pp. 158–192 (29 Nov 1971 ransom-list cover letter + printed list pp. 1–34); Part 70 pp. 175 and 182 (18 Mar 1980 Lab report); Part 97 pp. 21 and 100 (4 Nov 1982 letter; 1986 physical inventory). Read on page images 2026-12-30 (Round 03): Part 70 pp. 174, 181 (18 Mar 1980 Laboratory transmittal forms), 193 (25 Feb 1980 transmittal) and 194 (25 Feb 1980 report). Working PDFs and page renders remain in git-ignored `private/`.

### S006

**FBI Vault Parts 43 and 08 (working PDF copies) and additional page reads in Parts 01–06.** Downloaded 2026-12-30 from the Internet Archive components of S003 that match the Vault parts by exact byte size: Part 43 (`D.B. Cooper Part 43 of 43.pdf`, 25,828,384 bytes, 438 pp.), Part 08 (`D.B. Cooper Part 08.pdf`, 10,402,225 bytes, 232 pp.). Read on page images 2026-12-30: Part 43 pp. 139 and 140 (13 Feb 1980 teletype and Airtel), pp. 338–339 (29 Feb 1980 Airtel); Part 08 pp. 36 and 73 (8 Dec 1971 NITEL; 30 Dec 1971 clipping); Part 06 pp. 2, 3, 12 (Nov 1973 *Oregon Journal* clipping mounts and a reproduced list page); Part 01 pp. 7–8; Part 02 p. 8. Pages 36–37 of Part 08 and p. 3 of Part 06 were read in part. Working PDFs, hOCR page indexes and page renders remain in git-ignored `private/`.

### S007

**FBI Vault Parts 43, 44, 66, 67, 70 and 96 (working PDF and per-page text copies), Round 04.** Downloaded/derived on 2026-12-30 from the Internet Archive components of S003 that match the Vault parts by exact byte size (see [S004](sources/fbi-vault-parts.csv)): Part 43 (25,828,384 bytes, 438 pp.), Part 44 (14,135,014 bytes, 316 pp.), Part 66 (19,078,878 bytes, 326 pp.), Part 67 (19,198,162 bytes, 356 pp.), Part 70 (20,992,271 bytes, 352 pp.), Part 96 (`D.B. Cooper Skyjacking Part 96.pdf`, 22,324,127 bytes, 447 pp.). For per-page mapping the mirror `_text.pdf` files for these parts were used (2,235 pages), because the `_hocr_searchtext` page-index offsets did not align with the scanned pages (AI-007). Read on page images 2026-12-30: Part 43 pp. 338–339, 422–425; Part 44 pp. 4–6; Part 66 pp. 323–324; Part 67 pp. 2–4, 48–49; Part 70 pp. 175, 181–182; Part 96 pp. 290, 293, 302–307, 321, 324, 336–339, 342–343; Part 97 pp. 100–104 (from the Part 97 working PDF of S005). Part 96 pp. 302–307 are the six-page 20 February 1980 Portland teletype; Part 96 pp. 336–340 (p. 340 text-layer only) are the February 1980 FD-302s. Working PDFs, per-page text and page renders remain in git-ignored `private/`.
