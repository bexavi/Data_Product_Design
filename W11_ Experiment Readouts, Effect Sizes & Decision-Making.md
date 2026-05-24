# Experiment Readouts, Effect Sizes & Decision-Making

Module 11  
Professor Simone Tarantino  
Fall 2025 Semester

## From Hypothesis → Readout

Hypothesis → Design → Primary Metric + Guardrails → Run → Readout → Decision

## Anatomy of a Readout

- Hypothesis & Success Threshold
- Traffic/Audience & Duration (any holdouts)
- Metrics: Primary + Inputs + Guardrails
- Results: Effect size + Confidence interval; chart
- Segmentation (key slices)
- Risks, Limits, Data quality notes
- Decision: ship / iterate / kill & next steps

## Effect Size & Confidence Without Jargon

- Report absolute and relative lift, such as `+2.3pp` or `+4.8%`.
- Add 95% confidence interval, such as `[+1.1pp, +3.6pp]`, to show the plausible range.
- Ask: Is the lower bound still worth shipping?

## Segmentation: Where It Worked / Didn’t

- Segment examples: new vs returning; mobile vs desktop; low vs high intent; geography; time of day.
- Beware multiple comparisons. Pre-register a small set.

## Common Pitfalls & How to Avoid

- Peeking early / stopping late → pre-set window.
- Metric mismatch → align to NSM inputs.
- Over-segmenting → limit slices; replicate.
- Declaring victory on vanity metrics → ensure downstream effects through guardrails.

## Mini Case Snippets

Quick hits:

- Netflix thumbnail variants: `+0.8pp` CTR `[95% CI +0.4, +1.2]`; no bounce change → Ship.
- Uber Eats ETA wording: `+2.9pp` checkout `[CI +1.2, +4.6]`; cancellations stable → Ship & Expand.
- Notion template preselect: `+11pp` activation `[CI +6, +16]`; week-2 retention `−1.1pp` → Iterate guardrail.

## Decision Framework

- Ship: clear, meaningful lift; guardrails stable.
- Iterate: promising signal; refine copy/placement; target a segment.
- Expand: strong and repeatable; scale surfaces.
- Kill: no effect or harms guardrails; document & learn.

## Presentations & Assignment

- 2 group presentations: 12–15 minutes including Q&A.
- Assignment: Readout, 2–3 pages; Decision Brief, 1 page; Segmentation appendix.

## Q&A

Any questions? Ask away!
