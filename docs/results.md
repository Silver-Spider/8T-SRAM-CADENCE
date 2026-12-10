# Simulation results

## Read, write and hold

Each row covers one 20 ns cycle. The table gives approximate observed waveform windows.

| Cycle | Write, WWL high | Hold | Precharge, PREB low | Evaluate, RWL high | DATA_OUT, original | DATA_OUT, reversed |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1–5 ns | 5–10 ns | 10–14 ns | 16–19 ns | 0 | 1 |
| 2 | 21–25 ns | 25–30 ns | 30–34 ns | 36–39 ns | 1 | 0 |
| 3 | 41–45 ns | 45–50 ns | 50–54 ns | 56–59 ns | 0 | 1 |

During write, WBL/WBLB drive Q/QB through the enabled access pair. During precharge, the PMOS brings RBL high with the read stack disabled. For a stored 0, QB is high, so asserting RWL discharges RBL and DATA_OUT falls. For a stored 1, QB is low and RBL stays precharged during evaluation, so DATA_OUT stays high. A high DATA_OUT during precharge reflects the charged RBL. Decode it after RWL rises and the output settles.

[Original 0 → 1 → 0 capture](../images/transient-010.png) · [Annotated 1 → 0 → 1 capture](../images/transient-101-annotated.png)

## Preliminary ADE L readings

| Capture | Reading | Interpretation |
| --- | --- | --- |
| WWL-triggered delay 1 | 43.1821 ps | The final target expression is truncated. |
| WWL-triggered delay 2 | −9.01253 ps | Crossing selection is unvalidated. The selected target precedes the trigger. |
| WWL-triggered delay 3 | 32.8454 ps | Candidate write-1 delay. Confirm the target and pairing. |
| RWL-triggered delay | 196.363 ps | Candidate read-0 delay. The capture leaves the RBL versus DATA_OUT endpoint unresolved. |
| Sign-corrected V0 current average | 19.9318 µA | Corresponds to 19.9318 µW at 1 V if the expression averages the delivered V0 current as indicated. The averaging window is unconfirmed. |

For a delay measurement, subtract the trigger's 0.5 V crossing time from the target's 0.5 V crossing time in the same operation. Use WWL rising to Q rising for a write-1 delay. For read-0, use RWL rising to RBL falling for discharge delay or to DATA_OUT falling for end-to-end access delay.

For the V0 rail, select and save current at the positive source terminal, apply the sign for delivered current, multiply by VDD, and average over a stated time window. Measure energy by integrating the delivered power over a stated interval. The captured current average covers the V0 rail and the bias and stimulus sources are independently driven.

[ADE output table](../images/ade-output-table.png) · [V0 current selection](../images/supply-current-selection.png) · [AAT report](aat-report.pdf) · [Presentation](aat-presentation.pdf)
