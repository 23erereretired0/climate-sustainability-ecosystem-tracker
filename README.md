# Climate & Sustainability Ecosystem Intelligence Tracker

A structured research and analysis project mapping 55+ organizations across the global nature-tech and biodiversity finance landscape. Built to support BD strategy, partnership outreach, and ecosystem research for early-stage climate intelligence companies operating at the intersection of technology, ecology, and finance.

---

## What This Project Does

- Maps organizations across 7 categories: Biodiversity Finance, Carbon Markets, NbS Project Developers, CSRD-Aligned Corporates, Accelerators/Funds, Standard Bodies, and MRV/Data & Tech
- Analyzes framework alignment across TNFD, CSRD, and SBTN — the three dominant nature-related disclosure and target-setting frameworks
- Identifies geographic distribution and Global South whitespace (with India focus)
- Produces a prioritized BD partner pipeline with strategic rationale
- Outputs a strategy memo with actionable whitespace findings for founder-level decision making

---

## Why It Matters

CSRD mandates going live across the EU (2024–2026) are pulling large corporates into mandatory biodiversity disclosure for the first time. Meanwhile, nature-based solutions (NbS) project developers lack the infrastructure to produce compliance-grade reporting. The intelligence layer — converting raw biodiversity and carbon data into TNFD/CSRD/SBTN-aligned, finance-grade insight — is the least populated segment in the entire value chain.

This tracker was built to map that gap and identify where first-mover BD partnerships create the highest leverage.

---

## Project Structure

```
climate-sustainability-ecosystem-tracker/
├── README.md
├── data/
│   ├── ecosystem_map.csv          # 55+ organizations with category, geography, framework alignment
│   └── partner_pipeline.csv       # Auto-generated: filtered BD-priority partners (output from notebook)
├── analysis/
│   └── ecosystem_analysis.ipynb   # Full Python analysis: EDA, framework heatmaps, geo distribution, BD pipeline
└── strategy-notes/
    └── whitespace_memo.md         # Decision memo: key findings, whitespace analysis, top 10 BD targets
```

---

## Key Findings

- India holds only 7 of 55 mapped organizations despite being one of the largest Global South biodiversity markets — highest whitespace for a nature intelligence product
- MRV/Data & Tech is the least populated category (5 orgs globally, 0 India-based)
- Only 9 organizations are aligned to all three frameworks (TNFD + CSRD + SBTN) simultaneously — these are the highest-value reference partners
- CSRD compliance bridging between NbS developers and EU corporates is the sharpest near-term commercial entry point
- India's accelerator ecosystem is early and open — four identified accelerators with no established nature-tech cohort yet

---

## How to Run

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/climate-sustainability-ecosystem-tracker

# Install dependencies
pip install pandas matplotlib seaborn numpy jupyter

# Launch the notebook
cd analysis
jupyter notebook ecosystem_analysis.ipynb
```

The notebook auto-generates `data/partner_pipeline.csv` and four chart PNGs on run.

---

## Frameworks Covered

| Framework | Full Name | What It Covers |
|---|---|---|
| TNFD | Taskforce on Nature-related Financial Disclosures | Nature-related risk and opportunity reporting for companies and financial institutions |
| CSRD | Corporate Sustainability Reporting Directive | EU mandatory sustainability disclosure regulation (inc. biodiversity) |
| SBTN | Science Based Targets for Nature | Science-based target setting for nature across land, freshwater, ocean, and biodiversity |

---

## Tools Used

Python (Pandas, Matplotlib, Seaborn, NumPy) · Jupyter Notebook · CSV / structured data · Notion (for knowledge base version)

---

## Author

**Arushi Singh**  
B.Tech, Mechanical Engineering — IIT (ISM) Dhanbad  
[LinkedIn](https://www.linkedin.com/in/arushi-singh088) · [Portfolio](https://stump-bull-2a6.notion.site/Arushi-s-CASE-STUDY-GALLERY-21d219c81d5c8032b4c5d83f53836633)
