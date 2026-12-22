# DATA 604 Project — UN Sustainable Development Goals Data Analysis

Group coursework project for **DATA 604 (Working with Data at Scale)**, Master of Data Science and Analytics, University of Calgary, Fall 2026.

The team analyzed United Nations Sustainable Development Goal (SDG) indicator datasets — focusing on Goal 7 (Affordable and Clean Energy), Goal 8, Goal 9, and Goal 12 — including data preparation, cleaning and wrangling, and cross-goal exploration. Kimia's individual milestone focuses on Goal 7 energy-access indicators.

## Contents

- `notebooks/Data604_Project.ipynb` — Main group project notebook: datasets, limitations and assumptions, data preparation, cleaning and wrangling.
- `notebooks/Presentation-Notebook.ipynb` — Notebook behind the project presentation (Goals 7, 8, 9, 12).
- `notebooks/SDG7-Individual-Milestone-Kimia.ipynb` — Kimia Rad's individual milestone on SDG 7 (Affordable and Clean Energy): indicator inventory, queries, and energy-access analysis.
- `SDG-diagram.mxfile` — Project diagram (draw.io format).

## Tools

Python (Jupyter / Google Colab), pandas, SQL, SQLAlchemy, MySQL, SQLite.

*Group project — shared here as part of Kimia Rad's coursework portfolio. The large source spreadsheets (Goal 7/8/9/12) and presentation videos are not included in this repository.*

## Key Findings

- Global electricity access rose from **78.4% (2000) to 91.9% (2024)**, while clean cooking access rose from 47.0% to 75.0%; the gap between them narrowed from 31.4 to 16.9 percentage points.
- In Bangladesh in 2024, electricity access reached **99.5%** but clean cooking access was only **29.0%** — a 70.5-point gap (see my [individual SDG 7 milestone notebook](notebooks/SDG7-Individual-Milestone-Kimia.ipynb)).

## Data Source

United Nations Sustainable Development Goal indicator data from the [UN SDG Database](https://unstats.un.org/sdgs/dataportal) (Goal 7, 8, 9, and 12 files). The large source spreadsheets are not included in this repository.

## How to Run

1. Download the SDG indicator spreadsheets for Goals 7, 8, 9, and 12 from the UN SDG Database linked under Data Source (`Goal7.xlsx`–`Goal12.xlsx`; large source files are not included in this repository).
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn scipy plotly sqlalchemy hdbscan pycountry`.
3. For the MySQL parts, set the `MYSQL_USER` and `MYSQL_PASSWORD` environment variables to your own local MySQL credentials before running (no credentials are stored in the notebooks).
4. Run `notebooks/Data604_Project.ipynb` for the group analysis, `notebooks/SDG7-Individual-Milestone-Kimia.ipynb` for the individual SDG 7 analysis, and `notebooks/Presentation-Notebook.ipynb` for the presentation figures.

## Documentation

- [Project proposal](docs/Project-Proposal.docx)
- [Presentation notebook](notebooks/Presentation-Notebook.ipynb)
- [Individual SDG 7 milestone notebook](notebooks/SDG7-Individual-Milestone-Kimia.ipynb)

## My Contribution

This was a collaborative group project, and I also contributed to the shared group coding and analysis. My individual milestone ([`notebooks/SDG7-Individual-Milestone-Kimia.ipynb`](notebooks/SDG7-Individual-Milestone-Kimia.ipynb)) is entirely my own work: an SDG 7 (Affordable and Clean Energy) analysis using Python, pandas, SQLAlchemy, and MySQL, covering 5,350 area-year observations across 215 geographic areas. It found that global electricity access rose from 78.4% (2000) to 91.9% (2024) while clean cooking access rose from 47.0% to 75.0%, and that in Bangladesh in 2024 electricity access reached 99.5% against only 29.0% for clean cooking.

Additional Python dependencies used in the notebooks: `openpyxl`, `mysql-connector-python`, and `drawdata`. The notebooks generate intermediate CSV files (e.g., `Goal7.csv`–`Goal12.csv`) from the downloaded Excel files in earlier cells, so run the notebooks in order from the top.
