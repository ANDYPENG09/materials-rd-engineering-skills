---
name: materials-batch-evidence
description: Evaluate batch-to-batch repeatability, lot consistency or materials QC evidence against pre-agreed rules. Separate independent syntheses from aliquots, specimens and technical repeats, flag missing QC and choose the next confirmation. 批次稳定性、制备重复性、样品追溯与放行证据审查。For physical batches, not shelf-life modeling.
---

# How many independent batches support the decision?

State the claim first. A measured specimen, a sampled lot, comparability across runs and long-run process capability require different evidence. Work from supplied records and return a recommendation in the user's language. Do not alter QC records, release material, contact anyone or certify compliance.

## Freeze the evaluation basis

Identify the user's approved rule and revision in effect before testing. Capture response, unit and basis, method/version, sampling plan, statistic and its level, limits including endpoints, uncertainty or guard band, missing-data handling, retest rules and required independent runs. Keep product specifications distinct from statistical control limits. Without an applicable prior rule, summarize descriptively and offer a prospective plan. Never tune cutoffs to the observed results.

## Build a lineage ledger

- Trace starting lots and process history → independently prepared physical batch or defined production interval → sampled portion (aliquot) and location/time → prepared specimen → repeat reading. Preserve source rows, duplicates, failed tests and exclusions with reasons. Unknown parents stay unresolved. Check splits, pooling, rework and common feeds.
- Count independent units at the step whose repeatability is claimed. Split finishing runs may test finishing while sharing one synthesis. Repeated readings estimate short-term measurement variation. Multiple positions may reveal within-batch variation. Neither increases the synthesis count. Consecutive line intervals can be correlated.
- Reconcile identity, storage, conditioning, operator/day, calibration, reference or blank results, instrument range, precision, bias, detection limits and method suitability. Check the measurement system at the decision scale. A passed reference alone cannot demonstrate method equivalence. Stratify changed methods until supported by paired bridge evidence. Missing QC is unknown. A censored value is a bound, never an automatic zero.

## Evaluate without manufacturing replication

1. Preserve observed and eligible counts at every level. Flag an observed excursion even when QC prevents a verdict. Keep exclusions and unresolved lots visible. Never silently replace a failed result with a retest.
2. Apply the specified aggregation to each eligible unit, showing arithmetic and units. Respect every-specimen rules. Avoid weighting batches by number of reads. Separate within-specimen scatter, between-specimen spread and variation across independent batches. Report ranges or sample SD with level, denominator and units where estimable. A single independent unit has no estimable between-unit SD.
3. Compare uncertainty with margin using the agreed rule. Repeatability SD alone does not cover calibration, preparation, sampling or shared bias. Report confounding and missing components. If results straddle a limit and no decision rule resolves it, mark unresolved.
4. Avoid capability indices or stability claims from small, dependent, drifting, mixed or unvalidated series. Capability needs time-ordered evidence of control, adequate independent coverage, appropriate distribution and variance model, suitable measurement and agreed specifications. Lot conformance alone cannot supply this.

## Return an evidence decision

Show the rule and lineage ledger, independent count and eligible subset, per-lot results (meets, misses, indeterminate or descriptive only) with reasons, and the separate cross-batch conclusion. End with one action that can change the decision. Distinguish recovering a QC record, a permitted remeasurement and a new independent batch. State what each could establish and who must authorize disposition.

See [the coating thickness case](references/example.md) for nested readings, a missed limit and a missing check.
