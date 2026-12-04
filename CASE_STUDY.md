# Case study: Sustainable Clothing Supplier Evaluator

**Shaheer Ahmad, December 2026**

An independent portfolio project. Not commissioned by any clothing company. All supplier examples are invented for demonstration.

---

## The problem

Small independent clothing businesses want to source more sustainably, and most of them cannot. A local boutique or a one-person label has no sustainability team, no budget for consultants, and no realistic way to compare what three potential suppliers are actually doing to the environment. The tools that exist for this are built for large corporations and priced accordingly.

The gap is not information. Suppliers will often tell you their figures if you ask. The gap is having any structured way to compare those figures once you have them, and knowing what the answer is worth.

This project is an attempt at the smallest useful version of that: a free tool that takes a handful of supplier details and produces a ranked comparison, with the reasoning visible and the limitations stated rather than buried.

---

## How the tool works

A supplier's details go in through a Google Form. Submissions land in a Google Sheet, flow automatically into the working tab, and are scored against the other suppliers in the comparison.

The output is a ranked table showing, for each supplier, its environmental intensity score, its cost score, a weighted composite, its rank, and separately the certification it holds and what that certification actually verifies.

The whole thing runs in Google Forms and Google Sheets, deliberately. A tool a small business cannot open is not a tool.

---

## The scoring methodology

### Two scored dimensions, weighted 67% and 33%

**Environmental intensity, 67%.** The mean of three scores: carbon, water and waste, each measured per unit supplied.

**Cost, 33%.** Price per unit.

The 67/33 split preserves the 2:1 environmental-to-cost ratio from the first version of the tool. It is a judgement, documented as one. The weights are editable so anyone using the tool can see how much the ranking depends on them.

### Everything is measured per unit supplied

A supplier reports annual totals. The tool divides them by annual units supplied:

| Metric | Calculation | Resulting unit |
|---|---|---|
| Carbon | `annual tonnes CO2e x 1000 / annual units` | kgCO2e per unit |
| Water | `annual litres / annual units` | litres per unit |
| Waste | `annual kg / annual units` | kg per unit |

Carbon is the only one that converts units, from tonnes to kilograms, which is the kind of detail that is easy to get wrong and hard to spot afterwards.

**This was the single most important correction in the project.** The first version compared annual organisation totals. That quietly rewarded whichever supplier was smallest: a supplier could halve its output, change nothing about how it operates, and improve its score. Comparing intensity rather than volume removes that.

The effect was not marginal. When the basis was corrected, one supplier moved from last place to first, because it had the highest annual totals and the lowest per-unit intensity.

### Scores are comparisons, not measurements

For each metric, across the suppliers being compared:

```
score = 10 x (worst value - this supplier's value) / (worst value - best value)
```

The best performer scores 10, the worst scores 0, everything else sits proportionally between.

This is the point in the project most worth being careful about. **A score of 10 means best in this group. It does not mean good.** If all five suppliers in a comparison are poor, one of them still scores 10. The tool is a ranking aid, not a certification, and the documentation says so in every place a reader might otherwise assume otherwise.

---

## Why certifications are displayed rather than scored

The first version of the tool gave each certification two points, treating GOTS, Fair Trade, B Corp and OEKO-TEX as interchangeable. They are not remotely interchangeable.

| Certification | What it actually verifies | Level it applies at |
|---|---|---|
| GOTS | Minimum 70% certified organic natural fibre, plus environmental and social criteria across processing. Recycled synthetics capped at 30% of the blend | Product and supply chain |
| Fair Trade | Labour and social standards, including the Fairtrade Textile Standard | Product and producer |
| B Corp | Governance, workers, community, environment and customers | Company, not product |
| GRS | Recycled content and its chain of custody | Product and supply chain |
| OEKO-TEX Standard 100 | Testing of the finished textile for over 1,000 harmful substances. Contains no social criteria | Product only |

One tests chemicals in a finished garment. Another assesses a whole company's governance. Another sets a fibre-content threshold. Scoring them identically implied a precision that did not exist, and worse, it let a chemical-safety certificate stand in for labour standards.

So version 2 does not score them at all. It displays which certification a supplier holds and what that certification covers, beside the score rather than inside it.

**This turned out to matter in the illustrative results.**

| Rank | Supplier | Environmental | Cost | Composite | Certification held |
|---|---|---|---|---|---|
| 1 | CheapAsia Fabrics | 10.00 | 10.00 | **10.00** | **None** |
| 2 | BambooGlobal | 8.53 | 7.14 | **8.07** | OEKO-TEX, chemical safety only |
| 3 | EcoLocal EU | 5.69 | 4.29 | **5.22** | GOTS, flagged as implausible for this material |
| 4 | GreenHemp Supply | 3.53 | 0.00 | **2.37** | Fair Trade |
| 5 | VeganLeather Inc | 0.00 | 2.86 | **0.94** | B Corp |

*Illustrative figures. These suppliers are invented and the ranking is a property of the numbers chosen.*

The supplier that ranks first on measured intensity and price holds no certification whatsoever, so its figures rest entirely on its own unverified reporting. A composite score cannot see that. A column beside the score can, and the tool's recommendation text says so explicitly.

Had certifications been folded into the score, as version 1 did, CheapAsia's total would have been dragged down and the genuine finding, that the apparently best performer has no independent verification at all, would have been averaged away into a single number instead of being visible.

The tool also flags implausible combinations. Because GOTS requires at least 70% certified organic natural fibre, a supplier whose predominant fibre is recycled polyester could not hold GOTS for that product. That check fires on one of the illustrative suppliers deliberately, so the behaviour is visible.

A self-declared "eco-friendly" claim scores nothing and is labelled unverified. An unverified claim is not evidence.

---

