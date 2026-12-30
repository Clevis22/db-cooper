# Evidence register

This register is the spine of the project. Every round starts from an item here (an **E-number**) — a document, a physical item, a statement, an image or a technical record — and works outward: what it is, what the record says about it, who handled it, and where accounts disagree. **No round starts from a named suspect.** Suspects only enter where a record names them.

**Status key**

- `to locate` — not found in the released OCR index yet.
- `index hit (OCR)` — the term occurs in the Internet Archive OCR for the part(s) listed; **not read on the page image**.
- `read` — checked against the page image (or a verified transcription); locator given.
- `reported` — known only from secondary accounts; the primary record to look for is named.

The OCR columns are **search aids, not findings**: counts include OCR noise and unrelated uses of the word. Part numbers are Vault parts; the OCR for Parts 01–07 is the Vault PDF text layer (poor), the rest is Internet Archive OCR (see [Round 01](research/01-corpus-map.md)).

| ID | Evidence | Type | What we have so far | Status | Next check |
|---|---|---|---|---|---|
| E01 | The extortion note handed to a flight attendant | documentary | Part 01 clipping (OCR) quotes: "I have a bomb in this briefcase. I am hijacking this plane." OCR hits: "have a bomb" 49 in 32 parts (top 25, 53, 110); "bomb in my" 14 in 11 parts. | index hit (OCR) | Find the note itself (transcript or photograph) and its file number; verify wording from the image. |
| E02 | The ransom money: $200,000 in $20 bills (10,000 notes) and the FBI "ransom list" | physical / documentary | Dec 1971 release in Parts 01, 02, 08: "RANSOM LIST, THIRTY FOUR PAGES IN LENGTH". Part 06 clipping: "complete list of serial numbers of 10,000 $20 bills", 34 pages. OCR hits: "ransom list"/"serial number(s)" 1,197 in 102 parts (top 70, 53, 54, 75, 63, 64, 10, 37). | index hit (OCR) / text layer read | Locate the list pages and a legible series; check where the published list and the serials actually paid are documented. |
| E03 | The $5,800 recovered at Tena Bar, Vancouver, Washington (1980) | physical | Part 01 clipping (OCR): "rotting packets containing $5,800 in $20 bills, the only money recovered from the skyjacking". OCR hits: "Tena Bar" 68 in 16 parts (top 43, 65, 44, 67, 69, 63, 70, 73); "Ingram" 680 in 22 parts (top 63, 123, 70, 65, 44, 43). | index hit (OCR) | Read the 1980 reports and the find's record (Part 43 etc.) on the page images: where, how many notes, who handled them. |
| E04 | The parachutes (back packs / chest packs; a training "dummy") | physical | OCR hits: "parachute" 6,586 in 121 parts (top 64, 53, 54, 110, 70, 63, 43, 66); "dummy" 83 in 30 parts (top 18, 75, 71, 77, 5, 11, 54); "shroud" 165 in 56 parts (top 64, 50, 53). | index hit (OCR) | Establish from the record exactly how many chutes were supplied, of which types, and which one he took. |
| E05 | Cigarette butts from the aircraft | physical | OCR hits: "cigarette butt(s)" 51 in 26 parts (top 66, 110, 16, 41, 60, 112, 95, 52). Separate DNA keyword hits concentrate in Parts 52, 66 and 77. | index hit (OCR) | Read what was collected, where, and what the lab reports (if any) say. |
| E06 | Tie clip / tie clasp | physical | OCR hits: "tie clip/clasp/pin/bar" 134 in 29 parts (top 110, 66, 94, 25, 26, 27, 34, 42). | index hit (OCR) | Read the item's record and any lab report; separate the object from later reporting about it. |
| E07 | The aircraft's record: crew account, position reports, radar track, airstair | technical / documentary | "airstair" 257 in 50 parts (top 71, 110, 53, 65, 66, 43); "radar" 167 in 53 parts (top 110, 115, 65, 66, 123, 36, 93, 24). Part 04 (11/27/71) refers to "lights on the plane going off, from 8:00 to 8:15 PM". | index hit (OCR) | Pin the flight timeline and jump window from the cockpit/radar record; note the time standard (local vs Z). |
| E08 | Ticket / boarding record | documentary | "boarding pass" OCR hits in Parts 34, 46, 59, 117. | index hit (OCR) | Locate the ticket/boarding record and what it shows. |
| E09 | Composite sketches | image | "sketch"/"composite" 6,107 in 120 parts (top 69, 11, 5, 27, 28, 30, 75) — noisy keyword. | index hit (OCR) | Identify each sketch, its date and who described it. |
| E10 | Fingerprint / latent-print work | physical / forensic | "fingerprint" 2,764 in 116 parts (top 45, 66, 101, 44, 92, 116, 117, 47). | index hit (OCR) | Read Part 45 and related reports; note whose prints were identified and on what surface. |
| E11 | Crew and witness statements | testimony | Names: "Florence/Schaffner/Mucklow" 248 in 40 parts (top 50, 53, 51, 54, 63, 112). | index hit (OCR) | Index who was interviewed, when, and where statements conflict. |
| E12 | The 1972 fraud prosecution over copied serial numbers (Lewis & Murphy) | documentary | Part 01 and Part 04: criminal information naming "JOHN LEWIS and DONALD SYLVESTER MURPHY"; "William John Lewis, also known as Jack Lewis"; scheme to copy $20 bills from the ransom-list serials, victim Karl Fleming of *Newsweek*. | text layer read (OCR) | Verify on page images; note how the published list was used and by whom. |
| E13 | Release and withholding records (FOIA litigation) | documentary | Part 123 OCR: FOI/PA deletion sheet citing "FOI/PA# 1:16-cv-01790-03" (26 deleted pages). | index hit (OCR) | Read the deletion sheets; note what is withheld and under which exemptions. |

New evidence items get a new `E` number in the round that introduces them. When an item's status changes, update the row in the same PR.
