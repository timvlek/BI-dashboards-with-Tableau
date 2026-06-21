# BI dashboards with Tableau

Off-platform Tableau workspace containing two dashboard-focused projects:
- Load and Join Data with Tableau
- Product Line Performance

## Repository layout

```text
BI dashboards with Tableau/
├── Load and Join Data with Tableau/
│   ├── data/
│   │   └── dates.xlsx
│   ├── notebooks/
│   │   ├── alternative-scenarios.ipynb
│   │   └── points-versus-average.ipynb
│   ├── README.md
│   ├── requirements.txt
│   └── *.URL
├── Product Line Performance/
│   ├── Product-Line-Performance.twbx
│   └── Product Line Performance.URL
└── README.md
```

## Project 1: Load and Join Data with Tableau

This project focuses on combining data sources and validating analytical outcomes.

Highlights:
- Tableau-oriented data preparation and joining workflow.
- Supporting Python notebooks for analytical checks and scenario analysis.
- Local data file (`dates.xlsx`) and environment dependencies listed in `requirements.txt`.

Primary references:
- `Load and Join Data with Tableau/README.md`
- `Load and Join Data with Tableau/notebooks/points-versus-average.ipynb`
- `Load and Join Data with Tableau/notebooks/alternative-scenarios.ipynb`

## Project 2: Product Line Performance

This project contains a packaged Tableau workbook for product line analysis.

Key artifact:
- `Product Line Performance/Product-Line-Performance.twbx`

Use this workbook to inspect dashboard design decisions, filtering strategy, and KPI comparisons across product lines.

## Requirements

### Tableau
- Tableau Desktop or Tableau Public (for opening `.twbx` workbooks).

### Optional Python environment (Project 1)
If you want to run the notebooks in `Load and Join Data with Tableau/notebooks/`:

```bash
cd "Load and Join Data with Tableau"
pip install -r requirements.txt
```

## How to use this repository

1. Start with `Load and Join Data with Tableau/` to review data-joining concepts and validation notebooks.
2. Open `Product Line Performance/Product-Line-Performance.twbx` in Tableau.
3. Compare dashboard construction patterns between both projects:
   - field modeling,
   - joins and relationships,
   - KPI and chart selection,
   - interaction and filtering.

## Learning outcomes

By working through this folder, you can practice:
- loading and joining datasets in Tableau,
- validating dashboard logic with notebook-based analysis,
- designing business-facing dashboards,
- presenting product performance insights with clear visual structure.
