# Nobel Prize Laureates — Exploratory Data Analysis

## Project overview

This project explores a dataset of Nobel Prize laureate records from **1901 to 2020**. Using Python, Pandas, NumPy, Matplotlib, Seaborn, and Plotly, I examine how the records are distributed across prize categories, how gender representation varies, which birth countries appear most often, where laureates are affiliated, and how old laureates were when they received their prizes.

The goal is to turn a historical dataset into clear, reproducible findings through data inspection, cleaning, aggregation, and visualization.

## At a glance

- **962 records** across **6 prize categories**
- **120 years** covered (1901–2020)
- **16 original columns**, with additional derived fields created during analysis
- **934 records** have a recorded sex value; 28 are missing
- **934 records** have a birth date available

## Selected visualizations

### Prize category distribution

![Laureate records by prize category](images/category-distribution.svg)

### Gender representation

![Gender representation among records with known sex](images/gender-representation.svg)

### Birth countries represented

![Top 10 birth countries represented](images/top-birth-countries.svg)

## Key findings

- **Medicine (222 records)** and **Physics (216)** are the most represented categories in this dataset, followed by Chemistry (186), Peace (135), Literature (117), and Economics (86).
- Of the **934 records with known sex**, 876 are male (93.8%) and 58 are female (6.2%). The other 28 records do not contain a sex value.
- The United States appears most often as the current birth-country label (**281 records**), followed by the United Kingdom (105), Germany (84), and France (57).
- The mean age estimate at the time of the award is **59.9 years** (median: 60; 75th percentile: 69), calculated as award year minus birth year. This is a year-based estimate, not an exact age on the award date.
- In this dataset, Malala Yousafzai has the lowest year-difference estimate (17), while John Goodenough has the highest (97).

These are descriptive findings about the supplied records. They do not establish why differences exist or represent a complete measure of every Nobel-related outcome.

## Questions explored

- How are laureate records distributed across prize categories?
- How has gender representation varied across categories?
- Which laureates or organizations appear more than once?
- How have annual prize-record counts and prize shares changed over time?
- Which birth countries, cities, and affiliated organizations appear most frequently?
- How does the estimated age at award vary across categories and over time?

## Repository contents

- `nobel_prize_analysis.ipynb` — Jupyter notebook containing the analysis, code, tables, and visualizations.
- `nobel_prize_data.csv` — Dataset used by the notebook.
- `images/` — SVG charts used in this README.
- `requirements.txt` — Python dependencies.

## Run the notebook locally

1. Clone this repository:

   ```bash
   git clone https://github.com/Spideylord/nobel-prize-data-analysis.git
   cd nobel-prize-data-analysis
   ```

2. (Optional) Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows PowerShell:

   ```powershell
   .venv\\Scripts\\Activate.ps1
   ```

   macOS / Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter and open `nobel_prize_analysis.ipynb`:

   ```bash
   jupyter notebook
   ```

The notebook reads `nobel_prize_data.csv` from the repository root, so keep the two files together.

## Data quality and interpretation notes

- The CSV contains 962 laureate-level records, not 962 distinct prize ceremonies. A prize shared by multiple laureates contributes multiple rows.
- Some fields are incomplete: motivation (88 missing), birth date (28), birth city (31), sex (28), and organization name (255).
- The source does not provide exact birth dates for Michael Houghton, Venkatraman Ramakrishnan, and Nadia Murad; the notebook uses July 2 as an approximate midpoint for these records.
- Age calculations use the difference between award year and birth year. They can differ by one year from a person's exact age on the award date, and the approximate dates above add further uncertainty.
- Country counts use the dataset's `birth_country_current` field. They should not be read as nationality, citizenship, or place of residence.
- Organization counts reflect the affiliation values recorded in the CSV; they do not prove that an institution caused or independently produced a prize.

## Tools

Python · Pandas · NumPy · Matplotlib · Seaborn · Plotly · Jupyter Notebook
