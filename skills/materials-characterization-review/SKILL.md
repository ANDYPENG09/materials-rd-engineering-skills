---
name: materials-characterization-review
description: Reconcile conflicting materials characterization reports such as XRD vs TEM size, XPS vs ICP composition, or BET vs functional performance. Trace specimen identity, method scope, units and model assumptions to bound a claim and select a check. 材料多方法表征互证，判断不同样品、尺度和口径能否直接比较。
---

# What do the measurements actually support?

Start with one disputed statement in the user's language. Work from supplied reports. Do not fetch data, operate instruments or invent raw traces. This review interprets evidence. A request solely for a literature search, a fitted diffraction pattern or a lot verdict has a different deliverable.

## Reconstruct the evidence

Create one row per observation, including conflicting and excluded results. Use only relevant columns.

| Source and specimen | Physical scope | Observation | Inference chain | Confidence limits |
| --- | --- | --- | --- | --- |
| Record/page, parent, aliquot, preparation, state and time | Method/version, region or depth, selection and weighting | Signal or reported value, unit and denominator | Calibration, fit, corrections, derived quantity and assumptions | Sampling coverage, QC, uncertainty, missing details |

- Assign each pair a relationship. Same specimen requires compatible region, order and unchanged state. Split portions from one batch are matched only to that extent. Different lots or processing histories require an explicit bridge. Unknown identity stays unlinked. Check drying, grinding, coating, substrate, dispersion, exposure and pre/post-test changes.
- Preserve original units and bases. Show conversions and inputs. Distinguish raw measurement, processed estimate, model-dependent interpretation and causal hypothesis. A published or user-reported number is still a reported number if the underlying trace is unavailable.
- Ask whether both values estimate the same quantity on comparable populations. Check calibration, resolution, detection limits, sampling bias and uncertainty including shared errors. Results derived from the same input may agree by construction. If comparable, give the difference and uncertainty basis where available. Never average incompatible results or infer equivalence from overlapping intervals alone.

## Common comparisons

| Pair | Physical question and checks |
| --- | --- |
| XRD line breadth / TEM | XRD can estimate a coherent scattering length for a reflection. Check instrument broadening, strain, shape model, direction and phase overlap. TEM samples projected features. Distinguish lattice-resolved crystallites, outlined particles and aggregates. Check field selection, counts, segmentation and weighting. Several domains may fit a particle. A ratio of means gives no domain count. |
| XPS / ICP | XPS samples a surface-sensitive region. Check contamination, charging, sensitivity corrections, fitted components and which elements are included. ICP quantifies elements recovered in the analysed solution. Check digestion recovery, blank, dilution and dry mass. Align atomic vs mass basis and element set before comparing. A difference alone cannot establish a shell, gradient or oxidation state. |
| BET / functional test | BET area is derived from adsorption data. Check sorbate, pretreatment, sample mass, fit interval, consistency and pore accessibility. A wetted interface or electrochemical site population may differ. Check active loading, area basis, transport, binder, protocol and actual performance. A higher fitted area cannot establish higher activity. |

## Return a claim audit

For each claim select **supported within scope**, **compatible but different quantities**, **unresolved conflict** or **insufficient linkage**. State what could still be true, what is ruled out and what cannot be compared. Distinguish artifact checks from evidence for a mechanism. Choose the smallest check with different predictions and name the result that would change the verdict. Keep model and literature explanations conditional pending physical validation.

See [the two powder reports](references/example.md) for an example with a second, genuine conflict.
