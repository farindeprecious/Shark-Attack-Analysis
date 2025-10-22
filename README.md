# 🦈 Shark Attack Analysis  
## Table of Content
- [Introduction](#introduction)
- [Problem Statement](#problem-statement)
- [Data Sourcing](#data-sourcing)
- [Data Trandformation](#data-transformation)
- [Key Metrics and Measures](#key-metrics-and-measures)
- [Analysis and Visualization](#analysis-and-visualization)
- [Insights Summary](#insights-summary)
- [Conclusion and Recommendations](#conclusion-and-recommendations)
- [Dashboard Preview](#dashboard-preview)
- [Tools and Skills Applied](#tools-and-skills-applied)
- [Project Context](#project-context)
- [Author](#author)

## Introduction  
The **Shark Attack Analysis Project** explores over a century of shark attack data, providing meaningful insights into patterns, frequency, and geographic distribution of shark-related incidents worldwide.  
This project was developed as part of the **Digitaley Drive Bootcamp**, leveraging Power BI skills in data cleaning, transformation, and visualization to deliver actionable insights that inform safety awareness and decision-making.

---

## Problem Statement  
Shark attacks have been reported globally for over 100 years, with varying frequency across locations, times, and victim activities.  
The goal of this analysis is to:  
- Identify long-term trends in shark attack frequency.  
- Discover the most affected countries and regions.  
- Examine which activities and times of day are most prone to attacks.  
- Understand the most commonly affected body parts and shark species involved.  

This analysis aims to aid stakeholders in drawing meaningful insights and making informed decisions about marine safety.

---

## Data Sourcing  
The dataset used for this project contains reported shark attacks over the last 100 years.  
The data includes fields such as:  
- **Date and Time of Attack**  
- **Country and Location (City)**  
- **Victim’s Age, Gender, and Activity**  
- **Injury Description**  
- **Shark Species**  
- **Fatality Status (Yes/No)**  

The dataset was provided as part of the **Digitaley Drive Bootcamp** project materials.

---

## Data Transformation  
The dataset was loaded and cleaned in **Power Query** due to its messy nature.  
Key steps included:  
1. **Row-by-row data cleaning** to fix inconsistent entries.  
2. **Conditional Columns Creation**:
   - **Body Parts:** Extracted affected body parts from the bulky *Injury* column using conditional logic.  
   - **Shark Species:** Extracted key species names from the *Species* column.  
3. **Null and Error Handling:**  
   - Replaced missing values where possible.  
   - Removed or filtered out error rows to ensure accuracy.  
4. **Created Calculated Columns in DAX:**  
   - **Age Group:** Categorized victims as:  
     - Child, Young Adult, Adult, Elderly, Senior  
   - **Time Category:** Categorized attack times as:  
     - Morning, Afternoon, Evening, Night  
5. **Calendar Table Creation:** Extracted and derived **Year** for annual trend analysis.  

These transformations ensured a structured, reliable dataset for visualization and insight generation.

---

## Key Metrics and Measures  
The following KPIs were calculated using DAX in Power BI:  
- **Number of Countries:** 80  
- **Number of Shark Species:** 1,878  
- **Average Victim Age:** 24.25  

These metrics form the foundation for assessing geographic and demographic trends in shark attacks.

---

## Analysis and Visualization  

### 1. **Number of Shark Attacks by Time Category**  
- **Chart Type:** Stacked Bar Chart  
- **Insight:** Most attacks occurred in the **afternoon**, while the **night** recorded the fewest.  

---

### 2. **Number of Shark Attacks by Activity**  
- **Chart Type:** Stacked Column Chart  
- **Insight:** Attacks occurred **most frequently during surfing**, while **standing** recorded the least number of attacks.  

---

### 3. **Number of Shark Attacks by Country and City**  
- **Chart Type:** Metric (Card) with Drill-Down  
- **Insight:**  
  - The **USA** recorded the highest number of attacks, followed by **Australia**, **South Africa**, **Reunion**, **Bahamas**, and **New Zealand**.  
  - Each country’s metric further breaks down into its **most affected cities**, giving location-level insight.  

---

### 4. **Number of Shark Attacks Annually (1900–2020)**  
- **Chart Type:** Line Chart  
- **Insight:**  
  - Minimal attacks were recorded between **1900 and 1956**.  
  - A steady rise occurred from **1956 to 1962**, followed by a brief dip until **1973**.  
  - A significant increase continued until **2017**, with a sharp dip thereafter till **2020**.  

---

### 5. **Number of Shark Attacks by Body Part Injured**  
- **Chart Type:** Stacked Column Chart  
- **Insight:** The **foot** was the most attacked body part, followed by the **leg**.  

---

### 6. **Number of Shark Attacks by Shark Species**  
- **Chart Type:** Stacked Bar Chart  
- **Insight:**  
  - **Other species** accounted for the majority of attacks, followed closely by the **White Shark**.  

---

### 7. **Slicers Used**  
Interactive filters were added for better user exploration:  
- **Age Group**  
- **Sex**  
- **Fatality (Yes/No)**  

---

## Insights Summary  
From the visual analysis, the following key findings emerged:  
- Shark attacks are **more frequent during the afternoon**.  
- **Surfing and swimming** are the most common activities during attacks.  
- The **USA**, **Australia**, and **South Africa** top the list of most affected countries.  
- The **foot** and **leg** are the most targeted body parts.  
- The **White Shark** remains one of the most aggressive species recorded.  

---

## Conclusion and Recommendations  
This project highlights that shark attacks have shown a steady rise over the decades, with particular countries and times of day being more prone to incidents.  
To mitigate future risks:  
- **Public awareness campaigns** should focus on high-risk areas and times.  
- **Safety protocols** for surfers and divers should be enforced in coastal regions.  
- **Further research** could integrate environmental data (like sea temperature) to predict attack likelihood.  

---

## Dashboard Preview  
**Pictorial Representation of the Dashboard:**  




<img width="967" height="531" alt="shark attack analysis dashboard" src="https://github.com/user-attachments/assets/bcd81eef-1c17-4f5c-915e-da4c9d77482e" />


---

## Tools and Skills Applied  
- **Power Query** — for data cleaning and transformation  
- **DAX** — for calculated columns and KPIs  
- **Power BI** — for visualization and insight generation  
- **Data Modeling** — for building relationships between tables  
- **Critical Thinking** — for actionable insight extraction  

---

## Project Context  
This project was completed as part of the **Digitaley Drive Bootcamp**, designed to test and enhance analytical thinking and Power BI skills through real-world datasets.

---

### Author  
**Jesudunmola Farinde**  
Data Analyst | Power BI Enthusiast | Digitaley Drive Participant  

---

