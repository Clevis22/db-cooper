# Case file — Northwest Orient Airlines Flight 305, 24 November 1971

## Method

This file works **from evidence outward**. Every round starts from an item of evidence ([EVIDENCE.md](EVIDENCE.md): a document, a physical item, a statement, an image or a technical record) and asks what the record says about it, what was done to or with it, and where accounts conflict. **No round starts from a named suspect**; persons appear only where a record names them, and then only as "named in the record". Every statement is labelled:

- **Documented in file** — read from the released record (locator given; image-verified unless marked OCR).
- **Reported** — stated in secondary accounts or an official summary, not yet checked against a primary document.
- **Inference** — our reading, labelled as such.
- **Not supported by any record we have read** — speculation; kept out of the claim ledger.

Discrepancies found between two sources are logged with `DC` numbers and both locators; an entry stays open until both sides have been read.

## What this case is

A man using the name **Dan Cooper** (soon widely called **D. B. Cooper**) hijacked Northwest Orient Airlines Flight 305 after it left Portland, Oregon, on 24 November 1971. He claimed to have a bomb, released the passengers at Seattle-Tacoma International Airport in exchange for ransom money and parachutes, then had the aircraft fly toward Mexico with a refuelling stop planned at Reno, Nevada. He is believed to have parachuted from the aircraft somewhere over southwestern Washington. He was never identified or located; the case remains one of the FBI's best-known unsolved investigations.

## The public record

- **FBI Vault, "D. B. Cooper"**: 123 PDF parts, 2,608,545,957 bytes, 44,755 page images (Parts 01–07 = 161 pp; Parts 08–123 = 44,594 pp). See [Round 01](research/01-corpus-map.md), [S001](SOURCES.md#s001), [S002](SOURCES.md#s002), and the per-part manifest [sources/fbi-vault-parts.csv](sources/fbi-vault-parts.csv).
- **Internet Archive mirror** (`D.B.Cooper`, Public Domain Mark): OCR text and PDFs for most parts, with early filenames that do not match the Vault's numbering. See [S003](SOURCES.md#s003).
- **Evidence register:** [EVIDENCE.md](EVIDENCE.md) — E01–E13 with type, status and candidate locators.

## Claim ledger

Items **documented in file** so far (all OCR/text-layer readings; none page-image verified yet — see Round 01):

| # | Claim | Evidence / locator | Status |
|---|---|---|---|
| C01 | The release's cover sheet reads "UNKNOWN SUBJECT; HIJACKING OF NORTHWEST AIRLINES FLIGHT 305 PORTLAND, OREGON 11/24/71". | Part 01, opening FOI/PA cover sheet ([S002](SOURCES.md#s002)); FBI Vault summary text ([S001](SOURCES.md#s001)) | documented in file (cover sheet); reported (FBI summary) |
| C02 | The Bureau prepared and distributed a "ransom list" of serial numbers of the $20 bills paid to the hijacker, thirty-four pages in length. | Part 01 and 02 announcements and a Part 06 clipping (OCR): "RANSOM LIST, THIRTY FOUR PAGES IN LENGTH"; "complete list of serial numbers of 10,000 $20 bills". Registered as [E02](EVIDENCE.md#e02). | documented in file (OCR; page images pending) |
| C03 | A 1972 criminal information charged William John "Jack" Lewis and Donald Sylvester Murphy over a scheme to copy $20 bills carrying serial numbers from the ransom list, to defraud Karl Fleming of *Newsweek*. | Part 01 and Part 04 (OCR). Registered as [E12](EVIDENCE.md#e12). | documented in file (OCR; page images pending) |
| C04 | A newspaper clipping in the file reports "$5,800 in $20 bills, the only money recovered from the skyjacking". | Part 01 clipping (OCR). Registered as [E03](EVIDENCE.md#e03). | documented in file (OCR; page images pending) |

**Reported only** (not yet checked against a primary record): the aircraft type and routing; the $200,000 ransom figure as paid; passengers released at Seattle-Tacoma; the number and types of parachutes supplied; the drop zone; the failure to identify the hijacker.

## Discrepancy register

| ID | Conflict | Side A | Side B | Status |
|---|---|---|---|---|
| — | No verified two-source conflict recorded yet. | — | — | open |

**Candidates to test** (not yet conflicts — neither side read on an image):

| Candidate | One statement | Other statement | Check |
|---|---|---|---|
| DC-c1 · Jump time | Part 04 (11/27/71 teletype, OCR) refers to "lights on the plane going off, from 8:00 to 8:15 PM" | The exact jump time(s) stated in the cockpit/crew record and later reports | Read [E07](EVIDENCE.md#e07) timeline; compare times and time zones |
| DC-c2 · Parachutes | Number and types of chutes supplied per Parts 10/11/53/64 (OCR) | Which chute the hijacker is said to have taken; the "dummy" chute's status per Parts 18/71/75 | Read [E04](EVIDENCE.md#e04) rows on images |
| DC-c3 · Ransom-list page count | Part 01/02/08 announcement: 34 pages | Part 06 clipping: 34 pages; Part 50 letter: "34 pages" | All currently agree — verify on images; close as agreed if so |

## What the file does **not** establish (so far)

- No identification of the hijacker from public records.
- No verified provenance for any particular suspect name (and none is a starting point for a round).
- No verified description of the physical evidence yet — E-rows are OCR index hits until read on images.
