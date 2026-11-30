# Report skeleton and checklist

## Page order

1. Summary: stable finding; confirmed, not confirmed, exploratory; headline counts; reading route.
2. Design and metrics: data, samples, models, environment, statistics; metric table with direction.
3. Main result: effect plot, levels table, limit box, source pointer.
4. Outcome that matters to the user: confirmatory beside pooled.
5. The other side's outcome (cost, revenue, latency) where one exists.
6. Mechanism: accounting decomposition, then controlled interventions if they exist.
7. Validity of the simulated or measured behaviour: proxies, judges, human labels.
8. Circularity and leakage checks: where the target and the input share a source.
9. Baselines without a model and reference policies.
10. Sweeps (amount of input, length, strength).
11. Defences or mitigations, with what they leave open.
12. Robustness: settings, objectives, environments; run-to-run variation.
13. Experiment index, reconciliation box.
14. Next steps (separate; proposals).

Drop a page that has no result; do not fill it.

## Section template

```
Heading: <finding as a sentence>
Setup line: <sample, model, setting; difference = A − B>
Plot: <interval plot of the paired difference>
Table: <levels without → with; valid count>
Limit: <what this does not support>
Source: <record section or file, page>
```

## Limit statements to check for

| Result shape | Statement that it does not support |
|---|---|
| Interval includes zero | "No effect". It is unconfirmed at this sample size. |
| No significant difference | "Equivalent". Equivalence needs a margin fixed in advance. |
| One arm excludes zero, the other includes it | "The arms differ". Test the contrast on shared units. |
| Accounting decomposition | "This component causes the change". It is not an intervention. |
| Observed acceptance by price | "Price elasticity". Prices were not randomized. |
| Proxy target built from the input data | "The system inferred an unseen preference". Part may be direct lookup. |
| A judge that mostly returns ties | "Preferences are the same". The judge may lack the information to separate them. |
| Reference policy with privileged information | "Upper bound". It is one policy. |
| Estimates from different batches | A trend across them. Cohorts differ. |
| Result on one model or one dataset | A general claim. Scope it. |

## Before sending

- [ ] Every number traced to a result file; a sample recomputed ([research-verification](../../research-verification/SKILL.md)).
- [ ] Sample, model, setting and valid count on every row.
- [ ] Confirmatory and pooled estimates both shown where both exist.
- [ ] Each plot's numbers equal its table's numbers.
- [ ] No line joins different cohorts; no reference policy called a bound.
- [ ] Each section has a limit statement and a source pointer.
- [ ] Missing, failed and no-outcome units counted separately.
- [ ] Terms are the project's own, in one language; no bare internal codes.
- [ ] Subjective estimates (acceptance odds, reviewer guesses) are outside the results pages or labelled.
- [ ] Only aggregate numbers where the data licence requires it.
