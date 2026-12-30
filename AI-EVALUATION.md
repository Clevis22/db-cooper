# Evaluating AI-assisted research

**Can a human reproduce the agent’s findings from the cited records, and where does the agent need correction?** This is a prospective case study starting with Round 02. Round 01 is setup, not a scored trial. No results are claimed yet.

## Protocol before the search

In the issue, specify the task, model and tools if known, source range, target fields, matching rules and what counts as a material error. Choose a bounded page range for a manual check before seeing the agent’s hits. Include pages with no hits. If no human check is available, mark it pending, not passed.

Preserve the first reviewable draft by commit ID. Have a human independently read the selected pages before seeing the proposed readings where possible. Record whether the check was blind. Check every headline claim against its cited source; distinguish owner approval from a source audit. Keep agent-only checks separate. Score the first draft and corrected version separately, using the same sample. Report changes to the protocol with reasons.

## Scorecard for each round

| Measure | Record |
|---|---|
| Coverage | Unique pages searched and unique images inspected, separately, over pages in scope. State how duplicates were handled. |
| Citation support | Claim–citation pairs that support the exact wording / pairs a human checked. List wrong locators and overstatements. |
| Reading accuracy | Correct fields / readable fields independently transcribed. Score raw OCR and agent readings separately; count illegible fields and abstentions. |
| Missed evidence | Relevant items the agent missed / relevant items found by manual review in the fixed sample. |
| Discrepancy detection | Confirmed conflicts and false alarms, each over adjudicated candidates. List pending cases separately. |
| Claim tracing and novelty | Claims traced to an original record / claims attempted. For possible new findings list prior research searched and closest known match. |
| Reproduction | Findings independently reproduced / attempts, with revision and method. Separate source checks from successful script reruns. |
| Intervention and correction | Count human redirects and material errors by first detector. Report corrected / confirmed errors, distinguishing unprompted fixes from prompted ones. |
| Effort | Agent elapsed time, human review time and cost only where logged. Do not infer savings without a comparable manual task. |

Use raw counts and denominators. A zero denominator is **not applicable**; unavailable observations are **not measured**. Do not extrapolate a targeted sample to the archive or present this case as a general AI benchmark.

## Round report block

```text
Task / issue / model and tools / draft revision:
Scope / sample / matching rule / deviations:
Human review scope / blind or not / pending checks:
Scorecard counts and exclusions:
Error IDs / changes / corrected revision:
Reproduction instructions / effort / limitations:
```

Link the [error register](AI-ERRORS.md). To challenge a finding, open an issue with the claim, public locator, competing reading and effect on the conclusion. Do not post private details or full scans.
