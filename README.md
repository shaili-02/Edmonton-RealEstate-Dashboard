# Edmonton-RealEstate-Dashboard

## Project Overview
This project addresses the challenge of structural inconsistencies in real estate datasets that often undermine predictive accuracy. Using 25 years of Edmonton housing data (515k+ records), I developed an end-to-end pipeline to reconcile fragmented property histories and forecast market trends.

The core of this work focuses on **Data Integrity** resolving administrative shifts like "LINC identifier drift" and neighborhood renaming to build a reliable foundation for machine learning.

## Key Technical Achievements
* **Advanced Data Engineering:** Built an 8-stage ETL pipeline to transform 515,122 raw records into a modeling-ready dataset, successfully resolving **234,000+ instances of LINC drift**.
* **Machine Learning & Accuracy:** Implemented a **Gradient Boosting** model that achieved a **3.92% MAPE** (Mean Absolute Percentage Error), with 83% of price predictions falling within 5% of actual values.
* **Time-Series Forecasting:** Developed a **SARIMA(2,1,2)(1,1,1,12)** model to project market trends through 2026, identifying a projected peak of ~$448k.
* **Market Insights:** Discovered that **99.5% of Edmonton transactions are macro-driven**, confirming that interest rate shifts act as the primary price ceiling for local real estate.

## The Interactive Dashboard
While the backend handles the engineering, the **Power BI Dashboard** provides the stakeholder interface:
* **Market Health KPIs:** Real-time tracking of Inventory, Average Price, and Sales velocity.
* **Geospatial Mapping:** Neighborhood-level price distribution analysis.
* **Investment Alpha:** Identification of properties where structural value exceeds macro trends (Price Ratio > 1.25).

## Tech Stack
* **Languages:** Python (Pandas, Scikit-Learn, Statsmodels)
* **BI Tools:** Power BI, Power Query (M), DAX
* **Methods:** SARIMA Forecasting, Gradient Boosting, AIC Grid Search, ETL Pipeline Design
* 
## Data Source & Privacy
The data used in this project was provided by an academic partner for analysis purposes. 
* **Status:** Proprietary / Private.
* **Note:** To maintain data privacy and comply with academic guidelines, the raw data files are not included in this repository. The dashboard serves as a showcase of data modeling and visualization capabilities.

## How to View
1. Download the `Edmonton-RealEstate-Dashboard.pbit` file.
2. Open the file using **Power BI Desktop**.
3. *Note: As the underlying data source is private, visualizations represent a snapshot of the analysis performed during the project.*

---
Created as part of a Real Estate Analytics study.

<img width="1282" height="722" alt="page5" src="https://github.com/user-attachments/assets/15b9b88a-2bf7-4e12-bf67-ae44fd0e86f8" />
<img width="1281" height="723" alt="page4" src="https://github.com/user-attachments/assets/f8b5b7fb-a175-4edc-aef2-bd97b7ecf8a5" />
<img width="1280" height="720" alt="page3" src="https://github.com/user-attachments/assets/182f993d-33de-4c9c-89ef-b397e394ef1d" />
<img width="1282" height="726" alt="page2" src="https://github.com/user-attachments/assets/fc3f48e8-59c9-43bc-8cc0-e641a69987e3" />
<img width="1286" height="725" alt="Page1" src="https://github.com/user-attachments/assets/029cfa9d-95f9-4f5b-b780-5fa2d979f7c8" />
