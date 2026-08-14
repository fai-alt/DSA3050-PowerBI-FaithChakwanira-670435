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
# 4. Data Preparation and Transformation

Power Query was used to prepare the dataset before analysis.

The main transformations included:

Reviewing and correcting data types
Checking the structure of the dataset
Reviewing missing values
Checking duplicate records
Preparing date and time fields
Creating the Crime Period field
Preparing categorical and numerical variables for analysis

The Crime Period field was created to make the crime-hour information easier to interpret. Crime hours were grouped into meaningful periods such as morning, afternoon, evening and night.

These transformations made the data more suitable for analysis and visualization.
<img width="369" height="778" alt="Applied_steps" src="https://github.com/user-attachments/assets/a794cb61-dac8-4971-a5ff-19dc1c213ded" />


# 5. Data Modelling

The Power BI model was structured around the main crime fact table:

FactCrime

A separate date dimension:

DimDate

was also created to support time-based analysis.

The model allows crime records to be analyzed using date-related attributes such as:

Day
Month
Year
Day of Week

The relationship between the tables allows filtering and time-based analysis to work consistently throughout the dashboard.

<img width="1032" height="936" alt="model_view" src="https://github.com/user-attachments/assets/cab5cf06-f9f9-4fcc-a20c-2fd64a9f3bc9" />

# 6. DAX Measures

DAX was used to create measures that support the business questions and dashboard analysis.

The main calculations include:

Total Crimes
Total Arrests
Arrest Rate
Domestic Crimes
Domestic Crime Rate

These measures allow the dashboard to calculate KPIs dynamically and respond to filters selected by the user.

For example, the Arrest Rate helps answer the question of what proportion of reported crime incidents resulted in an arrest.

The DAX measures were created based on the analytical objectives rather than simply adding calculations that were not required for the analysis.


# 7. Dashboard Design

The final Power BI report contains three main dashboard pages.

The pages were designed to tell a progressive analytical story:

Page 1 — What is happening?

↓

Page 2 — Where is it happening?

↓

Page 3 — What patterns can we identify?

The dashboards use different visualizations rather than repeatedly displaying the same information.

# 8. Dashboard Page 1 — Crime Overview

The first dashboard provides an executive overview of Chicago crime activity.

It focuses on the overall situation and provides high-level KPIs and visualizations.

The page helps answer:

How much crime was reported?
How many arrests were recorded?
What is the arrest rate?
What proportion of crime is domestic?
How does crime vary over time?
Which crime periods show greater activity?
Dashboard Screenshot
<img width="1320" height="790" alt="crime_overview_dashboard" src="https://github.com/user-attachments/assets/37759fee-79f4-472a-a2f6-5a69f62c3338" />


Figure 1: Crime Overview Dashboard

# 9. Dashboard Page 2 — Arrest and Regional Analysis
Purpose

Page 2 focuses on arrest analysis and regional differences in crime activity.

This page combines information about arrests with geographical information to investigate whether crime and arrest activity differ across police districts.

Arrest Analysis

Arrest analysis examines the number and proportion of reported crime incidents that resulted in an arrest.

The analysis uses measures such as:

Total Crimes
Total Arrests
Arrest Rate

The Arrest Rate provides a more meaningful comparison than simply looking at the number of arrests because districts or crime categories can have different levels of total crime.

The analysis helps answer:

How many reported crimes resulted in an arrest?
What is the overall arrest rate?
How does arrest activity differ across areas?
How does arrest activity compare with overall crime volume?
Regional / District Analysis

The regional analysis examines differences in crime activity between police districts.

It helps identify:

Districts with higher crime activity.
Districts with lower crime activity.
Differences in crime patterns between geographical areas.
Areas that may require further investigation.

Combining arrest and regional information makes it possible to compare not only where crime occurs, but also how arrest activity differs between areas.

Main Questions Answered
Which districts have higher crime activity?
Which districts have higher arrest activity?
How does the arrest rate differ across districts?
Are areas with higher crime also associated with higher arrest activity?
Which districts may require further investigation?
Dashboard Screenshot
<img width="1336" height="723" alt="crime_arrest_analysis" src="https://github.com/user-attachments/assets/6d9474c7-4341-457d-99ec-6a1876c0fee9" />


# 10. Dashboard Page 3 — Advanced / Diagnostic Analysis

The third dashboard provides deeper analysis of crime patterns.

It focuses on relationships and comparisons that go beyond simply showing total crime counts.

The page helps answer:

What proportion of crime is domestic versus non-domestic?
How does crime composition differ between areas?
Which combinations of district and crime period show higher activity?
What patterns can be identified from the data?
Which areas or patterns may require further attention?

This page provides a more detailed analytical view of the factors associated with crime activity.

Dashboard Screenshot
<img width="1389" height="818" alt="Diagnostic Analysis Dashboard" src="https://github.com/user-attachments/assets/e9024898-fbb1-4f4a-a19d-9290c6508476" />



Figure 3: Advanced / Diagnostic Analysis Dashboard

# 11. Interactivity

The report was designed to be interactive rather than static.

The dashboard includes features such as:

Slicers

Users can filter the analysis based on available dimensions such as district, crime type and time-related information.

Cross-Filtering

Selecting a category in one visual can update other visuals, allowing users to explore relationships between variables.

Drill-Through

A district-level drill-through page allows users to move from a general analysis into a more detailed view of a selected district.

Custom Tooltip

A custom tooltip provides additional information when the user hovers over a district without requiring another full visual on the main dashboard.

The tooltip provides additional measures such as:

Total Crimes
Total Arrests
Arrest Rate
Navigation

Navigation buttons allow users to move between the different dashboard pages more easily.

# 12. Dashboard Story

The report follows a logical analytical story.

Page 1 — Overview

The user first understands the overall crime situation.

Page 2 — Location

The user then investigates where crime is occurring and compares police districts and geographical areas.

Page 3 — Deeper Analysis

Finally, the user investigates deeper patterns and relationships in the crime data.

This allows the report to move from:

Overview → Location → Deeper Analysis

rather than presenting unrelated charts.

# 13. Key Insights

The dashboard allows users to identify several important patterns.

The analysis shows that:

Crime is not evenly distributed across all police districts.
Crime activity varies across different periods of the day.
Arrests represent only a proportion of total reported crime.
Domestic crime represents a measurable proportion of reported incidents.
Some geographical areas have higher levels of reported crime than others.
Combining district, time and crime characteristics provides a deeper understanding of crime patterns.
Interactive filtering allows users to investigate specific areas and crime characteristics.

The exact values can change depending on the filters selected by the user, allowing the dashboard to support further exploration.

# 14. Conclusion

The Chicago Crime 2024 Power BI project demonstrates the complete Business Intelligence workflow from raw data to interactive analysis.

Power Query was used to prepare and transform the data, Power BI modelling was used to organize the data, DAX was used to create analytical measures, and interactive visualizations were used to communicate the findings.

The final dashboard consists of three analytical pages:

Crime Overview
Regional and Geographical Analysis
Advanced / Diagnostic Analysis

Together, the dashboards provide an interactive solution for understanding crime volume, time patterns, geographical differences, arrest activity and domestic crime patterns.

The project demonstrates how Business Intelligence tools can transform raw crime data into information that can support analysis and decision-making.
