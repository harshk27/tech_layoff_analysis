# Tech Layoffs Analysis (2020–2026)

## Project Overview
End-to-end data analysis of global tech layoffs from 2020 to 2026 using Python, Pandas, and SQL.

## Dataset
- Source: [Kaggle - Tech Layoffs Dataset](https://www.kaggle.com/datasets/swaptr/layoffs-2022)
- Records: 2,906 layoff events after cleaning
- Columns: Company, Industry, Country, Stage, Total Laid Off, % Laid Off, Date, Funds Raised

## Tools Used
- Python, Pandas — data cleaning and analysis
- Matplotlib, Seaborn — visualizations
- SQLite — SQL query layer
- Jupyter Notebook — development environment

## Key Findings
1. Amazon led all companies with 58,124 layoffs — 35% more than Intel in 2nd place
2. 2023 was the peak year with 264,320 total layoffs — nearly double 2022
3. Seed-stage startups cut 40% of their workforce on average vs only 10% for Post-IPO companies
4. The United States accounted for 656,788 layoffs — 10x more than India in 2nd place
5. Hardware, Retail and Consumer industries were hit hardest beyond pure tech

## Project Structure
tech_layoffs_analysis/
├── data/
│   └── layoffs_raw.csv
├── notebooks/
│   └── 01_eda.ipynb
├── outputs/
│   └── charts/
└── README.md

## How to Run
1. Clone the repo
2. Install dependencies: pip install pandas matplotlib seaborn jupyter
3. Open notebooks/01_eda.ipynb in Jupyter
