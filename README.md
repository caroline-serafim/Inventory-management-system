# Intelligent Inventory Management System 📦📊

## Project Overview

This project aims to explore how historical market behavior and Machine Learning techniques can contribute to more accurate demand forecasting and better inventory management decisions.
Using the Walmart Sales Forecast dataset, publicly available on Kaggle, the project investigates historical retail sales patterns to understand how past demand behavior can be used to anticipate future demand in a realistic business context.
Starting with the application of an algorithm for sales forecasting, the resulting demand scenarios will serve as inputs for the generation of fictional products, applying inventory management and Sales and Operations Planning (S&OP) concepts, including replenishment strategies, reorder points, and minimum stock levels. 
This approach will allow an investigation into how ML based sales forecast can influence operational decisions and support inventory management strategies.
The main goal is to consolidate existing knowledge, develop new technical skills, and demonstrate the ability to approach real-world data challenges through an end-to-end practical project.

## Business Problem
Inventory management decisions are inherently dependent on the ability to anticipate future demand. However, demand is not static: it is influenced by trends, seasonality, market behavior, and other factors that introduce variability and uncertainty into supply chain operations.
This raises an important question: **How can historical market behavior help predict future demand, and how can these insights improve inventory management decisions?**
This project investigates the application of Machine Learning algorithms to identify historical demand patterns and generate forecasts that better reflect market behavior. These forecasts can then serve as inputs for inventory planning decisions, supporting the definition of more appropriate minimum stock levels and reorder points while helping mitigate the risks of overstocking, stockouts, and inefficient replenishment decisions.

## Project Objectives

- **Data Engineering:** Build data preparation workflows, including data cleaning, transformation, validation, and storage.
- **Exploratory Data Analysis:** Investigate historical sales behavior, identify trends, seasonality, patterns, and potential data quality issues.
- **Demand Forecasting:** Develop, compare, and evaluate Machine Learning models to identify suitable forecasting approaches based on the dataset's characteristics.
- **Inventory Planning & Control:** Explore the application of S&OP management concepts, including ABC analysis, replenishment strategies, reorder points, and minimum stock levels.

## Dataset

This project uses the Walmart Sales Forecast dataset, publicly available on Kaggle.
The dataset provides historical weekly sales data from Walmart stores, along with additional information that may help explain variations in sales behavior.
The project focuses on two files from the original dataset:
- train.csv: Contains historical weekly sales records, including store and department identifiers, dates, holiday indicators, and weekly sales
- features.csv: Provides additional information associated with stores and dates, including temperature, fuel prices, Consumer Price Index (CPI), unemployment rates, and markdown data.

**Considerations**

The dataset does not directly include inventory related and product level data. Therefore, all product level information used in the project will be simulated.

Historical demand patterns identified at the department level will serve as a basis for generating fictional product portfolios and distributing demand across individual products. This simulation will incorporate inventory management and S&OP concepts.

## Methodology

The project will be developed incrementally, following a data-driven approach. Its scope and implementation strategies may evolve as the project progresses and new insights emerge.

**Phase 1 — Data Understanding & Initial Cleaning (completed)**
- Explore the raw dataset and understand its structure.
- Investigate missing values, duplicates, and data inconsistencies.
- Identify missing weeks and irregularities in the time series.
- Perform initial data cleaning and document the treatment decisions.

**Phase 2 — Exploratory Data Analysis (in progress)**
- Investigate sales behavior and statistical distributions.
- Analyze trends, seasonality, and temporal patterns.
- Explore demand characteristics across stores and departments.
- Identify relevant insights to guide data preparation and model development.

**Phase 3 — Data Preparation & Machine Learning**
- Define the final dataset structure and data preparation procedures.
- Perform feature engineering and prepare data for modeling.
- Develop and evaluate demand forecasting models.
- Analyze forecasting results and compare approaches.

**Phase 4 — AI-Assisted Demand Allocation & Synthetic Product Modeling**
- Explore AI applications to generate fictional product catalogs and product hierarchies.
- Investigate approaches to distribute forecasted demand across departments, product lines, and synthetic products.
- Apply business rules and inventory planning concepts to structure demand allocation scenarios.

**Phase 5 — Inventory Planning & Optimization**
- Explore S&OP concepts in the context of demand and inventory planning.
- Use the generated demand scenarios to investigate inventory requirements.
- Explore reorder point, minimum stock, and replenishment strategies.

## Technologies & Tools

The project currently uses the following technologies and tools:
- **Programming Languages:** Python, SQL
- **Data Manipulation & Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Database:** SQLite
- **Development Environment:** Jupyter Notebook
- **Version Control:** Git and GitHub

Machine Learning
Machine Learning algorithms and libraries are yet to be defined.

