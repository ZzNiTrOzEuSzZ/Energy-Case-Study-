# Cobblestone Energy — Case Study
**Alvaro Fernandez** · alvaritofj@gmail.com

Cross-commodity event trading analysis: 2021 European Energy Crisis.
Trade: **Long Cal-22 German Power / Short Cal-22 TTF Gas** (forward spark spread).

---

## Structure

```
cobblestone-case-study/
├── data/
│   ├── master_2021.csv          # Daily EU energy market data, Jan–Oct 2021
│   ├── storage_2017_2021.csv    # EU aggregate gas storage 2017–2021
│   └── README.md                # Data sources and methodology
├── analysis/
│   └── charts.ipynb             # All chart generation (PDF + HTML outputs)
├── charts/
│   ├── chart_a_storage.pdf      # EU storage vs historical range
│   ├── chart_b_crown_jewel.pdf  # TTF / Power / EUA indexed, compression shading
│   ├── chart_c_transmission.pdf # Causal chain diagram
│   ├── chart_d_fwd_css.pdf      # Forward CSS entry signal
│   └── n8n_workflow.png         # AI workflow canvas screenshot
├── prompts/
│   ├── workflow.json                  # n8n workflow (import directly)
│   ├── prompt_signal_classifier.md   # Node 4 prompt template + example I/O
│   └── prompt_trade_brief.md         # Node 6 prompt template + example I/O
└── report/
    └── cobblestone_final.tex    # Full LaTeX report (3 pages)
```

---

## The trade

| | |
|---|---|
| **Instrument** | Long Cal-22 German Power / Short Cal-22 TTF (forward spark spread) |
| **Entry** | 28 April 2021 — fwd CSS crosses zero (€57 pwr / €19 gas) |
| **T2 add** | 5 August 2021 — fwd CSS < –€3 (€77 pwr / €29 gas) |
| **T3 add** | 27 September 2021 — fwd CSS < –€6 (€116 pwr / €48 gas) |
| **Exit** | 28 October 2021 — Gazprom refill announcement |
| **T1 P&L** | +€32/MWh |
| **Blended P&L** | +€19/MWh (3-tranche average) |
| **Stop** | fwd CSS < –€8/MWh without supply catalyst |

---

## Data sources

| Series | Source |
|---|---|
| TTF spot | Yahoo Finance (`TTF=F`) via yfinance |
| TTF Cal-22 forward | Investing.com (Natural Gas TTF Yearly Futures) |
| German Power Cal-22 forward | Investing.com (German Base Yearly Energy Futures) |
| EUA spot | ICE via Investing.com |
| Power day-ahead | SMARD.de (Bundesnetzagentur) |
| EU gas storage | GIE AGSI+ API |

---

## AI workflow

An n8n workflow runs Mon–Fri at 07:00, computes the live forward CSS, and calls
the Claude API twice in sequence:

1. **Signal Classifier** — classifies structural vs noise, returns JSON
2. **Trade Brief Generator** — writes a 4-sentence internal trade brief

Import `prompts/workflow.json` directly into n8n. Replace `YOUR_ANTHROPIC_API_KEY`
in Nodes 4 and 6 with a valid key before running.

---

## Reproducing the charts

```bash
pip install pandas numpy matplotlib plotly
jupyter notebook analysis/charts.ipynb
```

Charts are exported to `charts/` as both `.pdf` (for LaTeX) and `.html` (interactive).

---

## Report

Compiled with pdfLaTeX. Open `report/cobblestone_final.tex` in Overleaf or locally.
Charts must be present in a `charts/` folder relative to the `.tex` file.
