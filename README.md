# COVID-19 in India: Cases and Vaccination Analysis

Exploratory analysis and visualisation of state-wise COVID-19 cases and vaccination data for India.

## Data

- `covid_19_india.csv`: daily confirmed, cured and death counts by state
- `covid_vaccine_statewise.csv`: daily vaccination figures by state

Source: [COVID-19 in India on Kaggle](https://www.kaggle.com/datasets/sudalairajkumar/covid19-in-india)

## What the notebook does

1. Cleans the case data and calculates active cases
2. Compares recovery and mortality rates by state
3. Charts the states with the most active cases (at peak) and deaths
4. Tracks active cases over time in five states
5. Compares vaccination by gender and by state

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Plotly

## How to run

1. Put both CSV files in the same folder as the notebook.
2. Run `pip install -r requirements.txt`
3. Open `Covid Data Analysis.ipynb` in Jupyter and run all cells.
