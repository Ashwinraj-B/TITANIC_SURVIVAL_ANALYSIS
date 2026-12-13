# DATA

This folder stores the original dataset and the processed datasets made from it.

```text
DATA/
├── PROCESSED/
│   ├── PASSENGER_RELATION.csv
│   └── TRAVEL_RELATION.csv
├── titanic.csv
└── README.md
```

| File | Description |
|---|---|
| `titanic.csv` | Original dataset: 891 passengers, 12 columns (the Kaggle Titanic `train.csv`). Do not edit. |
| `PROCESSED/PASSENGER_RELATION.csv` | Created by `notebook-1`: the passenger related columns (10 columns). |
| `PROCESSED/TRAVEL_RELATION.csv` | Created by `notebook-1`: the travel related columns (6 columns). |

Both processed files have the same 891 records in the same order, so they can be joined side by side. `survival_status` is kept in both files for this reason.

## Original dataset: `titanic.csv`
| Original column | Used name | Meaning |
|---|---|---|
| `PassengerId` | `passenger_id` | Serial number (dropped) |
| `Survived` | `survived` | 0 died, 1 survived (changed to `survival_status`) |
| `Pclass` | `ticket_class` | Ticket class, 1 first, 2 second, 3 third |
| `Name` | `name` | Full name (only the title is kept, then dropped) |
| `Sex` | `gender` | male or female |
| `Age` | `age` | Age in years (177 missing, filled) |
| `SibSp` | `siblings_spouses` | Number of siblings and spouses on the ship |
| `Parch` | `parents_children` | Number of parents and children on the ship |
| `Ticket` | `ticket` | Ticket number (dropped) |
| `Fare` | `fare` | Ticket price in pounds |
| `Cabin` | `cabin` | Cabin number (687 missing, only the deck is kept, then dropped) |
| `Embarked` | `embarked_port` | Cherbourg, Queenstown or Southampton (2 missing, filled) |

## Processed datasets
**`PASSENGER_RELATION.csv`**

| Column | Meaning |
|---|---|
| `gender` | male or female |
| `age` | Age in years (the missing ages are filled with the median age of the title) |
| `age_group` | Child (up to 12), Teen (13 to 19), Adult (20 to 39), Middle-aged (40 to 59), Senior (60 and above) |
| `age_missing` | True if the age was missing and filled |
| `title` | Mr, Mrs, Miss, Master or Rare, taken from the name |
| `siblings_spouses`, `parents_children` | Family members on the ship |
| `family_size` | The passenger + siblings, spouses, parents and children |
| `family_group` | Alone (1), Small (2 to 4) or Large (5 and more) |
| `survival_status` | Survived or Died |

**`TRAVEL_RELATION.csv`**

| Column | Meaning |
|---|---|
| `ticket_class` | 1, 2 or 3 |
| `fare` | Ticket price in pounds |
| `fare_group` | Low, Medium, High or Very High (4 groups with almost the same number of passengers) |
| `deck` | First letter of the cabin (A to G and T), or Unknown when the cabin is missing |
| `embarked_port` | Cherbourg, Queenstown or Southampton |
| `survival_status` | Survived or Died |
