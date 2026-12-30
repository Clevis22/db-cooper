# AI error register

No prospective rounds have been scored yet. An empty log is not evidence of perfect accuracy.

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
