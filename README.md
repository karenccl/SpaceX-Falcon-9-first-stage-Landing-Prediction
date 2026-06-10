# SpaceX Falcon 9 First Stage Landing Prediction

## Overview
This repository contains my capstone project for the Coursera/[IBM Data Science Professional Certificate](https://www.coursera.org/professional-certificates/ibm-data-science). The project analyzes SpaceX Falcon 9 launch data and builds a machine learning model to predict whether the first stage will land successfully.

## Business Problem
SpaceX is able to reduce launch costs because the Falcon 9 first stage can be reused. Predicting landing success helps estimate launch cost competitiveness and supports data-driven decision-making for a competing company.

## Project Workflow
This project follows the main stages of the capstone:

1. Data collection using an API
2. Web scraping for additional launch information
3. Data wrangling and preprocessing
4. Exploratory data analysis using SQL
5. Exploratory data visualization
6. Launch site location analysis with maps
7. Interactive dashboard development
8. Machine learning prediction of landing success

## Repository Structure
```text
SpaceX-Falcon-9-first-stage-Landing-Prediction/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── raw/
│   │   └── spacex_web_scraped.csv
│   └── processed/
│       ├── dataset_part_2.csv
│       └── dataset_part_3.csv
│
├── notebooks/
│   ├── 01_data_collection_api.ipynb
│   ├── 02_web_scraping.ipynb
│   ├── 03_data_wrangling.ipynb
│   ├── 04_eda_sql.ipynb
│   ├── 05_eda_visualization.ipynb
│   ├── 06_launch_site_location.ipynb
│   └── 07_machine_learning_prediction.ipynb
│
└── dashboard/
    └── space_dash.py

```

## Files
- `notebooks/01_data_collection_api.ipynb` – Collects launch data from the SpaceX API.
- `notebooks/02_web_scraping.ipynb` – Scrapes additional launch data from the web.
- `notebooks/03_data_wrangling.ipynb` – Cleans and prepares the dataset.
- `notebooks/04_eda_sql.ipynb` – Explores the dataset using SQL queries.
- `notebooks/05_eda_visualization.ipynb` – Visualizes relationships and trends in the data.
- `notebooks/06_launch_site_location.ipynb` – Examines launch site locations using geospatial mapping.
- `notebooks/07_machine_learning_prediction.ipynb` – Builds and evaluates classification models for landing prediction.
- `dashboard/space_dash.py` – Interactive dashboard for visual exploration.
- `data/raw/` – Raw collected data.
- `data/processed/` – Cleaned datasets used for analysis and modeling.
- `reports/` – Final presentation materials.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly / Dash
- Folium
- Scikit-learn
- SQLite
- Jupyter Notebook

## Key Question
Can we predict whether the Falcon 9 first stage will land successfully using launch data and engineering-related features?

## Results
This project explores the factors associated with successful Falcon 9 first-stage landings and applies classification models to predict landing outcomes. The final analysis includes data preparation, exploratory analysis, visual analytics, and predictive modeling.

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/karenccl/SpaceX-Falcon-9-first-stage-Landing-Prediction.git
   ```

2. Move into the project folder:
   ```bash
   cd SpaceX-Falcon-9-first-stage-Landing-Prediction
   ```

3. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebooks in Jupyter Notebook or JupyterLab.

5. Run the dashboard app if needed:
   ```bash
   python dashboard/space_dash.py
   ```

## Course Information
This project was completed as part of the [**Applied Data Science Capstone**](https://www.coursera.org/learn/applied-data-science-capstone) course on Coursera.

## Acknowledgments
Thanks to Coursera, IBM Skills Network, and the course instructors for the project framework and learning materials.

## Note
This repository is intended for educational and portfolio purposes.
