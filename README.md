# global-cost-of-living-analysis
Data-driven analysis of global cost of living and purchasing power across 121 countries to identify optimal destinations for remote work (Python, Pandas, Seaborn).

# Global Cost of Living & Purchasing Power Analysis for Digital Nomads

## Overview
A data analytics project built with **Python (Pandas, Matplotlib, Seaborn)** that evaluates living costs, rent, and local purchasing power across **121 countries** to identify optimal destinations for remote work ("Geographic Arbitrage").

Originally created as part of the *Security of Big Data Analytics* course at **Poznań University of Technology**, this analysis transforms raw NYC-indexed economic metrics into a global benchmark and ranks countries using a custom **Value Score** KPI.

## Methodology & Workflow
1. **Data Normalization (Re-basing):** Shifted the original baseline from New York City (`NYC = 100`) to a **Global Average (`100`)** so any country's living and rent expenses can be immediately interpreted as a percentage relative to the world mean.
2. **Feature Engineering:** Created a composite **`Value_Score`** metric (`Local Purchasing Power Index / Cost of Living Plus Rent Index`) to measure infrastructure and quality of life per unit of cost.
3. **Algorithmic Filtering:** Applied multi-conditional boolean filtering (`Living_vs_Average < 100` and `Local Purchasing Power Index > 70`) to isolate high-infrastructure countries with below-average living costs.

## Key Visualizations

### 1. Cost of Living Spectrum (Extremes vs. Global Average)
![Cost of Living Spectrum](images/cost_spectrum.png)

### 2. Infrastructure vs. Rent ("The Nomad Sweet Spot")
![Infrastructure vs Rent](images/nomad_sweet_spot.png)

## Top 7 "Hidden Gems" for Remote Work
Countries offering above-average local purchasing power (`> 70`) at a lower-than-average cost of living (`< 100`):

| Rank | Country | Living Cost vs. Global Avg (`100`) | Value Score |
| :--- | :--- | :---: | :---: |
| 1 | **India** | 48.67 | 6.03 |
| 2 | **Oman** | 97.35 | 5.01 |
| 3 | **Kuwait** | 96.66 | 4.95 |
| 4 | **South Africa** | 79.21 | 4.37 |
| 5 | **Malaysia** | 68.88 | 4.14 |
| 6 | **China** | 72.78 | 3.27 |
| 7 | **Poland** | 93.67 | 2.91 |

## Project Structure
```text
global-cost-of-living-analysis/
├── data/
│   └── wikipedia_cost_of_living_indices3.csv   # Raw economic indices dataset
├── docs/
│   └── 166882_SBDA_project.pdf                 # Full analytical report (PDF)
├── images/
│   ├── cost_spectrum.png                       # Comparative bar chart
│   └── nomad_sweet_spot.png                    # Rent vs. purchasing power scatter plot
├── notebooks/
│   └── cost_of_living_analysis.ipynb           # Jupyter Notebook with code & outputs
├── requirements.txt
└── README.md
```

## Quick Start
```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Launch Jupyter Notebook
jupyter notebook notebooks/cost_of_living_analysis.ipynb
```

Full methodology and country-by-country breakdown are available in the [PDF Report](docs/166882_SBDA_project.pdf).
