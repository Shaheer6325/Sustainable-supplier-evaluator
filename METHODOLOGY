# Methodology and Limitations

Sustainable Clothing Supplier Evaluator, version 2. Last updated 3 December 2026.

This document states exactly what the tool measures, what it assumes, and what it cannot tell you. The same content is held on the `Methodology` tab of the spreadsheet.

---

## 1. Purpose and boundaries

**What this tool is.** A comparison aid for a small independent clothing business choosing between a shortlist of potential suppliers. It scores environmental intensity and cost, and displays what independent certification each supplier holds.

**What this tool is not.** It is not a verified sustainability assessment, a certified carbon footprint, a Product Carbon Footprint, a life cycle assessment, a supplier audit, or a check of compliance with any regulation or reporting standard. It should not be described in those terms.

**Scope boundary.** Only the figures a supplier reports for its own operations, as entered. There is no upstream (raw material) or downstream (use and end of life) accounting. No organisational boundary has been established, no emission factors have been applied, and no scope has been defined in GHG Protocol terms. These figures are not Scope 1, 2 or 3 inventories.

---

## 2. Data sources and their status

| Source | Status | Notes |
|---|---|---|
| The five demo suppliers | **Illustrative, not real** | Invented for demonstration. No real supplier was measured, contacted or assessed. Rankings produced from this data say nothing about any real company |
| Annual units supplied | **Illustrative assumption** | Set inversely to unit price, reflecting the usual relationship between price point and order volume. Used only to convert annual totals into per-unit intensity |
| Kaggle dataset | **Not used for scoring** | Retained as the subject of a data quality assessment. See section 5 |
| Form submissions | Supplier-reported, unverified | Self-reported estimates. The tool does not verify them |

Every supplier row carries a `Data_Basis` field recording which of these applies.

---

## 3. Units and measurement basis

| Metric | Unit | Derivation |
|---|---|---|
| Carbon | kgCO2e per unit supplied | Annual tonnes CO2e x 1000 / annual units supplied |
| Water | litres per unit supplied | Annual litres / annual units supplied |
| Waste | kg per unit supplied | Annual kg / annual units supplied |
| Price | USD per unit | As entered |
| Distance | km | Displayed as context only, not scored |

**Why per unit.** Version 1 compared annual organisation totals. That automatically favoured whichever supplier was smallest, regardless of how efficiently it produced: a supplier could halve its output and improve its score without changing anything about its practices. Expressing figures per unit supplied makes suppliers of different sizes comparable.

**Why distance is not scored.** Converting distance into emissions requires the weight shipped and a published freight emission factor in kgCO2e per tonne kilometre. This version does not capture shipment weight, so distance is reported as context rather than folded into an environmental score. Version 1 multiplied distance by an arbitrary coefficient of 0.0001 and added the result to three dimensionless ratios, which has no physical meaning.

---

## 4. Scoring method

**Normalisation.** For each metric:

```
score = 10 x (worst value in set - this supplier's value)
            / (worst value in set - best value in set)
```

Lower is better for all four metrics, so the best performer scores 10 and the worst scores 0.

**Environmental score.** The mean of the carbon, water and waste scores. Equal weighting is a simplifying choice, not a statement that the three impacts are equally important. Produced only if all three components are available.

**Cost score.** The normalised price per unit.

**Composite score.** `(Environmental x environmental weight) + (Cost x cost weight)`. Default weights are 67% and 33%, chosen to preserve the 2:1 environmental-to-cost ratio in the original version 1 weights. This is a judgement, not something derived from a standard. The weights are editable in cells B5 and D5 of `Calculator v2` so the effect of changing them is visible.

**Rank.** Tie-aware. Counts how many suppliers hold a strictly higher composite score, then adds one. Suppliers with equal scores receive the same rank.

**Guards.** Scoring is suppressed and a message displayed where fewer than two suppliers have a value, where every supplier has the same value (which would divide by zero), or where the supplier's own value is missing.

---

## 5. Data quality assessment of the Kaggle dataset

Version 1 calculated material-level averages from this dataset and described them as industry benchmarks. The averages were tested before version 2 was built.

