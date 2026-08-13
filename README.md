# DSA3050-PowerBI-FaithChakwanira-670435
Power BI Business Intelligence solution analyzing 2024 Chicago crime data — Power Query cleaning, star-schema modelling, 15+ DAX measures, and a 3-page interactive dashboard exploring crime patterns, arrest rates, and district-level trends. DSA 3050A end-semester practical
# DSA 3050A — Business Intelligence & Data Visualization

## Chicago Crime Intelligence Dashboard — 2024

**Student:** Faith Chakwanira
**Registration Number:** 670435
**Course:** DSA 3050A — Business Intelligence & Data Visualization
**Software:** Microsoft Power BI Desktop
**Dataset:** Chicago Crimes — 2024
**Dataset Source:** City of Chicago Data Portal / Chicago Police Department

---

## 1. Project Overview

This project develops a Business Intelligence solution using Microsoft Power BI to analyze reported crime incidents in Chicago during 2024.

The project follows the complete Business Intelligence process from data acquisition and preparation to data modelling, DAX calculations, dashboard development, and interpretation of results.

The main objective is to transform raw crime data into an interactive dashboard that can help users understand crime patterns according to time, crime type, location, police district, domestic status, and arrest outcomes.

The project workflow is:

**Dataset → Power Query → Data Model → DAX → Dashboard → Business Insights**

---

# 2. Dataset Selection and Understanding

## 2.1 Dataset Source

The dataset used in this project is **Chicago Crimes — 2024**, obtained from the **City of Chicago Data Portal** and provided by the **Chicago Police Department**.

The dataset contains reported crime incidents recorded in Chicago during 2024.

The dataset was selected from an official government open-data source because it provides real-world data that is suitable for Business Intelligence analysis.

---

## 2.2 What the Dataset Represents

The Chicago Crimes — 2024 dataset contains records of reported crime incidents that occurred in the City of Chicago during 2024.

Each record represents a reported crime incident and contains information relating to the date and time of the incident, type of crime, description of the crime, location, police district, arrest status, and domestic status.

The dataset therefore provides an opportunity to investigate crime patterns from different perspectives, including:

* Crime type
* Time
* Geographic location
* Police district
* Location type
* Arrest outcomes
* Domestic and non-domestic incidents

---

## 2.3 Why This Dataset Was Selected

The dataset was selected for the following reasons:

1. **It is real-world data.**
   The data comes from an official government open-data source and represents actual reported crime incidents.

2. **It is sufficiently large for Business Intelligence analysis.**
   The dataset contains substantially more than the examination's preferred minimum of 20,000 records.

3. **It contains different types of variables.**
   The dataset contains numerical, categorical, date/time, geographic, and Boolean-type information.

4. **It supports multiple dimensions of analysis.**
   Crime can be analyzed by type, time, location, police district, arrest status, and domestic status.

5. **It provides opportunities for data cleaning and transformation.**
   The raw dataset contains fields that can be examined and transformed using Power Query.

6. **It supports data modelling and DAX analysis.**
   The dataset can be used to develop meaningful measures, KPIs, dimensions, and relationships.

7. **It can support meaningful dashboards.**
   The data can be used to identify crime patterns, locations with high numbers of incidents, trends over time, and differences in arrest outcomes.

---

## 2.4 Main Variables

The main variables available in the dataset include:

| Variable             | Description                                          | General Data Type    |
| -------------------- | ---------------------------------------------------- | -------------------- |
| ID                   | Unique identifier for a crime record                 | Numerical/Identifier |
| Case Number          | Police case identifier                               | Categorical          |
| Date                 | Date and time of the crime incident                  | Date/Time            |
| Block                | General block or location of the incident            | Categorical          |
| IUCR                 | Illinois Uniform Crime Reporting classification code | Categorical          |
| Primary Type         | Main category of the reported crime                  | Categorical          |
| Description          | Detailed description of the crime                    | Categorical          |
| Location Description | Description of where the crime occurred              | Categorical          |
| Arrest               | Indicates whether an arrest was made                 | Boolean              |
| Domestic             | Indicates whether the incident was domestic-related  | Boolean              |
| Beat                 | Police beat where the incident occurred              | Categorical          |
| District             | Police district where the incident occurred          | Categorical          |
| Ward                 | Political ward associated with the incident          | Categorical          |
| Community Area       | Chicago community area associated with the incident  | Categorical          |
| Latitude             | Geographic latitude of the incident                  | Numerical            |
| Longitude            | Geographic longitude of the incident                 | Numerical            |

