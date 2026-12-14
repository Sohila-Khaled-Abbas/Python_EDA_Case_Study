<div align="center">

# Python Exploratory Data Analysis — Salary Case Study

**A Jupyter Notebook study of salary data using Python, Pandas, and exploratory analysis.**

![Python](https://img.shields.io/badge/Python-Data%20Analysis-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?style=for-the-badge&logo=pandas&logoColor=white)
![License](https://img.shields.io/github/license/Sohila-Khaled-Abbas/Python_EDA_Case_Study?style=for-the-badge)

</div>

---

## Project overview

This repository contains a guided exploratory data analysis of employee salary records. The notebook demonstrates a practical sequence for loading a CSV file, inspecting columns and data types, checking missing values, preparing fields, and exploring salary patterns across job titles and other available attributes.

The work is based on a learning case study and tutorial by [Mustafa Othman](https://www.youtube.com/watch?v=Ed0P_CVjJcM).

## Repository contents

| Path | Description |
| --- | --- |
| data/Salaries.csv | Dataset used in the notebook |
| notebook/Python Exploratory Data Analysis Case-study.ipynb | Main Jupyter Notebook |
| requirements.txt | Python package dependencies |
| LICENSE | License information |

## Analysis workflow

1. Load the salary dataset with Pandas.
2. Inspect the first records, schema, and data types.
3. Profile missing values and review data quality.
4. Prepare columns for analysis.
5. Use descriptive statistics, grouping, and text analysis to investigate salary patterns.
6. Visualize relevant comparisons where supported by the data.

## Getting started

### 1. Clone the repository

Clone this repository from GitHub and change into its directory.

### 2. Create an environment and install dependencies

**Windows PowerShell**
    
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    python -m pip install -r requirements.txt

**macOS / Linux**

    python -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt

### 3. Launch the notebook

    jupyter notebook

Then open the notebook in the notebook directory.

## Tools

- **Python** for analysis scripting.
- **Pandas** for data loading, cleaning, and aggregation.
- **Jupyter Notebook** for an executable, narrated analysis workflow.
- Additional libraries are listed in requirements.txt.

## Reproducibility notes

Run the notebook from the repository root so the relative path to data/Salaries.csv resolves correctly. The notebook is a learning artifact; results depend on the version of the dataset committed here.

## License

See the LICENSE file for the applicable terms.
