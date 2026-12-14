# 🌿AirPure Innovations – Environmental Business Intelligence
 
Air Quality Intelligence & Market Demand Analytics for Smart Air Purifier Development in India

Project Type: Data Analytics & Business Intelligence Capstone Project

Prepared By: Abhinav Kumar

Institute: DS Vidya, Dhanbad

Domain: Environmental Analytics, Public Health Data Analysis & Market Intelligence
____________________________________________________________________________________________________________________________
# 1. Project Overview
   
AirPure Innovations is a data analytics project focused on studying air pollution patterns in India and converting environmental data into useful business insights.

The project brings together Air Quality Index (AQI), health-related indicators, vehicle registration data, and population projections. It explores pollution trends, pollutant behaviour, regional differences, possible associations with health indicators, and potential markets for air-purification products.

The goal is to support data-informed decisions about product planning, regional market prioritisation, and future research and development.

Scope note: This is an analytics and business-intelligence project. It does not include physical purifier manufacturing, clinical validation, live AQI API integration, or a deployed IoT system.

 # 2. Business Problem
   
Environmental, health, vehicle, and population datasets can provide useful context, but they need to be cleaned, analysed, and interpreted together. AirPure Innovations needs insights that can help identify pollution patterns, understand regional differences, and explore potential product and market opportunities.

# 3. Project Objectives
   
•	Analyse AQI patterns across locations and time periods.

•	Identify areas with high and low average AQI.

•	Compare major pollutants such as PM2.5, PM10, NO2, SO2, and CO, where data is available.

•	Study weekday-versus-weekend and monthly AQI patterns.

•	Review AQI categories and pollution severity.

•	Explore associations between AQI and available health-related indicators.

•	Analyse vehicle registration and population data as additional market context.

•	Create exploratory market-prioritisation insights.

•	Present findings through visualisations and business recommendations.

# 4. Datasets Used
 

| Dataset | Description |
|:---:|---|
| [aqi.csv](./aqi.csv) | City and area-level Air Quality Index data with pollutant information |
| [idsp.csv](./idsp.csv) | Health outbreak and disease incidence data |
| [vahan.csv](./vahan.csv) | Vehicle registration data indicating mobility and pollution pressure |
| [population_projection.csv](./population_projection.csv) | State-wise population projections for market sizing |
   

# 5. Tools & Technologies
   
## Technology	                      Purpose

Python	                            Main programming language

Pandas                        	    Data cleaning, transformation, grouping, and merging

NumPy                              	Numerical operations

Matplotlib                        	Data visualisation

Seaborn	                            Statistical charts and heatmaps

Jupyter Notebook	                  Interactive analysis and documentation

# 6. Project Workflow
   
   
Dataset Collection

       |
       v
Data Loading & Understanding

       |
       v
Data Cleaning & Preprocessing

       |
       v
Exploratory Data Analysis (EDA)

       |
       v
Statistical Analysis & Dataset Integration

       |
       v
Data Visualisation

       |
       v
Business Insights & Recommendations


# 7. Data Cleaning & Preparation
   
The workflow includes standardising column names and text fields, converting dates and numeric fields, removing duplicate records, handling missing values, checking invalid values, and standardising location names where required.

The exact cleaning applied depends on the source dataset and the relevant notebook section.

# 8. Analysis & Visualisations
   
The notebook covers these analytical areas:
1.	AQI comparison to identify locations with higher and lower average AQI.
2.	Pollutant comparisons across selected regions.
3.	Weekday-versus-weekend AQI analysis.
4.	Monthly and seasonal AQI patterns.
5.	AQI category analysis, including Bengaluru category analysis.
6.	Pollution severity comparison across locations.
7.	Exploration of relationships between AQI and available health indicators.
8.	Vehicle registration versus AQI analysis.
9.	Exploratory state-level demand scoring using AQI, vehicle, and population indicators.
10.	Correlation analysis among selected numerical variables.
    
Visualisations include bar charts, pie charts, scatter plots, and correlation heatmaps.

# 9. Business Recommendations
    
## Product Planning
•	Evaluate HEPA filtration for particulate pollution.
•	Consider activated-carbon filtration for relevant gaseous pollutants and odours.
•	Explore AQI displays and automatic operating modes.
•	Consider energy-efficient product designs.

## Market Research
•	Assess regions using pollution, population, affordability, and customer-adoption information.
•	Consider regional differences in pollution patterns.
•	Validate demand estimates with customer research and reliable market data.

Future Analytics & R&D
•	Develop location-level AQI and pollutant indicators.
•	Explore predictive AQI modelling.
•	Investigate future IoT sensor integration and smart environmental monitoring.
These are recommendations for further evaluation, not claims that the proposed product features have already been developed or tested.

# 10. Repository Structure
    
AirPure-Innovations/

│
├── data/

│   ├── aqi.csv

│   ├── idsp.csv

│   ├── vahan.csv

│   └── population_projection.csv

│
├── AirPure Innovations- Environmental Business Intelligence.ipynb

├── AirPure_Presentation.pdf

├── AirPure_Project_Proposal.pdf

├── requirements.txt

└── README.md


If datasets are too large or restricted from public sharing, do not upload them publicly. Instead, explain how to obtain or place the datasets locally.

# 11. How to Run the Project
## Clone the repository

git clone <your-github-repository-url>
cd AirPure-Innovations

## Install dependencies
pip install -r requirements.txt

If requirements.txt is unavailable, install the core libraries:
pip install pandas numpy matplotlib seaborn jupyter

Place the datasets
Place the four CSV files inside the data/ folder using the filenames expected by the notebook.

## Check notebook file paths
For the folder structure shown above, use relative paths such as:

import pandas as pd

aqi = pd.read_csv("data/aqi.csv", encoding="latin1")

idsp = pd.read_csv("data/idsp.csv", encoding="latin1")

vahan = pd.read_csv("data/vahan.csv", encoding="latin1")

population = pd.read_csv(

    "data/population_projection.csv",
    encoding="latin1"
)

Adjust paths or encoding if your actual files require different settings.

Run Jupyter Notebook

jupyter notebook

Open the AirPure Innovations notebook and execute the cells in sequence.

# 12. Limitations & Responsible Interpretation
    
•	Correlation does not establish causation. An association between AQI and health indicators does not prove that pollution caused a particular health outcome.

•	Datasets may cover different locations or time periods. Comparisons depend on compatible coverage and data quality.

•	A demand score based on available indicators is exploratory; it is not a validated sales forecast or measured market size.

•	Product recommendations require engineering tests, customer research, and market validation before implementation.

•	Results should be interpreted in the context of dataset coverage, missing values, and methodology.

# 13. Future Scope
    
•	Predictive modelling for AQI trends and pollution spikes.
•	Integration with real-time AQI data sources.
•	IoT-enabled environmental monitoring.
•	Personalised environmental risk insights.
•	Smart-city and institutional use cases.
•	More detailed market research and demand validation.

These are proposed future directions, not features claimed as already implemented.

# 14. Conclusion
    
AirPure Innovations demonstrates how data analytics can bring together environmental, health-related, vehicle, and population information to support business understanding.
Through data cleaning, exploratory analysis, statistical investigation, and visualisation, the project builds an analytical foundation for studying air-quality patterns and exploring opportunities for smarter air-purification solutions.

## Author
Abhinav Kumar

Data Analytics & Business Intelligence

DS Vidya, Dhanbad

## Tags
Python DataAnalytics BusinessIntelligence Pandas NumPy Matplotlib Seaborn EDA AirQuality AQI EnvironmentalAnalytics DataVisualization JupyterNotebook

