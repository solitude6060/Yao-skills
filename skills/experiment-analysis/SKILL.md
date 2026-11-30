---
name: experiment-analysis
description: Use when turning finished experiment results into an analysis report, page or deck for an advisor, team or reviewer — lead finding, confirmed versus exploratory evidence, interval plots, claim limits, source pointers and an experiment index.
argument-hint: "<result files, detailed record or draft report | empty>"
---

# Experiment Analysis and Presentation

A complete record of every run is not an analysis. A reader deciding what to do next needs the most
stable finding first, the evidence tier of each number, what each result cannot support, and where to
check it.

Chinese: [SKILL.zh.md](SKILL.zh.md). Template and checklist: [report skeleton](references/report-skeleton.md).

## When to use

- A batch of experiments is done and the results go to an advisor, a team meeting or a reviewer.
- A results page or report has grown long and readers cannot tell what was found.
- A summary written by someone else, or by another model, is about to be adopted.

Not for: vetting one measurement ([explain-the-number](../explain-the-number/SKILL.md)); independent
re-checks of numbers and claims ([research-verification](../research-verification/SKILL.md)); paper prose,
tables and figures ([paper-writing](../paper-writing/SKILL.md)); the argument of a paper
([paper-argument](../paper-argument/SKILL.md)); planning the next batch
([experiment-planning](../experiment-planning/SKILL.md)).

## 1. Two layers, one source

| Layer | Content | Length |
|---|---|---|
| Detailed record | Every experiment, full tables, settings, revision log | Unbounded |
| Analysis | Findings, evidence tiers, limits, index into the record | 15 to 20 pages or screens |

Both are generated from the same result files. The analysis is never a source of numbers: each section
points to the record section or file it was read from. Name the reader's decision before drafting.

## 2. Summary first

Open with one screen:

1. The most stable finding in one or two sentences, with the sample it holds on.
2. What is confirmed, what was tested and not confirmed, and what is exploratory, as three separate lists.
3. Three or four headline counts (shared sample, confirmation sample, judged pairs).
4. A reading route: topic to page.

State a result that was tested and not confirmed as plainly as a confirmed one.

## 3. Evidence tiers stay apart

| Tier | Definition | Presentation |
|---|---|---|
| Confirmatory | Comparison and sample fixed before the run | Own row or panel, labelled |
| Pooled | Confirmation sample merged with the sample that produced the hypothesis | Own row, labelled as pooled |
| Exploratory | Development batches, pilots, post-hoc splits | Separate section; never merged into the main table |

Show the confirmatory and pooled estimates side by side, never one in place of the other. Every row
carries its sample, model, setting and valid count. Compare settings or models only on the units they
share, and test the difference directly: one arm excluding zero and the other including it is not an
interaction.

## 4. One topic per section

- Heading: the finding as a sentence, including a null ("Independent confirmation did not hold").
- First line: sample, model, setting, what is being differenced.
- Body: one plot of the effect, then a compact table of levels (without → with).
- Limit box: what this result does not support (list in the skeleton).
- Last line: source pointer.

Put the metric table before the first result: name, formula, direction (which sign is an improvement),
unit, and how missing and no-outcome units are counted. Call a proxy a proxy every time it carries a
claim.

## 5. Plots

- Paired differences: interval (forest) plot, one row per sample and setting, a reference line at zero,
  the point estimate printed at the row end.
- Mark "interval includes zero" with a second colour and say so under the plot.
- Levels and shares: paired bars (baseline, treatment). Dose or length sweeps on one cohort: a line with
  intervals.
- Never join estimates from different cohorts, batches or settings with a line.
- Compared rows share an axis; unit and direction of improvement are on the axis or title.
- A figure and its table show the same numbers at the same precision.

## 6. Anchor every effect

- A simple baseline that needs no model (a median, a rule) and a reference policy with privileged
  information. A reference policy is one policy, not an upper bound.
- The intermediate measure (what the system inferred) beside the outcome (what changed for the user). If
  the first moves and the second does not, that gap is a finding; report it as one.
- Run-to-run variation of the same setting, to size the effect against.

## 7. Index and reconciliation

- Experiment index: every experiment, model, number of runs, record section; say which reuse a cohort.
- A "to reconcile" box: stale directories beside completed ones, counts that differ between sources,
  unfinished annotation, cause not determined where it is not.
- Next steps: a separate table (work, minimum evidence, offline or new runs), marked as proposals.

## 8. Adopting an outside summary

Check every number against the result files before reuse; a digest can mislabel samples. Keep its
structure if it reads better, keep your numbers, and record the mismatches.

## Signs you skipped this

- Headings name topics ("Buyer memory") instead of findings.
- A pooled estimate appears without the confirmatory one beside it.
- A section has no statement of what it cannot support, or no source pointer.