## The data, and what testing it revealed

The first version calculated average carbon, water and waste figures for each material type from a 5,000 row Kaggle dataset, and used them as industry benchmarks. Each supplier's figures were divided by the average for their material.

Before building version 2, those averages were tested.

| Test | Result | What it means |
|---|---|---|
| Material effect (one-way ANOVA) | Carbon p = 0.17, Water p = 0.31, Waste p = 0.82 | Material type has no measurable effect on any metric |
| Spread of material means | Carbon 240.6 to 259.3 tCO2e across all six materials | A 7.8% spread, against roughly 57% within each material |
| Distribution shape | All four numeric columns indistinguishable from uniform | Real environmental metrics are right-skewed, not uniform |
| Correlation between metrics | Every pair below 0.03 | Carbon, water, waste and price are mutually independent |
| The dataset's own A to D rating | r = +0.011 against its own carbon figures | Its sustainability rating is unrelated to its own data |
| Trend across 2010 to 2024 | None on any metric | No change over a fifteen year panel |
| Brand identifiers | `Brand_1` through `Brand_5000` | Placeholder names |

Dividing by a material average was therefore dividing by effectively the same number regardless of material. The benchmark was not a benchmark.

**The dataset shows the statistical signature of randomly generated values.** Its page does not state how it was produced and presents it as information about brand sustainability, which is why the first version treated it as real. Its origin cannot be confirmed from the published page, so this is stated as evidence rather than as established fact.

Rather than quietly swapping in a different source, the dataset stayed in the project as the subject of a documented assessment, and the scoring was rebuilt so it does not depend on an external benchmark at all. Suppliers are compared against each other instead.

Finding that a source cannot support the use it was put to, and saying so, is part of the work.

---

## What changed between version 1 and version 2

| | Version 1 | Version 2 |
|---|---|---|
| Benchmark | Material averages described as industry benchmarks | None. Suppliers scored against each other |
| Measurement basis | Annual organisation totals, favouring whichever supplier was smallest | Per unit supplied |
| Scale actually used | A supplier at benchmark scored 9.25. Scoring below 4 required about eight times benchmark on all three metrics. Observed range 8.9 to 9.5 | Full 0 to 10 range |
| Social dimension | 8 points for a self-declared flag plus 2 for any certification, all treated as equal | Removed from scoring. Certifications displayed with their actual scope |
| Weights | 50/25/25, but environmental varied by only 0.6 points so the 25% social proxy drove the ranking | 67/33, editable, and genuinely changes the ranking |
| Distance | Multiplied by an arbitrary coefficient and added to three dimensionless ratios | Context only, not scored |
| Missing data | Not handled. A blank read as zero would rank a supplier that reported nothing as best | Not scored, excluded from ranking, missing fields counted |
| Recommendation | Absolute labels implying a verdict the data could not support | Relative statement of rank, plus a certification note |

---

## Testing

Each failure mode was tested rather than assumed.

| Case | Behaviour |
|---|---|
| One supplier only | Peer comparison is undefined. Shows a message, not a score |
| All suppliers identical | Would divide by zero. Trapped |
| A missing value | Flagged as missing, supplier excluded from the ranking. Never read as zero |
| Ties | Tie-aware rank, so equal scores receive the same rank |
| A real form submission end to end | Submitted through the live form and traced through every stage |

That last test found a bug the earlier simulated tests had missed. The formula pulling form responses referenced a range starting at row 2. When the first real submission arrived, Google Forms inserted a new row at exactly that position, which made the spreadsheet shift the range down to row 3, so the submission landed just outside it. Nothing errored. The formula simply matched nothing.

Simulated rows written directly into the sheet had not triggered a row insertion, so the problem could only appear on a genuine submission. The fix was a reference anchored to a cell that cannot move.

---

## Limitations

Stated plainly, because a tool that hides these is worse than no tool.

- **Scores are relative.** Rank 1 means best in this comparison set, not sustainable in absolute terms.
- **Adding a supplier changes everyone else's score**, because the comparison range changes.
- **With only two suppliers**, the better always scores 10 and the other 0, whatever the real gap.
- **Nothing is independently verified.** The tool records what a supplier claims.
- **All supplier examples are invented**, so any ranking shown is a property of the chosen numbers.
- **The illustrative metrics move almost perfectly together**, so the three-metric average adds little over any one of them. Real data would show trade-offs.
- **Distance is not converted to emissions**, which would need shipment weight and a published freight factor.
- **These are not Scope 1, 2 or 3 inventories.** No scope boundary has been set and no emission factors applied.

---

## What I would do next

- Convert distance into transport emissions using the UK Government GHG Conversion Factors published by DESNZ, which are free under the Open Government Licence and updated annually.
- Finish the Power BI dashboard, with the weights as an interactive what-if parameter so the trade-off between environmental intensity and cost can be explored directly.
- Replace the illustrative supplier set with data showing realistic trade-offs between metrics.

---

## What I took from it

The technical lesson was about measurement basis rather than formulas. Version 1 was arithmetically correct and still produced misleading results, because it compared annual totals against a benchmark that did not vary. Nothing about the formulas was broken. The problem sat upstream of them, in what was being measured and what it was being measured against.

The second lesson was to test a data source before building on it. Half an hour of checking whether material type actually explained the environmental figures would have prevented the entire rebuild.

On the sustainability side, working through what the certifications genuinely cover changed how I read them. Treating GOTS, Fair Trade, B Corp and OEKO-TEX as equivalent, which the first version did by awarding each the same two points, was the clearest sign I was scoring something I had not yet understood.

---

**Full technical detail:** [METHODOLOGY.md](METHODOLOGY.md) and [data/DATA_DICTIONARY.md](data/DATA_DICTIONARY.md)
