# Data dictionary: Power BI export

Exported 3 December 2026 from the Sustainable Clothing Supplier Evaluator, version 2.

**All supplier data is illustrative.** The five suppliers are invented for demonstration. Nothing here is a measurement of a real company.

These files reproduce the live Google Sheet exactly. Verified on all five suppliers to two decimal places.

---

## Files and how they relate

Each arrow points from the one side to the many side.

```
   certifications.csv
           │
           │ one-to-many
           ▼
      suppliers.csv                    metrics.csv
           │                                │
           │ one-to-many                    │ one-to-many
           ▼                                ▼
         ┌──────────────────────────────────────┐
         │        supplier_metrics.csv          │
         └──────────────────────────────────────┘


   weights.csv        disconnected by design, no relationship
```

`certifications.csv` does **not** connect to `supplier_metrics.csv` directly. It reaches it only through `suppliers.csv`.

| File | Grain | Rows | Role |
|---|---|---|---|
| `suppliers.csv` | One row per supplier | 5 | Dimension |
| `metrics.csv` | One row per metric | 5 | Dimension |
| `certifications.csv` | One row per certification | 6 | Dimension |
| `supplier_metrics.csv` | One row per supplier per metric | 25 | Fact |
| `weights.csv` | One row per 1% step, 0 to 100 | 101 | Disconnected, for the what-if parameter |

**Relationships**

Written the way Power BI's model view draws them, from the dimension to the fact it filters.

| From (one side) | To (many side) | Cardinality | Cross-filter |
|---|---|---|---|
| `suppliers[supplier_id]` | `supplier_metrics[supplier_id]` | One to many | Single |
| `metrics[metric_id]` | `supplier_metrics[metric_id]` | One to many | Single |
| `certifications[certification_id]` | `suppliers[certification_id]` | One to many | Single |
| `weights` | nothing | n/a | **Disconnected by design** |

`suppliers` sits between `certifications` and `supplier_metrics`, so it is a dimension to the fact table and the many side to `certifications`. That is a normal snowflake branch, not an error.

**Join on `certification_id`, never on the certification name.** The name for an uncertified supplier is the word `None`, which is a default null token in pandas and several other readers, so joining on the text silently drops the row. Surrogate keys avoid this entirely. Verified: reading these files with pandas at default settings leaves zero orphan keys and nulls nothing in the foreign key column.

If you do read the files in Python and want the `None` label to survive for display, pass `keep_default_na=False` to `read_csv`. Power Query reads it as text and needs no such handling.

`weights` must stay disconnected. A what-if parameter works by reading the user's selection from a table with no relationship to anything, so that selecting a value filters nothing.

---

## suppliers.csv

| Column | Type | Notes |
|---|---|---|
| `supplier_id` | Text | Primary key, SUP-001 to SUP-005 |
| `supplier_name` | Text | Display name |
| `material_type` | Text | **Predominant fibre by mass.** One of six values |
| `certification_id` | Text | Foreign key to `certifications.csv`, CERT-01 to CERT-06. Never blank. CERT-06 means no certification |
| `eco_friendly_claim_self_declared` | Text | Yes or No. **Self-declared and unverified.** Do not score it |
| `distance_km` | Whole number | Context only. Not converted to emissions, because shipment weight is not captured |
| `annual_units_supplied` | Whole number | Illustrative. The denominator for every per-unit figure |
| `data_basis` | Text | Provenance. Currently "Illustrative" for all rows. Live form submissions carry "Supplier reported (unverified)" |

---

## metrics.csv

| Column | Type | Notes |
|---|---|---|
| `metric_id` | Text | Primary key, M1 to M5 |
| `metric_name` | Text | Carbon, Water, Waste, Price, Distance |
| `annual_unit` | Text | Unit of `annual_total` |
| `per_unit_unit` | Text | Unit of `per_unit_value` |
| `lower_is_better` | Boolean | TRUE for all five. The scoring formula depends on this |
| `is_scored` | Boolean | FALSE for Distance. Filter on this before scoring |
| `sort_order` | Whole number | For consistent axis ordering |

---

## supplier_metrics.csv

