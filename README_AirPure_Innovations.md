# 🌿 AirPure Innovations – Environmental Business Intelligence

### Smart Pollution Monitoring & Predictive Analytics for Clean Tech

**Project Type:** Data Analytics & Business Intelligence Capstone  
**Prepared By:** Abhinav Kumar  
**Institute:** DS Vidya, Dhanbad

---

## 📌 Project Overview

AirPure Innovations is a data analytics project focused on understanding air pollution patterns across Indian cities and converting environmental data into useful business insights.

The project combines Air Quality Index (AQI), health-related indicators, vehicle registration data, and population projections to explore pollution trends, regional differences, health-data associations, and potential markets for air-purification products.

The main goal is to support data-driven decisions related to pollutant priorities, product planning, market selection, and future research and development.

> **Note:** This repository documents an analytics study. Physical purifier manufacturing, clinical validation, and live IoT deployment are outside the current project scope.

---

## 🎯 Project Objectives

- Identify areas with high and low average AQI.
- Compare prominent pollutants across selected South Indian states.
- Examine weekday and weekend AQI patterns in metro cities.
- Identify months with higher average AQI.
- Classify AQI observations into broad categories.
- Explore relationships between AQI and health-related indicators.
- Examine the relationship between vehicle registrations and AQI.
- Create an exploratory state-level market demand score using AQI, vehicle, and population data.
- Translate analytical observations into product and market recommendations.

---

## 🛠️ Tools & Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data cleaning, manipulation, grouping, and merging |
| NumPy | Numerical operations and conditional logic |
| Matplotlib | Data visualization |
| Seaborn | Statistical charts and heatmaps |
| Jupyter Notebook | Interactive analysis and documentation |

---

## 📂 Datasets Used

The notebook works with four CSV datasets:

| Dataset | Description |
|---|---|
| `aqi.csv` | AQI values, pollutant information, locations, and dates |
| `idsp.csv` | Health-related indicators, disease cases, and deaths |
| `vahan.csv` | Vehicle registration data |
| `population_projection.csv` | Population projection data used for market analysis |

### Expected Project Structure

```text
AirPure-Innovations/
│
├── data/
│   ├── aqi.csv
│   ├── idsp.csv
│   ├── vahan.csv
│   └── population_projection.csv
│
├── AirPure Innovations - Environmental Business Intelligence.ipynb
│
└── README.md
```

*The folder structure above is a suggested GitHub layout. Keep the CSV files in the `data` folder if you use the relative paths shown below.*

---

## ⚙️ Project Workflow

```text
Raw Data Collection
        |
        v
Data Loading
        |
        v
Initial Data Understanding
        |
        v
Data Cleaning & Preprocessing
        |
        v
Exploratory Data Analysis (EDA)
        |
        v
Statistical Analysis & Dataset Merging
        |
        v
Data Visualization
        |
        v
Business Insights & Recommendations
```

---

## 🧹 Data Cleaning & Preprocessing

The notebook applies the following cleaning steps:

- Standardizes column names using lowercase and whitespace removal.
- Converts date columns into datetime format.
- Standardizes state, area, and district text formatting.
- Removes duplicate records.
- Converts AQI, case, death, vehicle, and population fields to numeric values.
- Handles missing values using median or zero, depending on the field.
- Removes negative AQI values.

These steps prepare the datasets for exploratory analysis and comparison.

---

## 🔍 Business Questions & Analysis

### 1. Top 5 and Bottom 5 Areas by Average AQI

- Filters AQI observations from the latest six months available in the dataset.
- Calculates average AQI by area.
- Identifies the five areas with the highest and lowest average AQI.
- Uses a bar chart to visualize the most polluted areas.

### 2. Top 2 Prominent Pollutants in South Indian States

States included:

- Andhra Pradesh
- Telangana
- Karnataka
- Kerala
- Tamil Nadu

The analysis groups AQI observations by state and prominent pollutant, calculates average AQI values, and selects two leading pollutant records per state for comparison.

### 3. Weekend vs Weekday AQI Analysis in Metro Cities

Metro cities included:

- Delhi
- Mumbai
- Chennai
- Kolkata
- Bengaluru
- Hyderabad
- Ahmedabad
- Pune

The notebook classifies dates as weekdays or weekends and compares their average AQI values.

### 4. Which Months Show Higher Average AQI?

- Extracts month names from the AQI date column.
- Calculates average AQI for each month.
- Sorts the monthly averages to identify months with higher pollution levels.
- Visualizes the comparison using a bar chart.

### 5. Bengaluru AQI Category Analysis

- Filters Bengaluru observations from 1 March 2025 to 31 May 2025.
- Applies an AQI category function.
- Counts observations in each category.
- Displays the category distribution using a pie chart.

Categories used in the notebook:

| AQI Value | Project Category |
|---:|---|
| 0–50 | Good |
| 51–100 | Moderate |
| 101–200 | Poor |
| 201–300 | Very Poor |
| Above 300 | Severe |

### 6. City-Level Pollution Severity