| Test | Result | What it means |
|---|---|---|
| Material effect (one-way ANOVA) | Carbon p = 0.17, Water p = 0.31, Waste p = 0.82 | Material type has no measurable effect on any of the three metrics |
| Spread of material means | Carbon 240.6 to 259.3 tCO2e across all six materials | A 7.8% spread, against roughly 57% within-material spread |
| Distribution shape | All four numeric columns indistinguishable from uniform (KS p = 0.62 to 0.93, skew about 0.00) | Real environmental metrics are right-skewed. Uniform distributions are characteristic of randomly generated values |
| Correlation between metrics | All pairs below 0.03 in absolute value | Carbon, water, waste and price are mutually independent. In reality a larger operation uses more of everything |
| Internal consistency | The dataset's own A to D rating correlates with carbon at r = +0.011, p = 0.43 | The dataset's own sustainability rating is unrelated to its own environmental figures |
| Self-declared flag | Eco-friendly = Yes averages 249.8 tCO2e against 250.8 for No, p = 0.80 | No difference |
| Time trend | No trend 2010 to 2024 on any metric, all p > 0.72 | No trend over a fifteen year panel |
| Brand identifiers | `Brand_1` through `Brand_5000` | Placeholder names |

**Conclusion.** The dataset shows the statistical signature of randomly generated values and is not suitable as an environmental benchmark. Dividing a supplier's figures by a material average was dividing by effectively the same number regardless of material.

**On certainty.** The dataset page does not state how the data was produced, and presents it as information about brand sustainability. Its origin cannot be confirmed from the published page, so this is stated as evidence rather than as established fact.

**On multiple testing.** One test did return a low p-value: recycling programmes against carbon, p = 0.012. Across this many tests that is the expected rate of false positives, so it is not reported as a finding.

---

## 6. Certification reference

Certifications are displayed, never scored. They cover different things at different levels and are not directly comparable, so converting them into points would imply a precision that does not exist.

| Certification | What it verifies | Level |
|---|---|---|
| GOTS | Minimum 70% certified organic natural fibre, plus environmental and social criteria across processing. Recycled synthetics are permitted only within the remaining balance, capped at 30% | Product and supply chain |
| Fair Trade | Labour and social standards, including the Fairtrade Textile Standard | Product and producer |
| B Corp | Whole-company performance across governance, workers, community, environment and customers | Company, not product |
| GRS | Recycled content and its chain of custody through the supply chain | Product and supply chain |
| OEKO-TEX Standard 100 | Testing of the finished textile for over 1,000 harmful substances. Contains no social criteria | Product only |
| None | No independent verification of any claim | Not applicable |

**Plausibility check.** The tool flags material and certification combinations that do not fit. `Material_Type` is defined as the predominant fibre by mass. Because GOTS requires at least 70% certified organic natural fibre and caps recycled synthetics at 30%, a supplier whose predominant fibre is recycled polyester could not hold GOTS for that product, and GRS would be the fitting standard. The illustrative data deliberately retains one such combination so the check can be seen working.

**A self-declared eco-friendly claim scores nothing** and is labelled unverified wherever it appears. An unverified claim is not evidence.

---

## 7. Limitations

**Peer-relative scoring.** Scores compare suppliers only against each other. Rank 1 means best in this comparison set. It does not mean the supplier is sustainable in absolute terms. If every supplier in the set performs poorly, one of them still scores 10.

**Set dependence.** Adding or removing a supplier changes every other supplier's score, because the comparison range changes. Verified: three suppliers at 200, 300 and 250 score 10, 0 and 5. Adding a fourth at 1000 changes them to 10, 8.75 and 9.38.

**Small comparison sets.** With only two suppliers, the better one always scores 10 and the other always scores 0, whatever the real gap. A 0.5% difference and a 350% difference produce an identical ten point gap. The raw value and the percentage gap against the best performer are therefore displayed beside every score.

**Missing data.** A supplier missing any required figure is not scored and is excluded from the ranking. It is never scored as zero, because zero on a lower-is-better metric would make a supplier that reported nothing rank best in class.

**Self-reported figures.** Nothing entered is independently verified. The tool records what a supplier claims, not what has been audited.

**Illustrative data.** All five demo suppliers are invented. Any ranking shown is a property of the illustrative numbers chosen and must not be read as a finding about real suppliers or real materials.

