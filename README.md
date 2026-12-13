# Titanic Survival Data Analysis

A beginner-friendly Python project that analyses the survival of 891 Titanic passengers using **NumPy**, **Pandas** and **Matplotlib**. The raw dataset has real missing values, which are handled in the first notebook, and the data is then split into a *passenger* set (who the passenger is) and a *travel* set (how the passenger travelled). The second notebook visualises both sets, plus the complete dataset, filters, sorts, groups and aggregates the data, and builds the final dashboard.

## Dataset
- Source: [Titanic - Machine Learning from Disaster (Kaggle)](https://www.kaggle.com/c/titanic), the `train.csv` file (891 passengers, 12 columns). Real records of the passengers of the Titanic (1912), a sample of about 2200 people on the ship.
- Kaggle could not be reached from the workspace where this project was built, so the same 891-row, 12-column file was downloaded from the public GitHub copy [datasciencedojo/datasets](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv). Its numbers (891 passengers, 342 survivors, 177 missing ages, 687 missing cabins) match the Kaggle file. If you want, replace `DATA/titanic.csv` with the file downloaded from Kaggle (same name) and run the notebooks again.
- Stored as `DATA/titanic.csv`. It is never edited.

## Objectives
1. Load and understand the Titanic dataset.
2. Check for missing values and duplicate records, and check the outliers.
3. Handle the missing values, prepare the data (rename and drop columns, add `title`, `age_group`, `family_group`, `fare_group`, `deck` and `survival_status`) and split the data into the passenger set and the travel set.
4. Filter, sort, group and aggregate the data, visualise the passenger set, the travel set and the complete dataset, and test the differences with chi-square and t-tests (the p-values are calculated with own functions, so SciPy is not needed).
5. Summarise the findings in a dashboard.

## Tech Stack
Python 3.12 or newer, NumPy, Pandas, Matplotlib, Jupyter Notebook (or Google Colab / VS Code)

The notebooks were run with Python 3.13.18, NumPy 2.5.4, Pandas 3.0.6 and Matplotlib 3.11.2, and these exact versions are pinned in `requirements.txt`. Pandas 3.x and NumPy 2.5 need Python 3.12 or newer, so older Python versions will not work.

## Project Structure
```text
TITANIC_SURVIVAL_ANALYSIS/
├── DATA/
│   ├── PROCESSED/
│   │   ├── PASSENGER_RELATION.csv         # gender, age, title, family columns + survival_status
│   │   └── TRAVEL_RELATION.csv            # ticket class, fare, deck, port + survival_status
│   ├── titanic.csv                        # original dataset
│   └── README.md
├── NOTEBOOKS/
│   ├── notebook-1.ipynb                   # loading, understanding, checking and preparing the data
│   ├── notebook-2.ipynb                   # visualisations, grouping and findings
│   └── README.md
├── FIGURES/
│   ├── overall_set/                       # plots of the complete dataset (all columns)
│   ├── passenger_set/                     # plots of the passenger dataset
│   ├── travel_set/                        # plots of the travel dataset
│   └── README.md
├── DASHBOARD.pdf                          # final dashboard (presentation)
├── README.md                              # this file
└── requirements.txt
```

## How to Run
```bash
pip install -r requirements.txt
cd NOTEBOOKS
jupyter notebook
```
Run **notebook-1** first and then **notebook-2**, using *Run All* in each one. The notebooks read their paths from the parent of the folder they run in, so always start them from inside `NOTEBOOKS/`. On Google Colab, upload the whole project and `%cd` into `NOTEBOOKS` before running.

## Data Preparation (notebook-1)
- `PassengerId`, `Survived`, `Pclass`, `Sex`, `SibSp`, `Parch` and `Embarked` (and the other columns) are renamed to clear names (for example `ticket_class`, `gender`, `siblings_spouses`, `embarked_port`).
- **Missing values:** `age` has 177 missing values (19.87%), `cabin` 687 (77.10%) and `embarked_port` 2 (0.22%). The missing ages are not random (27.7% of the third class against 13.9% of the first class), so they are filled with the **median age of the passenger's title** (Master 3.5, Miss 21, Mr 30, Mrs 35, Rare 48.5), and the filled rows are marked in the `age_missing` column. The 2 missing ports are filled with the most common port (Southampton). The cabin is too empty to fill, so only its first letter is kept as `deck`, with the missing ones as `Unknown`.
- There are no duplicate records (134 ticket numbers are shared by families and friends, but every passenger is a different record). Two names with an extra space at the end are cleaned.
- 116 tickets are above the IQR limit of the fare (65.63 pounds). They are the real first class tickets, so they are **kept** and the median is used for the fare.
- `title` is taken from the name (Mr, Mrs, Miss, Master, and Rare for the others). `family_size` is the passenger + siblings, spouses, parents and children, and `family_group` is Alone (1), Small (2 to 4) or Large (5 and more). `age_group` is Child (up to 12), Teen (13 to 19), Adult (20 to 39), Middle-aged (40 to 59) or Senior (60 and above). `fare_group` is made with 4 equal groups (Low, Medium, High, Very High).
- `survival_status` is Survived or Died, from the original `Survived` column. It is the real record of the data and is **not made from the other columns**.
- `passenger_id`, `name`, `ticket`, `cabin` and `survived` are dropped (only identifiers or already used).

## Key Findings
- 891 passengers: 342 survived (38.4%) and 549 died (61.6%). The median age is 30 and the median fare is 14.45 pounds (the mean fare is 32.20).
- **Gender** is the strongest factor: 74.2% of the 314 women survived against 18.9% of the 577 men (Cramer's V 0.54). By title: Mrs 79.4%, Miss 70.3%, Master (young boys) 57.5% and Mr 15.7% (Cramer's V 0.57).
- **Ticket class:** 63.0% survived in the first class, 47.3% in the second and 24.2% in the third class. The survival rises with the fare group, from 19.7% (Low) to 58.1% (Very High). The median fare is 60.29, 14.25 and 8.05 pounds in the three classes.
- **Women and children first:** 96.8% of the first class women and 92.1% of the second class women survived, and 56.1% of the boys, but only 9.6% to 18.2% of the teen, adult, middle-aged and senior men. The women and children of the first and second class survived 95.1% (182 passengers) and the adult men of the third class only 11.3% (318 passengers). Even the third class women (50.0%) survived more than the first class men (36.9%), so the gender is stronger than the class.
- **Age alone is weak:** the mean age is 28.1 for the survivors and 30.2 for the others (after filling, 28.3 and 30.6 for the 714 known ages). Only the children (57.5% survived) stand out.
- **Family:** the passengers who travelled alone survived 30.4%, the small families (2 to 4 members) 57.9% and the large families (5 or more) 16.1%.
- **Cabin and port:** the passengers with no cabin number (687) survived only 30.0%, and most of the known cabins are in the first class. The Cherbourg passengers survived the most (55.4%), and half of them (50.6%) are first class passengers, so the class explains part of it, but Cherbourg stays higher inside each gender.

## Things to Keep in Mind
- **Conclusion 1:** the survival is explained mainly by who the passenger was (gender, title and age as a child), which is the women and children first pattern.
- **Conclusion 2:** the survival also depends on how the passenger travelled (ticket class, fare and deck).
- **Conclusion 3:** the two factors work together, and the gender is stronger than the class.
- 20% of the ages were missing and are filled with the title median, so the age results are checked with the known ages also (the age box plot and histogram use only the 714 known ages). The filled ages are included in the age groups.
- The data is only 891 of about 2200 people, so it is a sample. Some groups are very small (26 seniors, 4 senior women, 1 passenger on deck T, 13 passengers in the family sizes 8 and 11).
- The relations only show what happened, they do not prove the reason. The place of the passenger on the ship, for example, is not in the data.
- Correlation only shows a straight-line relation, so the gender (not a number) is not in the correlation plots, although it is the strongest factor.

## Dashboard
[Open DASHBOARD.pdf](DASHBOARD.pdf)

## Figures
**Overall set** (`FIGURES/overall_set/`)
- [Correlation of the complete dataset](FIGURES/overall_set/01_complete_dataset_correlation.png)
- [Gender and ticket class vs survival](FIGURES/overall_set/02_gender_and_class_vs_survival.png)
- [Complete dataset dashboard (png)](FIGURES/overall_set/03_complete_dataset_dashboard.png)
- [Complete dataset dashboard (pdf)](FIGURES/overall_set/04_complete_dataset_dashboard.pdf)

**Passenger set** (`FIGURES/passenger_set/`) and **travel set** (`FIGURES/travel_set/`) are listed in [FIGURES/README.md](FIGURES/README.md).