- Calculates average AQI by area.
- Selects the 15 areas with the highest average AQI.
- Visualizes the areas using a horizontal bar chart.

### 7. AQI vs Health Impact Correlation

- Calculates state-wise average AQI.
- Aggregates health-related cases and deaths by state.
- Merges the AQI and IDSP summaries using the state column.
- Calculates correlations among AQI, cases, and deaths.
- Uses a heatmap to display the correlation matrix.
- Identifies the ten diseases with the highest total reported cases in the IDSP dataset.

**Interpretation note:** Correlation indicates association in the analysed data; it does not establish that air pollution caused a particular disease or health outcome.

### 8. Vehicle Registrations vs AQI – Demand Trigger Analysis

- Calculates average AQI by state.
- Calculates total vehicle registration values by state.
- Merges both summaries.
- Calculates the correlation between vehicle values and average AQI.
- Uses a scatter plot to examine the relationship.

### 9. State-Level Market Size & Demand Score

The notebook combines:

- Average AQI by state
- Total vehicle registration value by state
- Population value by state
- Total health-related cases and deaths by state

It then creates an exploratory demand score:

```python
demand_score = (
    aqi_value * 0.5
    + vehicle_count * 0.3
    + population * 0.2
)
```

The ten states with the highest calculated demand scores are selected and visualized.

**Important:** This is a project-defined exploratory score, not a validated market-size estimate. The input variables should be normalized and the weighting methodology validated before using the score for actual investment or market-entry decisions.

---

## 📊 Visualizations

The notebook includes:

- Bar charts for polluted areas.
- Pollutant comparison charts.
- Weekday vs weekend AQI comparison.
- Monthly AQI comparison.
- Bengaluru AQI category pie chart.
- City-level pollution severity chart.
- AQI and health correlation heatmap.
- Vehicle registration vs AQI scatter plot.
- State-level demand score chart.
- Overall correlation heatmap.

---

## 💡 Business Recommendations

Based on the project scope and analytical approach, the following areas can guide future business decisions:

### Product Direction

- Evaluate HEPA filtration.
- Consider activated-carbon filtration modules.
- Explore AQI display and automatic operating modes.
- Consider energy-efficient purifier designs.

### Market Direction

- Assess candidate cities using AQI, population, affordability, and purifier-adoption data.
- Consider regional pollution characteristics.
- Validate market opportunities with reliable customer and market data rather than AQI alone.

### Analytics & R&D Direction

- Develop city-level KPIs and pollutant comparisons.
- Add seasonal analysis to product planning.
- Explore predictive AQI modelling.
- Consider future IoT sensor integration and smart environmental monitoring.

---

## 🚀 Future Scope

| Year | Proposed Direction |
|---|---|
| 2026 | Data dashboards and KPI tracking |
| 2027 | Predictive AQI modelling |
| 2028 | IoT sensor integration |
| 2029 | Smart-city pilot integration |
| 2030 | Scalable national AQI intelligence platform |

These are proposed future directions, not features claimed as already deployed.

---

## ▶️ How to Run the Project

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
cd AirPure-Innovations
```

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Place the Datasets

Place all four CSV files inside the `data/` folder:

```text
data/
├── aqi.csv
├── idsp.csv
├── vahan.csv
└── population_projection.csv
```

### 4. Update Dataset Paths

In the notebook, use relative paths so the project can run on another computer:

```python
aqi = pd.read_csv("data/aqi.csv", encoding="latin1")
idsp = pd.read_csv("data/idsp.csv", encoding="latin1")
vahan = pd.read_csv("data/vahan.csv", encoding="latin1")
population = pd.read_csv(
    "data/population_projection.csv",
    encoding="latin1"
)
```

### 5. Start Jupyter Notebook

```bash
jupyter notebook
```

Open the AirPure Innovations notebook and run the cells in sequence.

---

## 📌 Key Project Takeaways

- Environmental datasets can be combined to explore pollution and regional patterns.
- AQI analysis can help identify areas that deserve closer attention.
- Health and vehicle datasets add context to environmental analysis.
- Population information can support exploratory market prioritisation.
- Data-backed analysis can inform product planning, market research, and future R&D.

---

## 📝 Conclusion

The AirPure Innovations project demonstrates how Python-based data analytics can transform environmental, health-related, vehicle, and population datasets into business intelligence.

Through data cleaning, exploratory data analysis, dataset merging, correlation analysis, and visualization, the project builds an analytical foundation for understanding air-quality patterns and exploring potential air-purifier markets.

The overall objective is to use reliable data to support better product decisions, regional market prioritisation, and future environmental innovation.

---

## 👨‍💻 Author

**Abhinav Kumar**  
Data Analytics & Business Intelligence  
DS Vidya, Dhanbad

---

## 🏷️ Tags

`Python` `DataAnalytics` `BusinessIntelligence` `Pandas` `NumPy` `Matplotlib` `Seaborn` `EDA` `AirQuality` `AQI` `EnvironmentalAnalytics` `DataVisualization` `JupyterNotebook`
