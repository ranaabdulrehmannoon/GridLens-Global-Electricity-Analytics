<div align="center">

# ⚡ GridLens

### Visual Analytics of the Global Electricity System

*How is the world's power capacity distributed, how well is it used, and how is it changing? A case study of Pakistan's dependence on fossil fuels.*

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

<img src="Screenshots/Vis01_Capacity_Map.png" alt="Global capacity map" width="85%">

</div>

---

## 📖 Overview

**GridLens** is a complete data visualization project that covers the whole process from raw data to interactive dashboards. It combines plant-level data on **~35,000 power plants in 167 countries** with country-level energy and development indicators to answer questions about:

- **Where** the world's generating capacity is and how fuel mixes differ by region
- **How well** power plants are used, including fossil plants that rarely run
- **How** the electricity system is moving from fossil fuels toward renewables
- **How** wealth, access to electricity and the fuel mix relate to clean power
- **How dependent** Pakistan is on mostly imported fossil fuels compared with India, Bangladesh and Iran

The project includes a reproducible **Python pipeline** (profiling → cleaning → integration → EDA → findings) and an interactive **Power BI report** with three dashboards and eleven individual visualizations.

---

## 🗂️ Table of Contents

- [Datasets](#-datasets)
- [Project Structure](#-project-structure)
- [Methodology](#-methodology)
- [Key Findings](#-key-findings)
- [Analytical Objectives](#-analytical-objectives)
- [Power BI Dashboards](#-power-bi-dashboards)
- [Visualization Gallery](#-visualization-gallery)
- [Getting Started](#-getting-started)
- [Limitations](#%EF%B8%8F-limitations)
- [Acknowledgements](#-acknowledgements)

---

## 📊 Datasets

| Dataset | Source | Role | Granularity |
|---|---|---|---|
| **Global Power Plant Database** | [World Resources Institute](https://datasets.wri.org/dataset/globalpowerplantdatabase) | Main dataset (34,936 plants) | One row per plant |
| **Energy Dataset** | [Our World in Data](https://ourworldindata.org/energy) | Electricity mix and carbon intensity | Country × year |
| **World Development Indicators** | [The World Bank](https://data.worldbank.org) | GDP, population, access, CO₂, internet use, life expectancy | Country × year |
| **Country / Area Codes (M49)** | [UN Statistics Division](https://unstats.un.org/unsd/methodology/m49) | Region lookup | One row per country |

---

## 📁 Project Structure

```
GridLens/
├── Python files/
│   ├── data/
│   │   ├── raw/                     # Original source files
│   │   └── clean/                   # Cleaned and integrated output tables
│   │       ├── plants_final.csv         # Main plant table (with country attributes)
│   │       ├── plant_generation.csv     # Plant × year generation (long format)
│   │       ├── country_year.csv         # Country × year indicators
│   │       └── dim_country.csv          # Country lookup (region, income group)
│   └── notebooks/
│       ├── 01_profiling.ipynb               # Data profiling and dataset selection
│       ├── 02_cleaning.ipynb                # Logged, step-by-step cleaning
│       ├── 03_integration.ipynb             # Joins, validation and data model
│       ├── 03b_dataset_understanding.ipynb  # Data abstraction and complexity
│       ├── 04_eda.ipynb                     # Exploratory data analysis
│       └── 05_findings.ipynb                # Findings, objectives, stakeholders
├── Screenshots/                     # Exported dashboard visuals
├── GridLens_PowerBi File.pbix       # Interactive Power BI report
└── README.md
```

---

## 🔬 Methodology

```mermaid
flowchart LR
    A["Raw Data<br/>(WRI, OWID, World Bank, UN M49)"] --> B["01 Profiling"]
    B --> C["02 Cleaning"]
    C --> D["03 Integration"]
    D --> E["04 EDA"]
    E --> F["05 Findings and Objectives"]
    F --> G["Power BI Dashboards"]
```

<details>
<summary><b>1. Data Profiling</b></summary>

- Checked the size, columns, data types, duplicates and missing values of every raw dataset.
- Picked the Global Power Plant Database as the main dataset because it has plant-level detail, spatial attributes and complete key columns.
- Kept only energy- and development-related columns with enough coverage for 2000–2021.
</details>

<details>
<summary><b>2. Data Cleaning</b></summary>

- Every step is recorded in a **cleaning log** with the row counts before and after.
- Rounded averaged start years and added *decade* and *plant age* columns.
- Removed zero and negative generation values. Filled missing 2013–2017 values with database estimates and **flagged them as estimated**.
- Calculated the **capacity factor** and removed impossible values (> 1).
- Found plant-size outliers with the **IQR rule on a log scale**. Large plants such as Three Gorges are real, so they were flagged but kept.
- Matched country names across sources and merged countries that appear under an old and a new name.
- Did **not** fill missing values with zeros or averages, so no false data was created.
</details>

<details>
<summary><b>3. Data Integration</b></summary>

- Built a **star-like data model** of four linked tables, using ISO-3 country codes and years as keys.
- Assigned income groups from 2019 GDP per capita using the World Bank limits (US\$1,035 / 4,045 / 12,535).
- Reshaped the yearly generation columns into a long *plant × year* table.
- Checked every join: no plant was lost or repeated, and every key is unique.

```mermaid
erDiagram
    DIM_COUNTRY ||--o{ PLANTS_FINAL : "country_code"
    DIM_COUNTRY ||--o{ COUNTRY_YEAR : "country_code"
    PLANTS_FINAL ||--o{ PLANT_GENERATION : "gppd_idnr"
```
</details>

<details>
<summary><b>4. Exploratory Data Analysis</b></summary>

Explored five areas, each with charts and the statistics behind them:
**distributions**, **relationships** (Pearson and Spearman), **category comparisons**, **time series** and **geography**. Log scales and capacity-weighted shares were used where the data is skewed.
</details>

<details>
<summary><b>5. Findings and Objectives</b></summary>

Brought the results together into nine evidence-based findings, five analytical objectives, a stakeholder map and a documented list of limitations.
</details>

---

## 💡 Key Findings

| # | Type | Finding | Evidence |
|---|---|---|---|
| F1 | Pattern | Counting plants gives a wrong picture; capacity shows the real one | Solar is **30.5%** of plants but **3.3%** of capacity; coal is **6.7%** of plants but **34.4%** of capacity |
| F2 | Pattern | Each region has its own fuel mix, and capacity is concentrated in Asia | Asia holds **47.5%** of world capacity; South America is **57%** hydro |
| F3 | Relationship | Richer countries have better access, and the access gap is mostly in Africa | Spearman ρ = **0.83**; **26 of 28** countries below 50% access are in Africa |
| F4 | Relationship | The fuel mix, not wealth, decides how clean electricity is | Renewables vs carbon intensity r = **−0.87**; GDP vs carbon intensity ρ = **0.07** |
| F5 | Anomaly | France and Turkmenistan break the "more renewables = cleaner" rule | France **60 g/kWh** (nuclear); Turkmenistan **1,307 g/kWh** |
| F6 | Anomaly | Many fossil plants are backup plants that almost never run | **1,726 of 8,381** fossil plants run below 10% of capacity |
| F7 | Trend | Building peaked in the 2000s, and renewables grew in the 2010s | **1,159 GW** added in the 2000s; renewable share **26%** in the 2010s |
| F8 | Trend | In the United States, gas replaced coal | Coal **−24%**, gas **+14%** (2013–2019) |
| F9 | Trend | Pakistan moved from oil to the most mixed system among similar countries | Oil share fell from **40%** to **11%** (2000–2024) |

---

## 🎯 Analytical Objectives

| ID | Objective | Guiding Question |
|---|---|---|
| **O1** | Locate and compare where capacity is | Where is the world's power capacity, and how do the fuel mixes of regions and countries compare? |
| **O2** | Identify and compare unusual plant use | Which fuels, countries and plants are used too little or too much, and which plants are backup plants? |
| **O3** | Discover trends over time | How have new capacity and generation moved from fossil fuels toward renewables? |
| **O4** | Explore and compare links between countries | How do wealth, access and fuel mix relate to clean electricity, and how does Pakistan compare with similar countries? |
| **O5** | Identify and compare Pakistan's dependence on imported fuels | How much of Pakistan's capacity relies on mostly imported fossil fuels, and how has this changed from 2000 to 2024 compared with India, Bangladesh and Iran? |

### 👥 Target Stakeholders

| Stakeholder | Objectives | Decision Supported |
|---|---|---|
| Energy ministries and planners (e.g. Pakistan's Power Division) | O1, O3, O5 | Where to build new plants and which fuels to choose |
| Grid operators and regulators (e.g. NEPRA) | O2, O5 | How much backup capacity is needed and which plants are rarely used |
| Investors and development banks (e.g. ADB, World Bank) | O1, O3 | Where building is growing and where access is lowest |
| Climate policy experts | O4 | Realistic carbon targets compared with similar countries |
| Development economists | O4 | How access to electricity is linked to income |

---

## 📈 Power BI Dashboards

The report [`GridLens_PowerBi File.pbix`](GridLens_PowerBi%20File.pbix) contains three interactive dashboards with cross-filtering slicers (region, country, income group, year range, Top-N and dynamic axes):

| Dashboard | Objectives | Visuals |
|---|---|---|
| 🌍 **Global Electricity Capacity and Power Plant Utilization** | O1, O2 | Capacity map · Marimekko · Utilization scatter · Underutilized fossil ranking |
| 🔄 **Electricity Transition and Economic Development** | O3, O4 | Generation waterfall · Capacity by decade · Parallel coordinates · Wealth–access bubble chart |
| 🇵🇰 **Pakistan's Dependence on Fossil Fuels for Electricity, 2000–2024** | O5 | Electricity mix area chart · Cleveland dot plot · Fuel share heatmap · Capacity treemap |

Each visualization also has its own detailed page. The report uses custom visuals including **Deneb (Vega-Lite)** and **Mekko Chart**.

---

## 🖼️ Visualization Gallery

<table>
  <tr>
    <td align="center"><img src="Screenshots/Vis02_Marimekko.png" width="100%"><br><sub><b>Vis 2</b> · Which regions dominate world capacity?</sub></td>
    <td align="center"><img src="Screenshots/Vis03_Plant_Utilization_Scatter.png" width="100%"><br><sub><b>Vis 3</b> · Fossil plants running far below capacity</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="Screenshots/Vis04_Underutilized_Fossil_Ranking.png" width="100%"><br><sub><b>Vis 4</b> · Underutilized fossil capacity by country</sub></td>
    <td align="center"><img src="Screenshots/Vis05_Pakistan_Generation_Waterfall.png" width="100%"><br><sub><b>Vis 5</b> · Which fuels drove the change in generation?</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="Screenshots/Vis06_Capacity_by_Commissioning_Decade.png" width="100%"><br><sub><b>Vis 6</b> · Capacity by commissioning decade</sub></td>
    <td align="center"><img src="Screenshots/Vis07_Parallel_Coordinates.png" width="100%"><br><sub><b>Vis 7</b> · How does Pakistan's profile compare?</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="Screenshots/Vis08_Wealth_Access_Bubble_Scatter.png" width="100%"><br><sub><b>Vis 8</b> · Wealth, access and clean electricity</sub></td>
    <td align="center"><img src="Screenshots/Vis09_Pakistan_Electricity_Mix_Area.png" width="100%"><br><sub><b>Vis 9</b> · Pakistan's electricity mix over time</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="Screenshots/Vis10_Fossil_Share_Cleveland_Dot_Plot.png" width="100%"><br><sub><b>Vis 10</b> · Fossil share: Pakistan vs peers</sub></td>
    <td align="center"><img src="Screenshots/Vis11_Fuel_Share_Heatmap.png" width="100%"><br><sub><b>Vis 11</b> · Fuel share heatmap</sub></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="Screenshots/Vis12_Installed_Capacity_Treemap.png" width="50%"><br><sub><b>Vis 12</b> · Installed capacity treemap</sub></td>
  </tr>
</table>

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- Jupyter Notebook or JupyterLab
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (to open the `.pbix` report, Windows only)

### Installation

```bash
git clone https://github.com/ranaabdulrehmannoon/GridLens-Global-Electricity-Analytics.git
cd GridLens-Global-Electricity-Analytics
pip install pandas numpy matplotlib seaborn plotly scipy jupyter
```

### Running the Pipeline

The notebooks use relative paths (`../data/raw/`, `../data/clean/`), so run them from inside the `notebooks` folder, **in order**:

```bash
cd "Python files/notebooks"
jupyter notebook
```

1. `01_profiling.ipynb`
2. `02_cleaning.ipynb` → writes the cleaned files to `data/clean/`
3. `03_integration.ipynb` → builds the final linked tables
4. `03b_dataset_understanding.ipynb`
5. `04_eda.ipynb`
6. `05_findings.ipynb`

### Opening the Dashboards

Open `GridLens_PowerBi File.pbix` in Power BI Desktop. If asked, point the data sources to the CSV files in `Python files/data/clean/`.

---

## ⚠️ Limitations

| Limitation | Details | How It Was Handled |
|---|---|---|
| Uneven coverage | 28% of plants come from one US source; 27 countries have fewer than 5 plants | Capacity-weighted shares used instead of plant counts |
| Estimated generation | 68% of plant capacity factors are model estimates | Estimated values are flagged in the charts |
| Snapshot in time | Capacity is from about 2019; World Bank data ends in 2021 | Results describe the situation around 2019 |
| Missing values | Start year missing for 50% of plants; owner unknown for 40% | Kept as empty values and left out only where needed |
| US-only trend | Only US plants report generation in every year from 2013 to 2019 | Coal-to-gas trend is described as a US result only |
| Income groups | Based on GDP per capita, not the official GNI method | World Bank limits applied as a close estimate |
| No GDP data | 129 plants are in countries without 2019 GDP (e.g. Taiwan, North Korea) | Left out only of GDP-based comparisons |

---

## 🙏 Acknowledgements

- **World Resources Institute**: Global Power Plant Database
- **Our World in Data**: Energy dataset
- **The World Bank**: World Development Indicators
- **United Nations Statistics Division**: M49 standard country codes

---

<div align="center">

*If you found this project useful, please consider giving it a ⭐*

</div>
