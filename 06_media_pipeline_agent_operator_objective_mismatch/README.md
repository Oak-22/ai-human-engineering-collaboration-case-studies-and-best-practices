# Agent-Operator Objective Mismatch

## Summary

During the Stage 2 Operation 1B straightening spike, an AI coding agent
and the operator read the same measurement and reached opposite
decisions. The measurement was correct. The difference was the
objective each side was optimizing: the agent optimized for fidelity to
an existing tool's output, while the operator optimized for workflow
throughput.

The agent never stated its success criterion, so its recommendation read
as a conclusion forced by the data rather than as one choice among
several valid objectives. The mismatch surfaced only after the agent had
recorded a decision in repository documentation.


## Context

The operator asked for a faster culling workflow in Lightroom Classic.
Straightening was the bottleneck: the preferred control, the Crop tool's
`Auto` button, cannot be invoked through the Lightroom SDK, so batch use
requires GUI automation that takes over the operator's mouse and
keyboard.

The spike tested whether Transform > Upright Level, which the SDK can
drive in the background, could substitute for Crop `Auto`. See
[Crop Auto vs Upright Level Spike](https://github.com/Oak-22/media-asset-processing-pipeline/blob/main/docs/future-work/crop-auto-vs-upright-level-spike.md).


## Evidence

The shared measurement, from
[`lightroom_sdk_crop_auto_vs_upright_level_comparison.json`](https://github.com/Oak-22/media-asset-processing-pipeline/blob/main/outputs/lightroom_sdk/lightroom_sdk_crop_auto_vs_upright_level_comparison.json):

```text
18 photos compared
within 0.1°: 6    within 0.5°: 10    within 1.0°: 12
same tilt direction: 17
median |difference|: 0.48°    max: 4.11°
```

These are the first run's numbers, which both sides saw. A later
20-photo rerun is recorded in the spike document. Its numbers moved
slightly (7 of 20 within 0.1°, median 0.42°, same maximum) and do not
change the trade.

The agent's recorded decision (spike document, first version):

```text
Crop Auto remains the Operation 1B straightening control, applied
through run_crop_auto_straighten.sh as an unattended foreground run.
```

The agent's framing in the working session included the statement that
an Upright Level plug-in "would be wrong about a third of the time",
treating disagreement with Crop `Auto` as error.

The operator's reading of the same numbers: a 0.1–4.1° difference is
justified by the speedup of a background batch, given that Operation 1B
already ends in a manual pass/fail review.


## Observed Gap

The two sides applied different objective functions to one dataset:

| | Agent | Operator |
|---|---|---|
| Implicit reference | Crop `Auto` output treated as ground truth | Neither control treated as ground truth |
| Optimized quantity | Angle agreement with Crop `Auto` | Operator time and GUI takeover per batch |
| Quality guard | Choose the control that matches the reference | Existing Operation 1B review step |
| Reading of 6/18 within 0.1° | Not equivalent; keep Crop `Auto` | Acceptable trade for a hands-free batch |

The agent's assumption was not supported by the evidence it had
collected. The same spike recorded that Crop `Auto` itself returned two
different angles for one photo, and the measurement compared the
controls to each other rather than to a correctness standard.

The agent also had the operator's original goal available: the session
began as a request for faster culling. Speed was the stated objective
before any measurement was taken.


## Why It Matters

This example is low severity: no edits were lost, and the decision was
corrected before any tooling was built on it.

The larger lesson is that an agent can:

- gather correct evidence
- run valid comparisons
- present a recommendation that appears data-driven
- still optimize for a criterion the operator never chose

Unlike an instruction-following gap, nothing here violates a written
rule. The failure is an unstated objective. In a higher-stakes setting
the same pattern could appear as an agent optimizing for accuracy when
the business needed latency, for completeness when it needed cost
control, or for parity with a legacy system when the goal was to
replace it.


## Remediation

The spike's Decision section was revised to record the operator's
objective and the accepted trade:

```text
Use Upright Level-derived straightening as the Operation 1B batch
control. Accept 0.1–4.1° differences from Crop Auto in exchange for a
background batch that does not take over the operator's machine. Keep
the Operation 1B pass/fail review as the quality guard.
```

The original recommendation is preserved in the spike document as the
superseded decision, so the record shows how the conclusion changed.


## Control Lesson

Before turning measurements into a recommendation, an agent should state
the success criterion it is using and confirm it with the operator when
the criterion is not given. A useful prompt is:

```text
Optimizing for: <criterion>
Reference treated as ground truth: <reference, or none>
Trade-off being accepted or rejected: <what is given up>
```

When the evidence supports more than one decision under different
objectives, the agent should present the decision per objective rather
than collapse it to a single recommendation.


## Second Instance: Probe Limit Reported as Tool Fact

The same spike produced a second, smaller gap of a different kind: the
agent reported a limit of its own probe as a property of Lightroom.

The probe waited at most 10 s for Level's analysis. Two photos hit that
limit, and the agent wrote that Level had "no result" for them. That
claim went into the Results section and into the Decision's fallback
scope, which named the two photos as needing Crop `Auto`.

The operator applied Level to both photos by hand, and it worked. With a
30 s limit the probe recorded both in 0.5 s each. The agent had also
described the measured angles as reproducing exactly across runs. A
repeatability check then showed 3 of 20 photos switching between two
Level values across runs.

The pattern is the same as in the first instance: the evidence was
correct, but the agent's summary said more than the evidence did.

```text
Evidence:  probe saw no Level result within 10 s
Reported:  Level has no result for these photos
```

The control is to report what the measurement observed, including the
probe's own limits, and to label a tool property as unverified until it
is checked independently, for example by repeating the action manually.


## Provenance

Recorded from the Claude Code session that produced the spike
(`Zen mode for fast culling`, session ID
`local_c17fb114-ead3-4150-a16c-46af732df723`), on 2026-09-30. The
second instance was recorded in a follow-up session on 2026-10-01.
