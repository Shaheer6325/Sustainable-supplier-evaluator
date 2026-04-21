# Sustainable Clothing Supplier Evaluator

A free, no-code tool that helps small independent clothing businesses compare suppliers on sustainability. Enter basic details about each supplier and get an instant score across environmental impact, social responsibility, and cost.

Built with Google Sheets and Google Forms. No coding required to use it.

---

## What it does

Small clothing businesses often want to source more sustainably but don't have the time or resources to evaluate suppliers properly. This tool makes that process simple.

You fill in a short form with details about each supplier you're considering, and the tool scores them out of 10 across three areas:

- **Environmental (50%)** - carbon footprint, water usage, waste output, and distance, compared against industry averages from a real dataset
- **Social (25%)** - whether the supplier uses eco-friendly manufacturing and holds recognised certifications (GOTS, OEKO-TEX, Fair Trade, B Corp)
- **Cost (25%)** - price per unit, scaled so lower cost scores higher

The scores combine into a single total with a plain-English recommendation: Strong choice, Decent, Weak, or Avoid. A bar chart shows all suppliers side by side.

---

## Try it

**Supplier input form:** https://docs.google.com/forms/d/e/1FAIpQLScicmjawElD-c_5k6SD8B_IA7Jcr2s6yTXYXl4GSToV-MZjwA/viewform

**Full spreadsheet (view only):** https://docs.google.com/spreadsheets/d/1iPvdItaV-9ftFJbCF-eBav0rFd9ukHXv7wIMb1WE5iQ

---

## How it's structured

The Google Sheet has five tabs:

| Tab | What it does |
|-----|-------------|
| Form Responses 1 | Raw form submissions, auto-populated |
| Inputs | Cleaned supplier data pulled from form responses |
| Averages | Industry benchmarks per material type, calculated from the dataset |
| Calculator | Scoring logic and recommendations |
| Raw Data | The full Kaggle dataset (5,000 rows) |

---

## Dataset

The benchmarks come from the [Sustainable Fashion and Eco-Friendly Trends dataset on Kaggle](https://www.kaggle.com/datasets/waqi786/sustainable-fashion-eco-friendly-trends), which covers 5,000 fashion brand records across carbon footprint, water usage, waste production, certifications, and material types.

Material types supported: Bamboo Fabric, Hemp, Organic Cotton, Recycled Polyester, Tencel, Vegan Leather.

---

## Limitations

Worth being upfront about:

- The dataset records figures at brand level, not individual supplier level, so benchmarks are directional rather than precise
- Supplier figures entered into the form are self-reported or estimated, not verified
- The scoring weights reflect a design choice (environmental impact prioritised at 50%) and could be adjusted for different use cases
- Only the six material types present in the dataset are currently supported

---

## Project write-up

A full case study covering the problem, methodology, results, and what I would build next is included in this repo: `Shaheer_Supplier_Evaluator_CaseStudy.docx`

---

## Built by

Shaheer - BSc Data Analytics (De Montfort University), currently building a portfolio in sustainability and supply chain analytics.