| Column | Type | Notes |
|---|---|---|
| `supplier_id` | Text | Foreign key |
| `metric_id` | Text | Foreign key |
| `annual_total` | Decimal | The figure as reported, in `annual_unit` |
| `per_unit_value` | Decimal | Derived from `annual_total` by a rule that depends on the metric. See the table below |

### The derivation is not the same for every metric

**Do not apply one blanket formula to this column.** Three different rules are in play:

| Metric | Rule | Why |
|---|---|---|
| M1 Carbon | `annual_total * 1000 / annual_units_supplied` | **Includes a unit conversion.** `annual_total` is in tonnes CO2e, `per_unit_value` is in kgCO2e, so it is multiplied by 1000 before dividing |
| M2 Water | `annual_total / annual_units_supplied` | Litres throughout, no conversion |
| M3 Waste | `annual_total / annual_units_supplied` | Kilograms throughout, no conversion |
| M4 Price | `per_unit_value = annual_total` | Already a per-unit figure. **Not divided by volume** |
| M5 Distance | `per_unit_value = annual_total` | Contextual, not an intensity. **Not divided by volume** and not scored at all |

Dividing Price by annual units would be the easiest mistake to make here, and it would silently make high-volume suppliers look cheap.

### Stored precision

`per_unit_value` is written to **10 significant figures**, not to unlimited precision. Where the division does not terminate the stored value is truncated, so 200,000 / 60,000 appears as `3.333333333` rather than a true recurring value.

That is deliberate and sufficient. The largest truncation error across the dataset is about 3 x 10⁻⁹, which is seven orders of magnitude below the 0.005 that would be needed to shift any two-decimal score. Verified: recomputing every score from exact arithmetic rather than from the stored strings produces identical results for all five suppliers.

Do not describe the column as holding exact values. It holds values precise enough that no displayed figure is affected.

**Do not round `per_unit_value` any further before scoring.** Rounding it to two or three decimals does change scores in the second decimal place and the output stops matching the Google Sheet. This was found and fixed during testing.

---

## certifications.csv

| Column | Type | Notes |
|---|---|---|
| `certification_id` | Text | Primary key, CERT-01 to CERT-06 |
| `certification` | Text | Display label. CERT-06 is labelled `None`, matching the Google Form dropdown and the Sheet exactly. Use it for display, not for joining |
| `what_it_verifies` | Text | Plain English scope |
| `level` | Text | Product, supply chain, or company |
| `third_party_audited` | Text | Yes or No |
| `covers_social_criteria` | Text | Yes, No or Partial. Deliberately text rather than boolean, because the three-state value would otherwise be mistyped as a boolean and the third state would error on load |

**These are reference attributes, not scores.** The certifications cover different things at different levels and are not directly comparable, so converting them into points would imply a precision that does not exist. Display them beside the scores, do not fold them in.

---

## weights.csv

A single column, `weight_pct`, with values 0, 1, 2 ... 100. Use it as the source for a what-if parameter controlling the environmental weight. The cost weight is then `100 minus the selected value`, so the two always total 100% and cannot be set to an invalid combination.

**Step size is 1, not 5, and that is deliberate.** The default is 67% environmental and 33% cost, preserving the 2:1 ratio from the original version 1 weights. A 5% step cannot represent 67 at all, so the dashboard would silently land on 65 or 70 and stop matching the Google Sheet. If you rebuild this table, keep the step at 1.

Make the measure fall back to the default when nothing is selected, so an untouched report still shows the documented figures:

```
Environmental Weight % =
VAR Selected = SELECTEDVALUE ( weights[weight_pct] )
RETURN IF ( ISBLANK ( Selected ), 67, Selected )
```

---

## The scoring logic, for reproduction

For each scored metric, across the suppliers currently in the filter context:

```
score = 10 * (MAX(per_unit_value) - this supplier's per_unit_value)
           / (MAX(per_unit_value) - MIN(per_unit_value))
```

Then:

- **Environmental** = mean of the Carbon, Water and Waste scores
- **Cost** = the Price score
- **Composite** = (Environmental * environmental weight) + (Cost * cost weight)
- **Rank** = count of suppliers with a strictly higher composite, plus one

**Four guards are required**, each corresponding to a failure mode that was tested:

1. Fewer than two suppliers with a value: do not score, the formula divides by zero
2. All suppliers have the same value: do not score, the formula divides by zero
3. The supplier's own value is missing: do not score and exclude from the ranking. **Never treat a blank as zero.** On a lower-is-better metric, zero would make a supplier that reported nothing rank best in class
4. Ties: use a tie-aware rank so equal scores receive the same rank

### Guard 3 needs writing explicitly in DAX

**All three of carbon, water and waste must be present before an Environmental score is produced.** A supplier missing any one of them is flagged, not partially scored.

DAX will not do this on its own. `AVERAGE` and `AVERAGEX` ignore blanks silently, so a supplier reporting only carbon would be scored on carbon alone and would look fully assessed. The guard has to be written:

```
Environmental Score =
VAR ScoredMetrics = { "M1", "M2", "M3" }
VAR Present =
    CALCULATE (
        DISTINCTCOUNT ( supplier_metrics[metric_id] ),
        supplier_metrics[metric_id] IN ScoredMetrics,
        NOT ISBLANK ( supplier_metrics[per_unit_value] )
    )
RETURN
    IF ( Present < 3, BLANK (), AVERAGEX ( ScoredMetrics, [Metric Score] ) )
```

Return `BLANK()` rather than 0, so the supplier drops out of the ranking instead of appearing at the bottom of it. Pair it with a visible completeness column stating which fields are missing.

### Rounding: do not round intermediate values

Round once, at the point of display. Rounding each component score to two decimals and then averaging them gives a different answer from averaging at full precision.

Worked example, EcoLocal EU. Component scores at full precision are 5.614035, 5.614035 and 5.833333.

| Method | Calculation | Result |
|---|---|---|
| Round components first, then average | (5.61 + 5.61 + 5.83) / 3 = 5.683333 | **5.68** |
| Average at full precision, round once | (5.614035 + 5.614035 + 5.833333) / 3 = 5.687135 | **5.69** |

The second is correct and is what DAX produces naturally. The ranking is identical under both, so only this one displayed figure is affected.

**The same applies to the Cost score, which is easy to miss.** Cost is a single value rather than an average, so rounding it looks harmless, but it still feeds the composite. EcoLocal EU's cost score is 4.285714. Round it to 4.29 before use and the composite becomes 5.23; leave it at full precision and the composite is the correct 5.22.

The rule is simply: **round nothing during calculation, round only for display.** The Google Sheet was corrected to work this way on 3 December 2026 and now agrees with this export exactly on all five suppliers.

---

## Two properties to state on the dashboard

**Scores are relative to the suppliers being compared.** Rank 1 means best in this set. It does not mean the supplier is sustainable in absolute terms. If every supplier performs poorly, one of them still scores 10.

**Adding a supplier changes every other supplier's score**, because the comparison range changes. This is inherent to the method and is not a bug. Verified: three suppliers at 200, 300 and 250 score 10, 0 and 5. Adding a fourth at 1000 changes them to 10, 8.75 and 9.38.

For the same reason, display the raw `per_unit_value` and the percentage gap against the best performer next to every score. With only two suppliers, the better one always scores 10 and the other 0, whatever the real gap, so the score alone can mislead.

---

## Expected output, for checking the build

With the default 67/33 weights and all five suppliers in context:

| Supplier | Environmental | Cost | Composite | Rank |
|---|---|---|---|---|
| CheapAsia Fabrics | 10.00 | 10.00 | 10.00 | 1 |
| BambooGlobal | 8.53 | 7.14 | 8.07 | 2 |
| EcoLocal EU | **5.69** | 4.29 | 5.22 | 3 |
| GreenHemp Supply | 3.53 | 0.00 | 2.37 | 4 |
| VeganLeather Inc | 0.00 | 2.86 | 0.94 | 5 |

If your model does not reproduce this table exactly, something is wrong. The two likely causes are rounding `per_unit_value` before scoring, and rounding the component scores before averaging them.

EcoLocal EU's Environmental is the only figure sensitive to the rounding method, at 5.69 without intermediate rounding against 5.68 with it. The Google Sheet was corrected on 3 December 2026 and now shows 5.69, so the two agree.

Note that CheapAsia Fabrics ranks first while holding no certification at all, so its figures rest entirely on its own unverified reporting. The dashboard should make that visible.