The exact data types and data quality of these fields will be reviewed and confirmed during the Power Query stage.

---

# 3. Business / Analytical Problem

Crime data can contain a large amount of information that is difficult to understand by simply viewing the raw records.

The analytical problem addressed by this project is:

> **How can reported crime incidents in Chicago during 2024 be analyzed using Business Intelligence techniques to identify important patterns in crime type, time, location, police district, domestic status, and arrest outcomes?**

The Power BI solution will transform the raw dataset into interactive dashboards that make it easier to identify areas and crime categories that require attention.

The analysis will focus on understanding what happened, where it happened, how crime patterns changed, and which areas or crime categories require further attention.

---

# 4. Analytical Objectives

The project aims to:

* Identify the most common types of reported crimes.
* Examine how crime incidents vary over time.
* Identify areas and police districts with high numbers of reported crimes.
* Analyze arrest outcomes across different crime categories.
* Compare domestic and non-domestic crime incidents.
* Analyze crime according to location type.
* Identify important patterns that may require further attention.
* Present the findings through interactive Power BI dashboards.

---

# 5. Analytical Questions

The Power BI solution will attempt to answer the following questions:

### Question 1

What are the most common crime types reported in Chicago during 2024?

### Question 2

How did reported crime incidents change over time during 2024?

### Question 3

Which police districts or geographic areas recorded the highest number of reported crimes?

### Question 4

Which crime types have the highest and lowest arrest rates?

### Question 5

How do domestic and non-domestic crime incidents differ in frequency and distribution?

### Question 6

Which types of locations have the highest number of reported crime incidents?

### Question 7

Which crime categories contribute the most to the total number of reported incidents?

### Question 8

Which areas and crime categories require the greatest attention based on crime frequency and arrest outcomes?

---

# 6. Key Performance Indicators

The project will develop relevant KPIs using DAX after the data has been cleaned and modelled.

Potential KPIs include:

* Total Reported Crimes
* Total Arrests
* Arrest Rate (%)
* Domestic Crime Rate (%)
* Average Crimes per Day

The final measures will be determined after examining the data and completing the Power Query and data modelling stages.

---

# 7. Project Development Process

The project will be developed through the following stages:

### Stage 1 — Dataset

Acquire and understand the Chicago Crimes — 2024 dataset.

### Stage 2 — Power Query

Clean and transform the raw dataset by addressing data quality issues and preparing the data for analysis.

### Stage 3 — Data Modelling

Develop an appropriate analytical data model with suitable fact and dimension tables and relationships.

### Stage 4 — DAX

Develop meaningful DAX measures and KPIs for business analysis.

### Stage 5 — Dashboard Development

Develop at least three interactive Power BI report pages:

1. **Executive Overview**
2. **Detailed Crime Analysis**
3. **Advanced / Diagnostic Analysis**

### Stage 6 — Business Insights

Interpret the results and identify meaningful patterns and areas requiring attention.

### Stage 7 — Documentation

Document the complete development process and provide screenshots showing important stages of the project.

---

# 8. Repository Structure

```text
DSA3050-PowerBI-FaithChakwanira-670435/
│
├── README.md
│
├── Dataset/
│   └── Crimes_-_2024_20260813.csv.xlsx
│
├── powerbi/
│   └── DSA3050_FaithChakwanira.pbix
│
├── screenshots/
│   ├── 01_raw_data.png
│   ├── 02_power_query.png
│   ├── 03_model.png
│   ├── 04_dashboard_overview.png
│   ├── 05_dashboard_analysis.png
│   └── 06_dashboard_insights.png
│
└── documentation/
    ├── power_query_documentation.md
    ├── data_model_documentation.md
    ├── dax_documentation.md
    └── business_insights.md
```

---

## 9. Project Status

| Component             | Status      |
| --------------------- | ----------- |
| Dataset Selection     | Completed   |
| Dataset Acquisition   | Completed   |
| Dataset Understanding | Completed   |
| Power Query           | Pending     |
| Data Modelling        | Pending     |
| DAX Measures          | Pending     |
| Dashboard Development | Pending     |
| Business Insights     | Pending     |
| Screenshots           | In Progress |
| Documentation         | In Progress |
| GitHub Repository     | In Progress |

---

## 10. Conclusion

This project will use Microsoft Power BI to transform the Chicago Crimes — 2024 dataset into a complete Business Intelligence solution.

The analysis will move from raw data preparation to data modelling, DAX calculations, interactive dashboards, and business interpretation. The final solution will provide a clear view of crime patterns and help identify important trends, locations, crime categories, and arrest outcomes.
