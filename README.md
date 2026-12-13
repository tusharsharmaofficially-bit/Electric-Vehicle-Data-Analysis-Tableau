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
