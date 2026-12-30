# Beyond Recovery Time: Designing for the Return to Trust

What would have to be true before you let someone rely on a recovered service? Agree the conditions before the rehearsal, then ask another shift to demonstrate them.

## Downloads

| File | When to use it |
| --- | --- |
| [Recovery Verification Workbook](https://raw.githubusercontent.com/alowo-eshin/security-architecture-resources/main/beyond-recovery-time/Recovery-Verification-Workbook.xlsx) · Excel | Compare two illustrative exercises, then use the last column for your own service. |
| [Blank workbook](https://raw.githubusercontent.com/alowo-eshin/security-architecture-resources/main/beyond-recovery-time/Recovery-Verification-Blank.xlsx) · Excel | Record a first run and compare it with a rehearsal after one improvement. |
| [One-page decision record](https://raw.githubusercontent.com/alowo-eshin/security-architecture-resources/main/beyond-recovery-time/Recovery-Decision-Record.pdf) · Fillable PDF | Hand over a decision whilst evidence is still outstanding. |
| [Completed decision record](https://raw.githubusercontent.com/alowo-eshin/security-architecture-resources/main/beyond-recovery-time/Recovery-Decision-Example.pdf) · PDF | Compare your decision with the fictional retailer’s at 10:15 and its review at 10:45. |

Download the files and save your working copies privately. Use fictional data for a tabletop exercise. Record a reference to any supporting evidence and keep the evidence in its approved location.

## Run the exercise

Give one person the role of service owner and another the role of the colleague taking over at 10:20. Keep the completed example for the debrief.

1. **Service.** Choose one transaction. Who depends on it, and what could go wrong if the service returned an incorrect result?
2. **Criteria.** Agree what must be true before work can resume. Specify any narrower activity that could safely proceed earlier.
3. **Evidence.** Give the team a working application and a successful recovery report. Withhold one independent source. Ask how they know whether the report covers every affected transaction.
4. **Decision.** Complete the blank record using only what the team knows now. Ask the next shift to demonstrate how they would enforce a restriction. If the evidence is still missing at review, who can extend the decision and for how long?
5. **Exercise.** Record the effect on customers and the time taken to verify the outcome. Improve one source of evidence and repeat the exercise with another shift.

### A complication for the facilitator

The retailer and payment provider each show 999 entries. Their totals agree to the cent. Give the team this four-entry extract from each side. Ask them to identify the discrepancy before opening the completed record.

| Provider reference | Provider amount (USD) | Restored reference | Restored amount (USD) |
| --- | ---: | --- | ---: |
| P-0713 | $125 | P-0713 | $125 |
| P-0714 | $75 | P-0715 | $75 |
| P-0715 | $75 | P-0715 | $75 |
| P-0716 | $225 | P-0716 | $225 |
| **Total** | **$500** | **Total** | **$500** |

<details>
<summary>Debrief</summary>

P-0714 is missing from the restored records. P-0715 appears twice. Before releasing a batch, reconcile the occurrences and amounts for each reference in both directions. Use the same settlement window and status rules. Correct discrepancies and repeat the check independently.

</details>

## Read the timings

In the **Exercise** sheet, use full dates and times in one time zone. Row 10 records the first reliable signal. Row 11 records the specified restart or resumption. Only enter the verification time, independent evidence reference and **Yes** in rows 12–14 once the agreed outcome has been established. Keep the same evidence reference on **Evidence** and **Decision**.

| Illustrative exercise | Signal to restart or resumption | Signal to verification | Interval between the two milestones |
| --- | ---: | ---: | ---: |
| Inventory lookup | 3 min | 17 min | 14 min |
| Payment reconciliation | 75 min | 105 min | 30 min |

The inventory process ran whilst the data was being repaired. Dependent use remained on hold. The retailer permitted backlog preparation under restrictions. If work stopped and restarted, record each period of actual use separately. The elapsed interval alone cannot tell you how long customers were exposed.

These are fictional exercises. The timings illustrate how to measure a specified outcome. They are not recovery targets.

## Diagrams

Open a diagram to view it or download its editable SVG file.

- [Matching payment totals and a missing reference](diagrams/02-balance.svg)
- [How to compare protected records with independent evidence](diagrams/05-architecture.svg)
- [Reassessing the recovery baseline](diagrams/06-baseline.svg)
- [The retailer’s recovery timeline](diagrams/08-retailer-timeline.svg)
- [The decision at 10:15](diagrams/09-decision.svg)
