# Nobel Prize Laureates — Exploratory Data Analysis

An exploratory data analysis project using historical Nobel Prize laureate records. The notebook examines patterns in laureate demographics, prize categories, gender representation, geographic distribution, affiliated organizations, and age at the time of the award.

## Project contents

- `nobel_prize_analysis.ipynb` — Jupyter notebook containing the analysis, code, tables, and visualizations.
- `nobel_prize_data.csv` — Dataset used by the notebook.

## Dataset

The included CSV contains **962 records and 16 columns**, covering Nobel Prize records from **1901 to 2020**. Fields include year, category, prize share, laureate name and type, birth information, gender, organization, and country identifiers.

## Questions explored

- How are laureates distributed across prize categories?
- How has gender representation varied across categories and over time?
- Which laureates have received multiple Nobel Prizes?
- How has the number of prizes and the distribution of prize shares changed over time?
- Which birth countries, cities, and affiliated organizations appear most frequently in the dataset?
- How does laureate age vary across categories and over time?

## Tools and libraries

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Plotly
- Jupyter Notebook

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
   .venv\Scripts\Activate.ps1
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

The notebook reads `nobel_prize_data.csv` from the repository's root directory, so keep the two files together.

## Data note

The notebook documents that exact birth dates are unavailable for Michael Houghton, Venkatraman Ramakrishnan, and Nadia Murad in the source dataset. Their dates are represented using July 2 as an approximate midpoint. Interpret age-related calculations involving these records accordingly.

## Scope

This is an exploratory analysis of the supplied dataset. Counts and patterns describe the records and fields available in that dataset; they should not automatically be interpreted as a complete account of every Nobel Prize-related measure.
