# DataCamp Projects

A collection of independent DataCamp practice projects focused on exploring datasets with Python, pandas, and data visualization. Most projects are Jupyter notebooks, with each project and its supporting data kept in its own folder.

## Projects

| Project | Notebook | What it explores | Data |
| --- | --- | --- | --- |
| Crime in Los Angeles | [Analyzing Crime in Los Angeles](<Python/Crime in Los Angeles/Analyzing_Crime_in_Los_Angeles.ipynb>) | Crime patterns by time and victim age in Los Angeles | The notebook expects `crimes.csv`, which is not currently included in this repository. |
| Electric Vehicle Charging Trends | [Inspecting Electric Vehicle Charging Trends](<Python/Electric Vehicle Charging Trends/Inspecting_Electric_Vehicle_Charging_Trends.ipynb>) | EV sales and public and private charging infrastructure | `ev_sales.csv`, `private_ev_charging.csv`, and `public_ev_charging.csv` are included beside the notebook. |
| Netflix Movies | [Investigating Netflix Movies](<Python/Netflix Movies/Investigating_Netflix_Movies.ipynb>) | Netflix movie data, including movie durations in the 1990s | `netflix_data.csv` is included beside the notebook. |

## Getting started

Install Jupyter and the libraries used by the notebooks:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn
```

Start Jupyter from the repository root, then open a notebook. Run it with its project folder as the working directory so relative paths to the CSV files resolve. The Los Angeles crime notebook needs `crimes.csv` added to its project folder before it can run end to end.

## Repository layout

```text
Python/
  Crime in Los Angeles/
  Electric Vehicle Charging Trends/
  Netflix Movies/
R/
SQL/
```

The current documented projects are the Python notebooks listed above. The `R/` and `SQL/` folders do not yet contain documented projects.
