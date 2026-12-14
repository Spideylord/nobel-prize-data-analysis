# Nobel Prize Laureates: 120 Years of Data

> An exploratory data analysis of every Nobel Prize laureate record from **1901 to 2020**: who wins, where they come from, where they work, and how old they are when recognition arrives.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-data%20wrangling-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-interactive%20charts-3F4F75?logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-statistical%20plots-4C72B0)
![Matplotlib](https://img.shields.io/badge/Matplotlib-custom%20figures-11557C)

---

## Why this project

The Nobel Prize is the most visible measure of scientific and cultural achievement in the world, and 120 years of winners form a surprisingly rich dataset. This project asks questions that go beyond a list of names:

- How has the **gender balance** of laureates changed, and does it differ by field?
- Which **countries, cities and institutions** concentrate Nobel-level research?
- Has the prize become more **collaborative**? Are awards shared among more people than before?
- Are laureates getting **older** by the time they are recognised, and is that true in every discipline?

## Key findings

| Question | Finding |
|---|---|
| **Scale** | 962 laureate records across 6 categories, 1901–2020 |
| **Gender** | Of 934 records with known gender, **876 are male and 58 are female (about 6%)**. Female laureates are most represented in Peace (17) and Literature (16), and least in Physics (4) and Economics (2) |
| **Geography** | The **United States leads with 281 prizes**, followed by the United Kingdom (105), Germany (84) and France (57) |
| **Institutions** | The University of California system leads with 40 prizes, followed by Harvard University (29) and Stanford University (23) |
| **Collaboration** | The average share of a prize fell from roughly 0.8–0.9 in the early decades to about 0.5 in recent years, while laureate records per year roughly doubled |
| **Age** | The estimated average age at award is **59.9 years**. The oldest laureate in the data is John Goodenough (Chemistry, 2019) and the youngest is Malala Yousafzai (Peace, 2014) |
| **Age trend** | Age at award has risen markedly in Physics, Chemistry and Medicine, while Peace shows a slight decline |

---

## Showcase: the most advanced visualisations

### 1. Prize sharing vs. number of laureates (dual-axis time series)

A dual-axis figure that layers three signals on one timeline: yearly laureate counts (scatter), their 5-year rolling average (red), and the 5-year rolling average of the share each laureate receives (green, secondary axis). It shows that the prize has shifted from mostly solo awards to increasingly shared ones.

![Prize sharing and laureate records over time](images/prize-sharing-dual-axis.png)

*Techniques: `groupby` aggregation, rolling windows, parsing fractional shares (`"1/3"`) into numeric values, Matplotlib twin axes.*

---

### 2. Global distribution of laureates (choropleth map)

An interactive world map coloured by the number of prizes per birth country, joined on ISO country codes. Hover to see the country name and its total.

![World map of Nobel Prizes by birth country](images/world-choropleth.png)

*Techniques: Plotly choropleth, ISO-code joins, handling of historical vs. current country names via `birth_country_current`.*

---

### 3. What each country wins: country × category breakdown

A stacked horizontal bar chart for the top 20 countries, split by prize category. It shows not only *how many* prizes a country has, but *in which fields*, and carries each country's total in the hover tooltip.

![Top 20 countries by prize category](images/country-by-category.png)

*Techniques: multi-key `groupby`, `transform("sum")` for per-group totals, custom category ordering, Plotly stacked bars.*

---

### 4. Cumulative prizes by country over time

A cumulative line chart for the top 20 countries that tells the story of how Nobel leadership shifted over the 20th century. The notebook version uses a unified hover so you can compare every country at a given year.

![Cumulative Nobel Prizes by country](images/cumulative-prizes-by-country.png)

*Techniques: grouped `cumsum`, long-format reshaping, Plotly unified hover mode.*

---

### 5. Age at award, by category and over time (LOWESS trends)

The most analytical part of the project. Locally weighted (LOWESS) regression is fitted to laureate age over time, first with all categories overlaid and then in a faceted layout with one panel per category, so each field's trajectory can be read on its own.

**All categories overlaid**

![Age trend by category (overlay)](images/age-trend-by-category-overlay.png)

**One panel per category**

![Age trend by category (faceted)](images/age-trend-by-category-facets.png)

*Techniques: Seaborn `lmplot` with `lowess=True`, `hue` and `row` faceting, non-parametric trend estimation.*

---

### 6. Gender representation across categories

![Laureate records by category and gender](images/category-by-gender.png)

---

### 7. Interactive sunburst: country → city → organisation

The notebook also includes a three-level **Plotly sunburst** that drills from a country, to a city, to the individual research organisations behind the prizes. It is fully interactive, so it is best explored by running the notebook.
![Sunburst of country, city and organisation](images/sunburst.png)
```python
fig = px.sunburst(poc, path=['organization_country', 'organization_city', 'organization_name'],
                  values='prize')
```

---

## Methodology

1. **Explore and clean**: check shape, date range, duplicates and missing values.
2. **Prepare**: convert birth dates to datetimes and derive a numeric `share_pct` from the fractional `prize_share` field.
3. **Analyse**: demographics, categories, gender, time trends, geography, institutions and age.
4. **Visualise**: interactive Plotly charts for exploration, Matplotlib and Seaborn for statistical and publication-style figures.

## Data notes and limitations

Being upfront about limitations makes the analysis more trustworthy:

- **Records, not people.** Each row is a laureate record. Counts are laureate records per prize, not unique individuals, so people who won more than once appear more than once.
- **Missing values.** Gender, birth date and birth country are missing for 28 records, and organisation is missing for about 255. Charts that depend on these fields exclude those rows.
- **Estimated age.** Age is calculated as *award year minus birth year*, so it is accurate only to within about a year. Exact birth dates are unavailable for Michael Houghton, Venkatraman Ramakrishnan and Nadia Murad, who are assigned an approximate July 2 date.
- **Country attribution.** Countries are based on the laureate's *birth* country (current borders), not their nationality or the country where they did their award-winning work.

## Tech stack

| Purpose | Library |
|---|---|
| Data manipulation | `pandas`, `numpy` |
| Interactive charts | `plotly` |
| Statistical plots | `seaborn` |
| Custom figures | `matplotlib` |

## Getting started

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# 2. Install dependencies
pip install pandas numpy plotly seaborn matplotlib jupyter statsmodels

# 3. Launch the notebook
jupyter notebook nobel_prize_analysis.ipynb
```

> The notebook expects the dataset file `nobel_prize_data.csv` in the same folder.
> `statsmodels` is needed for the LOWESS trend lines.

## Repository structure

```
├── nobel_prize_analysis.ipynb   # Full analysis
├── nobel_prize_data.csv         # Dataset (1901–2020)
├── images/                      # Charts used in this README
└── README.md
```

## Possible next steps

- Normalise prize counts by population or R&D spending to compare countries fairly
- Build a network of institutions and laureates to study collaboration
- Publish the charts as an interactive dashboard (Streamlit or Dash)
- Add statistical tests for the age and gender trends

## Author

**Amir Asgharpourgohari**
[GitHub](https://github.com/spideylord) [LinkedIn](https://www.linkedin.com/in/amir-asgharpourgohari/)

---

*If you found this project useful or interesting, consider giving it a ⭐.*
