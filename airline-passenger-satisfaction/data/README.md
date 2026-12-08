# Data

This project uses the **Airline Passenger Satisfaction** data set from Kaggle:
https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction

## How to get the data

1. Open the Kaggle link above and sign in.
2. Click **Download** and unzip the file.
3. Copy `train.csv` and `test.csv` into this `data/` folder.

The data files are not stored in the repository (they are listed in `.gitignore`), so everyone downloads them from the original source.

## Files

| File | Rows | Description |
|---|---|---|
| `train.csv` | 103,904 | Training data used to build and tune the models |
| `test.csv` | 25,976 | Separate test data used only for the final evaluation |

Each file has 25 columns: a row index, an `id` column, 22 predictors and the target `satisfaction`.
