# Electric Vehicle Data Analysis Using Tableau

![](https://github.com/tusharsharmaofficially-bit/electric-vehicle-data-analysis-tableau/blob/main/Screenshot%20dashboard.png)

## Overview
Project Title: Electric Vehicle Data Analysis
Tool Used: Tableau
Project Type: Data Analysis and Dashboard Development

### Project Description:

The objective of this project is to analyse electric vehicle (EV) population data and understand EV adoption patterns across different manufacturers, models, states and model years.

The analysis covers two types of electric vehicles:
- BEV (Battery Electric Vehicle): Runs entirely on electricity.
- PHEV (Plug-in Hybrid Electric Vehicle): Uses both an electric battery and a conventional fuel engine.
We developed an interactive Tableau dashboard containing four KPIs and five visualisations according to the client's requirements.

## Client Requirements and Our Implementation
## Part A – KPI Requirements

### 1. Total Vehicles

Client requirement: Understand the overall EV population, including BEVs and PHEVs.

Objective: Calculate the total number of unique electric vehicles.

Our implementation: Created a KPI using:
```
COUNTD([DOL Vehicle ID])
```
This counts unique vehicle IDs and provides an overview of the total EV population.

### 2. Average Electric Range

Client requirement: Determine the average electric range of vehicles.

Objective: Understand the average distance EVs can travel using electric power.

Our implementation: Created a KPI using:
```
AVG([Electric Range])
```
This calculates the average electric range across the vehicle records.

### 3. Total BEV Vehicles and Percentage

Client requirement: Calculate the total number and percentage of Battery Electric Vehicles.

Objective: Understand the contribution of fully electric vehicles to the overall EV population.

Our implementation: Created two calculated fields:
```
COUNTD(
IF [Electric Vehicle Type] =
"Battery Electric Vehicle (BEV)"
THEN [DOL Vehicle ID]
END
)
```
```
[Total BEV Vehicles] / [Total Vehicles]
```
These calculate the unique BEV population and its percentage of total vehicles.

### 4. Total PHEV Vehicles and Percentage

Client requirement: Calculate the total number and percentage of Plug-in Hybrid Electric Vehicles.

Objective: Understand the contribution of hybrid electric vehicles to the overall EV population.
```
Our implementation: Created two calculated fields:
COUNTD(
IF [Electric Vehicle Type] =
"Plug-in Hybrid Electric Vehicle (PHEV)"
THEN [DOL Vehicle ID]
END
)
```
```
[Total PHEV Vehicles] / [Total Vehicles]
```
These calculate the unique PHEV population and its percentage of total vehicles.

## Part B – Charts Requirements

### 1. Total Vehicles by Model Year

Chart type: Area and Line Chart

Client requirement: Show EV distribution by model year from 2010 onwards.

Objective: Identify yearly EV adoption patterns and growth trends.

Our implementation: Created an Area and Line Chart using Model Year and distinct vehicle count. It helps users understand how EV population changes over time.

Verification: Ensure the year filter starts from 2010.

### 2. Total Vehicles by State

Chart type: Map Chart

Client requirement: Display the geographical distribution of EVs across states.

Objective: Identify states with higher and lower EV populations.

Our implementation: Created a geographical map using State and distinct vehicle count, allowing users to explore regional EV distribution.

### 3. Top 10 Total Vehicles by Make

Chart type: Bar Chart

Client requirement: Identify the top 10 EV manufacturers.

Objective: Compare manufacturers and understand their representation in the EV population.

Our implementation: Created a Bar Chart using Make and distinct vehicle count, with a Top 10 parameter and filter to display leading manufacturers.

### 4. Total Vehicles by CAFV Eligibility

Chart type: Pie Chart

Client requirement: Show the distribution of vehicles according to CAFV eligibility.

Objective: Understand the proportion of vehicles in different eligibility categories.

Our implementation: Created a Pie Chart using CAFV Eligibility and distinct vehicle count, representing each category through different slices.

### 5. Top 10 Total Vehicles by Model

Chart type: Treemap

Client requirement: Display the top 10 EV models based on vehicle population.

Objective: Identify popular vehicle models and compare their representation.

Our implementation: Created a Treemap using Model and distinct vehicle count. Different-sized rectangles represent the vehicle population of different models.

Verification: Ensure a Top 10 filter is applied to the Model field.

## Dashboard Design and Interactivity
We combined all four KPIs and five visualisations into one interactive Tableau dashboard titled Electric Vehicle Data Analysis.

The dashboard includes:
- KPI Cards: Total Vehicles, Average Electric Range, Total BEV and Total PHEV.
- Trend Analysis: Vehicles by Model Year.
- Geographical Analysis: Vehicles by State.
- Manufacturer Analysis: Top 10 Makes.
- Eligibility Analysis: CAFV Eligibility.
- Model Analysis: Vehicles by Model.
Interactive filters implemented:
1. CAFV Eligibility
2. Electric Vehicle Type
3. Model
4. State
We also implemented a manufacturer selection action, allowing users to select a manufacturer and explore related information across dashboard visualisations.

These features make the dashboard interactive and allow users to analyse data from different perspectives.

## Key Project Findings
The dashboard provides the following analytical insights:
1. Overall EV Population: Helps understand the total number of electric vehicles in the dataset.
2. BEV vs PHEV: Provides a comparison of fully electric and plug-in hybrid vehicles.
3. Average Electric Range: Shows the average electric driving range of vehicles.
4. Year-wise Adoption: Helps identify changes in EV population across model years.
5. Geographical Distribution: Identifies regional differences in EV population.
6. Manufacturer Comparison: Highlights manufacturers with higher vehicle representation.
7. CAFV Eligibility: Shows the distribution of vehicles across eligibility categories.
8. Popular Models: Helps identify vehicle models with larger representation.

## Project Conclusion
This project successfully transforms electric vehicle population data into an interactive Tableau dashboard.

By using calculated fields, KPIs, filters, parameters, geographical maps and different chart types, we analysed EV populations across manufacturers, models, states and model years.

The dashboard provides a clear overview of electric vehicle distribution, BEV and PHEV contributions, average electric range and CAFV eligibility.

Overall, this project demonstrates how Tableau can be used to convert raw data into meaningful visual insights that help stakeholders understand trends, compare categories and make informed business decisions.

## Final Client Requirements Checklist

All client requirements have been implemented successfully.

| Requirement | Implementation Status |
|---|---|
| Total Vehicles | 🟢 **DONE** |
| Average Electric Range | 🟢 **DONE** |
| Total BEV and Percentage | 🟢 **DONE** |
| Total PHEV and Percentage | 🟢 **DONE** |
| Vehicles by Model Year | 🟢 **DONE** |
| Vehicles by State | 🟢 **DONE** |
| Top 10 Vehicles by Make | 🟢 **DONE** |
| Vehicles by CAFV Eligibility | 🟢 **DONE** |
| Top 10 Vehicles by Model | 🟢 **DONE** |

### Project Outcome: 
The dashboard successfully presents key insights into Electric Vehicle (EV) population, adoption trends, vehicle types, electric range, geographical distribution, manufacturers, models, and CAFV eligibility. It provides an interactive view of the data, making it easier to explore patterns and understand the EV market.




## Author - Tushar Sharma

Welcome to my portfolio project repository.

This project is part of my Data Analytics portfolio and reflects my passion for transforming raw data into meaningful insights that support informed decision-making. Through my projects, I focus on solving real-world business problems by analyzing data, identifying trends, and presenting actionable insights.

Each project is designed to strengthen my analytical thinking, problem-solving abilities, and technical skills while working with practical business scenarios. I enjoy exploring datasets, understanding the story behind the data, and converting complex information into clear and valuable business insights.

To achieve this, I utilize industry-relevant tools and technologies, including:

- Microsoft Excel
- Power BI
- Tableau
- SQL
- Python

My goal is to continuously improve my expertise in data analytics, business intelligence, data cleaning, data exploration, dashboard development, reporting, and data visualization while building projects that demonstrate both technical proficiency and business understanding.


This portfolio represents my ongoing learning journey and commitment to becoming a skilled Data Analyst. Every project contributes to expanding my knowledge, refining my analytical approach, and gaining hands-on experience with real-world data.

### Connect With Me

📧 **Email:** tusharsharma.officially@gmail.com
🔗 **LinkedIn:** www.linkedin.com/in/heistushar

I am always open to connecting with fellow data professionals, recruiters, hiring managers, and analytics enthusiasts. Whether you would like to discuss a project, share feedback, exchange ideas, or explore collaboration opportunities, I would be happy to connect.