**Correlated demo metrics.** In the illustrative data, carbon, water and waste move almost perfectly together, so the three metric average carries little more information than any one of them. Real supplier data would show trade-offs between metrics.

**Weighting.** The 67/33 split is a judgement. So is the equal weighting of carbon, water and waste.

---

## 8. Version history

**Version 1**, February to April 2026. Material benchmarks from the Kaggle dataset, absolute annual totals, a three dimension score with certifications converted into points.

**Version 2**, December 2026. Benchmark removed following the data quality assessment. Basis corrected to per unit. Certifications displayed rather than scored. Missing data, blank rows, ties, single-supplier and all-equal cases explicitly handled.

Version 1 is preserved in two places: the `Calculator v1 (archive)` tab, and a complete untouched copy of the original file named `Sustainable Supplier Tool - v1 BACKUP (2026-12-03, pre-revision)`.

---

## 9. Precision and rounding

**No value is rounded during calculation.** Per-unit intensities, the three component scores, Environmental and Cost are all held at full precision. Rounding happens only through cell number formatting, for display.

This is not a stylistic choice. Rounding an intermediate value and then using it compounds the error, and it broke reconciliation between the spreadsheet and the Power BI export when it was present.

Two cases, both found during testing:

| Where | Rounded first | Full precision |
|---|---|---|
| Averaging the three component scores (EcoLocal EU Environmental) | (5.61 + 5.61 + 5.83) / 3 = **5.68** | (5.614035 + 5.614035 + 5.833333) / 3 = **5.69** |
| Using the Cost score in the composite (EcoLocal EU Composite) | 4.29 gives **5.23** | 4.285714 gives **5.22** |

The full-precision results are what DAX produces naturally, so the spreadsheet and the Power BI export now agree exactly on all five illustrative suppliers.

The three component score columns display to four decimal places rather than two, so the arithmetic remains checkable by eye. At two decimals a reader would see 5.61, 5.61 and 5.83 averaging to 5.69 and reasonably conclude the sheet was broken.

---

## 10. Form to spreadsheet pipeline

| Stage | Mechanism |
|---|---|
| Google Form to `Form Responses 1` | Native Google Forms link, not a formula |
| `Form Responses 1` to `Inputs` | A live QUERY in `Inputs` row 7 downward, pulling every submission with a supplier name. Rows 2 to 6 remain hardcoded illustrative suppliers and are never overwritten |
| Provenance tagging | Form rows are tagged automatically as `Supplier reported (unverified)`. The five demo rows stay tagged `Illustrative` |
| `Inputs` to `Calculator v2` | Calculator v2 covers `Inputs` rows 2 to 21, so up to 15 submitted suppliers can be scored alongside the five illustrative ones |

### A bug found only by live testing

The first real form submission did not reach `Inputs`.

The intake formula referenced `'Form Responses 1'!A2:K`. Because the response tab held only a header row at the time, Google Forms **inserted** a new row 2 to hold the submission. Inserting a row at the first row of a referenced range makes Sheets shift the range start down to keep pointing at the same cells, so the formula silently became `A3:K` and the new row sat just outside it. Nothing errored. The formula matched nothing.

Earlier testing had written rows directly into the response tab rather than submitting through the form, so no row insertion occurred and the range never shifted. Only a genuine end-to-end submission could expose this.

**Fix:** both intake formulas now use `OFFSET('Form Responses 1'!A1,1,0,2000,11)` rather than a direct range. OFFSET recalculates from cell A1, which never moves when rows are inserted below it, so the range cannot drift again.

### Known input behaviour

A non-numeric entry in a numeric field, for example `1,500 kg`, is treated as missing rather than silently mis-scored. Thousands separators typed into a plain number field are handled correctly, because Google Sheets stores the underlying numeric value. Adding number validation to the form questions would prevent malformed entries at source.

---

## 11. Planned next steps

- Convert distance into transport emissions using shipment weight and the UK Government GHG Conversion Factors published by DESNZ, which are free to use under the Open Government Licence v3.0 and are updated annually.
- Complete the Power BI dashboard, with the weights as a what-if parameter.
- Replace the illustrative supplier set with data carrying realistic trade-offs between metrics rather than near-perfect correlation.
- Add number validation to the form fields.
