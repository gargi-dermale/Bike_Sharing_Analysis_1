# Bike Sharing Analysis

Exploratory analysis of Seoul bike rentals from December 2017 to November 2018. The notebook checks the hourly records, then compares rentals by time of day, season, and rain.

- [SBA.ipynb](SBA.ipynb) contains the analysis and charts.
- [Executive Summary.pdf](Executive%20Summary.pdf) summarizes the findings and operating recommendations.

## Run the notebook

Use Python 3.11 or later. From the repository folder, open `SBA.ipynb` in JupyterLab and run all cells.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab SBA.ipynb
```

## Dataset

Easwaramoorthy, S. (2020). *Seoul Bike Sharing Demand* [Dataset]. UCI Machine Learning Repository. [Dataset record](https://doi.org/10.24432/C5F62R) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

`Seoul Bike Data.csv` is the original UCI CSV with its filename changed. The analysis follows the exploratory workflow of [Churn_Analysis_1](https://github.com/gargi-dermale/Churn_Analysis_1).
