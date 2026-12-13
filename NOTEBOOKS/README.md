# NOTEBOOKS

This folder holds the notebooks used for the analysis. Run them in this order.

| Notebook | Steps | What it does |
|---|---|---|
| `notebook-1.ipynb` | Step-1 to Step-4 | Loads and understands the dataset, checks null values, duplicates and outliers, handles the missing values, renames and drops columns, adds `title`, `family_group`, `age_group`, `fare_group`, `deck` and `survival_status`, and saves `PASSENGER_RELATION.csv` and `TRAVEL_RELATION.csv` into `DATA/PROCESSED/`. |
| `notebook-2.ipynb` | Step-5 | Reads the processed datasets and creates the plots of the passenger set, the travel set and the complete dataset in `FIGURES/`. It also filters, sorts, groups and aggregates the data, tests the differences with chi-square and t-tests (the p-values are calculated with own functions, no SciPy) and saves `DASHBOARD.pdf` in the project root. |

## Notes
- The paths are taken from the parent folder of the notebook's working folder, so start Jupyter from inside `NOTEBOOKS/`.
- `notebook-2` needs the files made by `notebook-1`, so run `notebook-1` first.
- Both notebooks are saved with their outputs, and running them again gives the same data and plots.
- Requirements are in the root `requirements.txt` with the exact versions used (Python 3.13.18, Pandas 3.0.6, NumPy 2.5.4, Matplotlib 3.11.2).
