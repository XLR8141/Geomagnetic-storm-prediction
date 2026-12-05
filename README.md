# Geomagnetic Storm Prediction

In this project I tested whether machine learning can tell when a geomagnetic storm is happening, using only measurements of the solar wind.

A geomagnetic storm happens when the solar wind disturbs Earth's magnetic field. It can cause problems for GPS, satellites and power grids. Scientists measure the strength of a storm with the **Dst index** (in nT). The more negative the number, the stronger the storm.

## What the model does

For every hour, the model looks at solar wind readings from that hour and from 1, 3 and 6 hours earlier. Then it says one of two things:

- **Storm**: Dst is -50 nT or lower (a moderate storm or stronger)
- **Quiet**: Dst is above -50 nT

It does not predict the future. It decides whether the current hour is a storm hour. I did not use any past Dst values as input.

## Data

- Solar wind readings from the ACE and DSCOVR satellites, one reading per minute
- Dst values, one per hour
- I used 366 days (about one year) of data. After cleaning I had 8,778 hourly rows: 628 storm hours (7.2%) and 8,150 quiet hours

The data files are not in this repo because they are big. Download links and column details are in [data/README.md](data/README.md).

## What I did

1. Kept 6 columns: `by_gsm`, `bz_gsm`, `bt`, `density`, `speed`, `temperature`
2. Replaced placeholder values (999, 999.9, 9999, 99999, -9999.9) with missing values
3. Turned the minute readings into hourly averages. If an hour had fewer than 40 valid readings in any column, I counted that hour as missing
4. Filled gaps of up to 2 hours with linear interpolation. Anything still missing got the nearest known value
5. Added the values from 1, 3 and 6 hours earlier for each column. This gave 24 features in total
6. Joined the features with the Dst values and labelled an hour as storm if Dst <= -50
7. Split the data 80/20: 7,022 hours for training and 1,756 for testing (126 of them storm hours)
8. Used SMOTE on the training data only. It creates extra synthetic storm examples so the model sees storm and quiet hours equally (13,040 training rows after this)
9. Trained a Random Forest (100 trees) and an XGBoost model. I called an hour "storm" when the predicted probability was 0.7 or higher, instead of the default 0.5
10. Tried different numbers of trees, different learning rates, standardised features, and removing one feature at a time

## Results

Scores on the test set (1,756 hours, 126 storm hours). The precision, recall and F1 are for the storm class.

| Model | Precision | Recall | F1 |
|---|---|---|---|
| Random Forest + SMOTE, threshold 0.7 | 0.83 | 0.67 | 0.74 |
| XGBoost + SMOTE, threshold 0.7 | 0.74 | 0.81 | **0.78** |
| Random Forest, standardised features | 0.83 | 0.67 | 0.74 |
| XGBoost, standardised features (learning rate 0.1) | 0.69 | 0.81 | 0.74 |

Experiments:

- **Number of trees (Random Forest):** F1 was 0.78 (50 trees), 0.74 (100), 0.76 (200) and 0.77 (500). There is no clear trend
- **Learning rate (XGBoost):** F1 went up as the learning rate went up: 0.61 (0.01), 0.69 (0.05), 0.74 (0.1) and 0.78 (0.3)
- **Removing one feature at a time:** F1 stayed between 0.73 and 0.80, so no single feature made a big difference

## What I noticed

- Storms are rare, so accuracy is misleading. The models get 97% accuracy, but a model that always says "quiet" would still get about 93%. That is why I look at the F1 score of the storm class
- The two models behave differently. Random Forest raises fewer false alarms (precision 0.83) but misses more storms (recall 0.67). XGBoost catches more storms (recall 0.81) but raises more false alarms (precision 0.74)
- Standardising the features made no difference for Random Forest. That makes sense, because tree models do not need scaled inputs

## Limitations

- **The test set was used to make choices.** I picked the 0.7 threshold, the number of trees, the learning rate and the feature checks by looking at test scores. The real scores on new data are probably a bit lower
- **The split is random, not by time.** Neighbouring hours look very similar (storms last many hours, and I use earlier hours as features), so the training data probably contains near-copies of test hours. This also makes the scores look better than they should
- **Small data.** I used about one year of data, and the test set only has 126 storm hours. Differences of a few points in F1 are mostly noise
- **Missing data.** Roughly a third of the density, speed and temperature readings were missing, and I filled many gaps with interpolation or copied values

## Ideas to improve it

- Split the data by time (train on earlier months, test on later ones)
- Use a separate validation set, or cross-validation, to choose the threshold and settings
- Use more years of data from the full dataset
- Predict Dst a few hours ahead instead of the current hour
- Compare against a simple baseline model

## How to run

1. Clone the repository and open its root folder.
2. Install the dependencies (Python 3.10 or later):

```bash
pip install -r requirements.txt
```

3. Download the full solar-wind and Dst CSV files and save them in `data/` as `solar_wind.csv` and `dst_labels.csv`. See [data/README.md](data/README.md) for download instructions. The sample CSV is only for previewing the data; it is not large enough to run the analysis.
4. Start Jupyter from the repository root, open `geomagnetic-storm-prediction.ipynb`, and run all cells:

```bash
jupyter lab
```

The notebook loads the CSV files from the repository's `data/` directory and uses the first 366 days of the `train_a` period. It reports a clear error if either full dataset file is missing.

## Files

| File | What it is |
|---|---|
| `geomagnetic-storm-prediction.ipynb` | The full notebook: cleaning, features, models and results |
| `requirements.txt` | Python libraries needed |
| `data/README.md` | Where the data comes from and what the columns mean |
| `data/sample_solar_wind.csv` | A small sample of the solar wind data |

## Data credit

The data comes from the MagNet competition (NOAA and the University of Colorado). Full credit and license are in [data/README.md](data/README.md).

## License

MIT
