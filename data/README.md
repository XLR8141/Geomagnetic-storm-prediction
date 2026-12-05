# Data

This project uses data from the **MagNet: Model the Geomagnetic Field** competition. NOAA's National Centers for Environmental Information and the University of Colorado's CIRES ran it as an open data-science challenge. The goal was to predict the Dst index from solar wind data.

The data files are not in this repo because they are large. The version I worked with is about 48 MB, and the full download is about 400 MB.

## How to download

**Option 1: Zenodo (no account needed)**

1. Go to https://doi.org/10.5281/zenodo.8197443
2. Download `public.zip` and `private.zip` and unzip them
3. Find `solar_wind.csv` and `dst_labels.csv`

**Option 2: DrivenData competition page**

https://www.drivendata.org/competitions/73/noaa-magnetic-forecasting/ (you may need a free account to download)

Put the two files in this folder so it looks like this:

```
data/
├── README.md
├── sample_solar_wind.csv   (already in the repo)
├── solar_wind.csv          (you download this)
└── dst_labels.csv          (you download this)
```

Use those exact lowercase filenames so the notebook can find the downloaded files.

## The files

### solar_wind.csv

Solar wind readings from two satellites, ACE and DSCOVR. One row per minute.

| Column | Meaning |
|---|---|
| `period` | Which time span the row belongs to. The full file has several separate spans (`train_a`, `train_b`, and so on) |
| `timedelta` | Time since the start of that span, like `0 days 00:01:00` |
| `bx_gse`, `by_gse`, `bz_gse`, `theta_gse`, `phi_gse` | Magnetic field in GSE coordinates |
| `bx_gsm`, `by_gsm`, `bz_gsm`, `theta_gsm`, `phi_gsm` | Magnetic field in GSM coordinates |
| `bt` | Total strength of the magnetic field (nT) |
| `density` | Density of protons in the solar wind (N/cm³) |
| `speed` | Speed of the solar wind (km/s) |
| `temperature` | Temperature of the solar wind ions (K) |
| `source` | Which satellite the reading came from: `ac` = ACE, `ds` = DSCOVR |

I only used 6 columns: `by_gsm`, `bz_gsm`, `bt`, `density`, `speed` and `temperature`. The `bz_gsm` column is the north-south part of the magnetic field. When it points south (a negative value), the solar wind can feed energy into Earth's magnetic field.

### dst_labels.csv

The Dst index, the number I used to label storms. One row per hour.

| Column | Meaning |
|---|---|
| `period` | Same time spans as in `solar_wind.csv` |
| `timedelta` | Time since the start of that span |
| `dst` | Dst index in nT, averaged across four stations. Lower (more negative) means a stronger storm |

I called an hour a **storm** when `dst` was -50 nT or lower. Otherwise it is **quiet**.

### sample_solar_wind.csv

The first 999 rows of `solar_wind.csv` (period `train_a`, about the first 16 and a half hours). I included it so you can see what the data looks like without downloading anything. It is only for looking at, not for running the notebook.

## What I used

The full files have several time spans that all start counting from 0. I only used the **first 366 days of `train_a`** (527,040 one-minute rows). The notebook does this filtering itself, so you can use the full files as downloaded.

## Missing data

In the 527,040 rows I used:

- about 16% of the magnetic field readings are missing
- about a third of the density, speed and temperature readings are missing

Some files also use placeholder numbers (999, 999.9, 9999, 99999, -9999.9) instead of leaving a gap. The notebook turns these into missing values and then fills the gaps. The steps are explained in the main README.

## Credit and license

- Data: Nair, M. (2023). *Data used for MagNet competition* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.8197443
- Competition paper: Nair, M., Redmon, R., Young, L.-Y., Chulliat, A., Trotta, B., Chung, C., Lipstein, G., Slavitt, I. (2023). *MagNet: A Data-Science Competition to Predict Disturbance Storm-Time Index (Dst) From Solar Wind Data.* Space Weather, 21(10).
- License: Creative Commons Attribution 4.0 (CC BY 4.0)
