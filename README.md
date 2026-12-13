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
