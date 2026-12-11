# Sustainable Clothing Supplier Evaluator

A free tool that helps a small independent clothing business compare a shortlist of suppliers on environmental intensity and cost, and see what independent certification each one actually holds.

Built in Google Sheets and Google Forms. No coding needed to use it.

> **This is an independent portfolio project.** It was not commissioned by any clothing company. The five example suppliers are invented for demonstration. No real supplier has been measured, contacted or assessed, and nothing here is a verified sustainability assessment, a certified carbon footprint, or a check of compliance with any reporting standard.

---

## Contents

- [Project overview](#project-overview)
- [How the tool works](#how-the-tool-works)
- [Methodology](#methodology)
- [Data](#data)
- [Limitations](#limitations)
- [Tools used](#tools-used)
- [Power BI dashboard](#power-bi-dashboard)
- [Future development](#future-development)
- [Repository contents](#repository-contents)

---

## Project overview

Small independent clothing businesses, meaning local boutiques, start-up labels and one-person operations, often want to source more sustainably. Most have no time, budget or specialist knowledge to evaluate suppliers on environmental grounds, and the tools built for this are aimed at large corporations.

This project asks whether a small business could compare a shortlist of suppliers in a few minutes, using free tools, with no technical knowledge.

**It is also a case study in auditing your own work.** Version 1 of this tool was built, documented and shared before it was properly tested. Testing found that the dataset underneath it could not support the way it was being used, and the scoring model had several flaws. Version 2 is the rebuild. Both the findings and the corrections are documented openly, because how a tool fails is often more informative than how it works.

See [CASE_STUDY.md](CASE_STUDY.md) for the full write-up.

---

## How the tool works

1. A supplier's details are entered through a **Google Form**: material, distance, annual carbon, water and waste, annual units supplied, eco-friendly claim, certification and unit price.
2. Submissions land automatically in the **Form Responses** tab of a Google Sheet.
3. A live formula pulls them into the **Inputs** tab, tagged as supplier-reported and unverified, below the five illustrative examples which are never overwritten.
4. The **Calculator v2** tab converts the annual figures into per-unit intensities, scores each supplier against the others, and reports a ranked comparison with the certification detail shown alongside.

**Try the form:** https://docs.google.com/forms/d/e/1FAIpQLScicmjawElD-c_5k6SD8B_IA7Jcr2s6yTXYXl4GSToV-MZjwA/viewform

**View the spreadsheet (view only):** https://docs.google.com/spreadsheets/d/1iPvdItaV-9ftFJbCF-eBav0rFd9ukHXv7wIMb1WE5iQ/edit?usp=sharing

---

## Methodology

### Two scored dimensions

Both are measured **per unit supplied**, so suppliers of different sizes can be compared fairly.

| Dimension | Weight | What it covers |
|---|---|---|
| Environmental intensity | **67%** | Carbon, water and waste per unit, each scored against the other suppliers, then averaged |
| Cost | **33%** | Price per unit, scored the same way |

The 67/33 split preserves the 2:1 environmental-to-cost ratio from the original version 1 weights. It is a documented judgement, not something derived from a standard, and the weights are editable in the Sheet so the effect of changing them is visible.

### How carbon, water and waste are calculated per unit

A supplier reports annual totals. Those are divided by the number of units supplied per year:

| Metric | Calculation | Unit |
|---|---|---|
| Carbon | `annual tonnes CO2e x 1000 / annual units` | kgCO2e per unit |
| Water | `annual litres / annual units` | litres per unit |
| Waste | `annual kg / annual units` | kg per unit |

**Why per unit matters.** Version 1 compared annual organisation totals. That automatically favoured whichever supplier was smallest, regardless of how efficiently it produced: a supplier could halve its output and improve its score without changing anything about its practices. Expressing figures per unit supplied removes that distortion.

Correcting this changed the results substantially. One supplier moved from last place to first, because it has the highest annual totals but the lowest per-unit intensity.

### How scores are produced

For each metric, across the suppliers being compared:

```
score = 10 x (worst value in set - this supplier's value)
           / (worst value in set - best value in set)
```

Lower is better for every metric, so the best performer scores 10 and the worst scores 0. Environmental is the mean of the carbon, water and waste scores. The composite applies the weights above.

### Why certifications are shown but not scored

GOTS, Fair Trade, B Corp, GRS and OEKO-TEX are routinely listed together as though they are interchangeable. They are not.

| Certification | What it verifies | Level |
|---|---|---|
| GOTS | Minimum 70% certified organic natural fibre, plus environmental and social criteria across processing. Recycled synthetics capped at 30% of the blend | Product and supply chain |
| Fair Trade | Labour and social standards, including the Fairtrade Textile Standard | Product and producer |
| B Corp | Governance, workers, community, environment and customers | Company, not product |
| GRS | Recycled content and its chain of custody | Product and supply chain |
| OEKO-TEX Standard 100 | Testing of the finished textile for over 1,000 harmful substances. No social criteria | Product only |

One tests chemicals in a finished garment. Another assesses an entire company. Another governs organic fibre content against specific thresholds. Converting them into points would imply a precision that does not exist, so they are displayed beside the scores instead.

Version 1 did convert them into points, awarding every certification an identical two points. That was the clearest sign the tool was scoring something it had not yet understood.

The tool also runs a **plausibility check** on the material and certification combination. Because GOTS requires at least 70% certified organic natural fibre, a supplier whose predominant fibre is recycled polyester could not hold GOTS for that product, and the tool flags it.

A self-declared eco-friendly claim scores nothing and is labelled unverified wherever it appears.

---

## Data

### The supplier examples are invented

All five example suppliers are illustrative. Any ranking they produce is a property of the numbers chosen and says nothing about any real company. Every row carries a `data_basis` field recording its provenance, and live form submissions are tagged `Supplier reported (unverified)` to keep the two kinds of data distinct.

### The Kaggle dataset, and why it is not used for scoring

Version 1 calculated average carbon, water and waste figures per material type from a [5,000 row Kaggle dataset](https://www.kaggle.com/datasets/waqi786/sustainable-fashion-eco-friendly-trends) and described them as industry benchmarks. Before building version 2, those averages were tested.

| Test | Result |
|---|---|
| Does material type explain carbon, water or waste? | One-way ANOVA: p = 0.17, 0.31, 0.82. No measurable effect |
| Spread of material means (carbon) | 240.6 to 259.3 tCO2e across all six materials, a 7.8% spread against roughly 57% within each material |
| Distribution shape | All four numeric columns indistinguishable from uniform |
| Correlation between metrics | Every pair below 0.03 |
| The dataset's own rating vs its own carbon figures | r = +0.011 |
| Trend across 2010 to 2024 | None on any metric |
| Brand identifiers | `Brand_1` through `Brand_5000` |

Dividing a supplier's figures by a material average was therefore dividing by effectively the same number regardless of material. **The dataset shows the statistical signature of randomly generated values and is not suitable as an environmental benchmark.**

The dataset page does not state how the data was produced and presents it as information about brand sustainability, which is why version 1 treated it as real. Its origin cannot be confirmed from the published page, so this is stated as evidence rather than as established fact.

The dataset is retained in the project as the subject of that assessment, not as a scoring input. The CSV itself is not redistributed here because no licence is stated on the dataset page.

---

## Limitations

These are inherent to the method and are stated on the dashboard and in the Sheet, not hidden in a footnote.

- **Scores are relative to the suppliers being compared.** Rank 1 means best in this set. It does **not** mean the supplier is sustainable in absolute terms. If every supplier performs poorly, one of them still scores 10.
- **Adding a supplier changes every other supplier's score**, because the comparison range changes. Three suppliers at 200, 300 and 250 score 10, 0 and 5. Adding a fourth at 1000 changes them to 10, 8.75 and 9.38.
- **With only two suppliers**, the better one always scores 10 and the other 0, whatever the real gap. A 0.5% difference and a 350% difference produce an identical ten-point gap. Raw values and percentage gaps are displayed alongside every score for this reason.
- **Nothing entered is independently verified.** The tool records what a supplier claims.
- **A supplier missing any required figure is not scored** and is excluded from the ranking. It is never treated as zero, because zero on a lower-is-better metric would make a supplier that reported nothing rank best in class.
- **In the illustrative data, carbon, water and waste move almost perfectly together**, so the three-metric average carries little more information than any one of them. Real supplier data would show trade-offs.
- **Distance is shown as context and is not scored.** Converting it to emissions requires shipment weight and a published freight emission factor, which this version does not capture.
- **These figures are not Scope 1, 2 or 3 inventories.** No scope boundary has been set and no emission factors have been applied.

---

## Tools used

| Tool | Role |
|---|---|
| Google Forms | Supplier data collection |
| Google Sheets | Data pipeline, scoring model, comparison chart |
| Power BI | Interactive dashboard: data model, DAX measures, what-if weighting |
| Python | Dataset assessment and reconciliation testing |
| Kaggle | Source of the dataset that was assessed and then excluded |

---

## Power BI dashboard

An interactive version of the comparison, built from the CSV files in `/data`.

![Power BI dashboard showing composite scores by supplier, the environmental and cost components, the carbon, water and waste breakdown, and certifications held](dashboard.png)

### What it shows

- Composite score by supplier, ranked
- The environmental and cost scores behind each composite
- The carbon, water and waste scores behind the environmental component
- Certifications held and what each one covers, displayed without scores
- A control for the environmental weighting, so the effect of the 67/33 judgement can be seen rather than taken on trust

### How it is built

Five tables in a star schema. `supplier_metrics` is the fact table, with `suppliers`, `metrics` and `certifications` as dimensions joined on single-direction one-to-many relationships. `weights` is deliberately left disconnected, which is what allows it to drive a what-if control without filtering the suppliers.

The scores are DAX measures rather than stored columns, so they recalculate against whichever suppliers are in view. That is what makes the peer-relative method behave correctly: change the comparison set and the scale rebuilds itself, exactly as the Sheet does. Measures return blank rather than zero where a figure is missing, and blank at subtotal level, because a total of five scores out of ten is not a meaningful number.

### How it was verified

The dashboard and the Google Sheet were built separately, months apart, in different tools. They were then reconciled against each other:

| Environmental weighting | Result |
|---|---|
| 67% | Identical to the Sheet to two decimal places on all five suppliers |
| 50% | Environmental and cost scores unchanged, composite scores recalculated correctly |

The second test matters more than the first. Matching at one weighting shows the numbers line up. Matching after changing the weighting shows the weighting mechanism itself is doing what it claims to.

### Opening it

`Supplier_Evaluator.pbix` in this repository opens in Power BI Desktop, which is free.

---

## Future development

- Convert distance into transport emissions using shipment weight and the UK Government GHG Conversion Factors published by DESNZ, which are free to use under the Open Government Licence and updated annually.
- Replace the illustrative supplier set with data carrying realistic trade-offs between metrics, rather than the near-perfect correlation the current examples have.
- Add number validation to the form fields so non-numeric entries are prevented at source rather than flagged downstream.

---

## Repository contents

| File | What it is |
|---|---|
| `README.md` | This file |
| `CASE_STUDY.md` | The full project write-up: problem, approach, findings, what changed and why |
| `METHODOLOGY.md` | Sources, units, scope boundary, scoring rules, assumptions and limitations in detail |
| `data/suppliers.csv` | The five illustrative suppliers |
| `data/metrics.csv` | Metric definitions, units and scoring direction |
| `data/certifications.csv` | Certification reference: what each verifies and at what level |
| `data/supplier_metrics.csv` | Supplier by metric values, annual and per unit |
| `data/weights.csv` | Weight options for the Power BI what-if parameter |
| `data/DATA_DICTIONARY.md` | Full schema, relationships, derivation rules and expected output |
| `Supplier_Evaluator.pbix` | The Power BI dashboard, openable in Power BI Desktop |
| `dashboard.png` | Screenshot of the dashboard |

Earlier versions of this project remain visible in the commit history.

---

## Built by

**Shaheer Ahmad.** BSc (Hons) Business Data Analytics, De Montfort University. Carbon Literate, Sustainability Leadership Skills Programme, ISEP Associate Member, CIWM Student Member.
