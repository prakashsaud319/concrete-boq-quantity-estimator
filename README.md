# Concrete & BOQ Quantity Estimator

A web tool for **quantity estimation and BOQ (Bill of Quantities) work** — concrete materials by mix ratio, brickwork, and plaster — with a BOQ summary that prices items in NPR. Built by **Prakash Saud**, B.Arch. student (3rd semester), Far Western University, School of Engineering, Mahendranagar, Nepal, from his estimation and running-bill work on infrastructure placements.

**Live tool:** open `index.html` in any browser — no server or build step needed.

## What it does

### Concrete calculator
- Member dimensions → **wet volume**, then **dry volume** (× 1.54) with wastage
- Standard grades **M5–M25** plus custom mix ratios (e.g. M15 = 1:2:4, M20 = 1:1.5:3)
- Material quantities: **cement bags, sand, aggregate, water**
- Quick presets: slab, footing, beam, PCC floor
- Every result shows its worked formula, step by step

### Brickwork calculator
- Wall dimensions and brick size → **number of bricks** and **mortar quantity** (wet and dry)

### Plaster calculator
- Area, thickness and mix ratio, with **deductions for openings** → plaster volume and materials

### BOQ summary
- Add any calculated item to a BOQ table, enter **rates in NPR**, and get:
  - Subtotal
  - Contingency
  - **VAT (13%)**
  - Grand total
- Export the BOQ as **CSV**

## Why this project

Quantity estimation, BOQ preparation and running bills (NPR 2 lakh to NPR 80–85 lakh across placements) were core duties in my on-the-job training at Mahakali Irrigation Project Stage-III, Mahendranagar (Jun–Sep 2025) and Mahakali River Training Project, Khalanga, Darchula (Apr–Jul 2023). This tool automates the standard calculations behind that work, with the formulas shown so every figure can be checked.

## Project structure

- `index.html` — the complete tool (HTML, CSS and JavaScript in one file)

## Related projects

- [Manning's Open-Channel Flow Calculator](https://github.com/prakashsaud319/manning-flow-calculator) — open-channel flow with hand-verified test cases
- [Surveying Level Book Calculator](https://github.com/prakashsaud319/surveying-level-book-calculator) — levelling reduction with automatic arithmetic checks

## Author

Prakash Saud — architecture undergraduate with a technical civil engineering background; strong in quantity estimation/BOQ, land surveying and site supervision.

- Portfolio: https://prakash-saud-portfolio.vercel.app/
- LinkedIn: https://linkedin.com/in/prakash-saud-93a282420
