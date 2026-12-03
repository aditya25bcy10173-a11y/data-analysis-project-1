# Medical Insurance — Exploratory Data Analysis

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,35:1D4ED8,70:7C3AED,100:DB2777&height=190&section=header&text=Medical+Insurance+%E2%80%94+Exploratory+Data+Analysis&fontSize=34&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn" alt="Medical Insurance — Exploratory Data Analysis banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aditya25bcy10173-a11y/data-analysis-project-1"><img src="https://img.shields.io/github/stars/aditya25bcy10173-a11y/data-analysis-project-1?style=for-the-badge&logo=github&label=STARS&color=F59E0B" alt="GitHub stars"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/data-analysis-project-1/fork"><img src="https://img.shields.io/github/forks/aditya25bcy10173-a11y/data-analysis-project-1?style=for-the-badge&logo=github&color=0EA5E9" alt="GitHub forks"></a>
  <a href="https://github.com/aditya25bcy10173-a11y/data-analysis-project-1/issues"><img src="https://img.shields.io/github/issues/aditya25bcy10173-a11y/data-analysis-project-1?style=for-the-badge&color=8B5CF6" alt="Open issues"></a>
</p>


A Jupyter notebook for exploring a medical-insurance dataset with pandas, Matplotlib, and Seaborn. The analysis examines distributions, summary statistics, missing values, duplicate rows, and relationships between numeric variables.

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-analysis-150458?logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/Seaborn-visualization-4C72B0" alt="Seaborn">
  <img src="https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

## Objective

Practice a reproducible exploratory-data-analysis workflow on an insurance dataset, with particular attention to age, BMI, number of children, smoking status, and insurance charges.

## Analysis workflow

```mermaid
flowchart TD
    A[Load insurance.csv] --> B[Inspect shape, columns and data types]
    B --> C[Summary statistics and missing-value checks]
    C --> D[Univariate distributions]
    D --> E[Box plots and category counts]
    E --> F[Correlation heatmap]
    F --> G[Remove duplicate rows]
    G --> H[Continue data cleaning and analysis]
```

## Tools

- **pandas / NumPy:** tabular data loading and manipulation
- **Matplotlib / Seaborn:** histograms, count plots, box plots, and correlation heatmap
- **Jupyter Notebook:** interactive analysis

## Dataset

The notebook expects `insurance.csv` in the working directory. The columns referenced in the analysis include `age`, `bmi`, `children`, `smoker`, and `charges`. Add the dataset source and its license/usage terms before redistributing the data.

## Run locally

```bash
git clone https://github.com/aditya25bcy10173-a11y/data-analysis-project-1.git
cd data-analysis-project-1
python -m venv .venv
```

Activate the environment, then install:

```bash
pip install numpy pandas matplotlib seaborn jupyter
jupyter notebook Proj1.ipynb
```

## Scope

This repository currently documents an exploratory analysis notebook. It does not claim to provide a deployed prediction model or a validated insurance-pricing system.

## License

No license file was identified during this README refresh.