# IJC437 IoT Smart Building Analysis

This project analyses one year of 5-minute electricity data from a five-zone office building, looking at daily consumption patterns, data quality, PV generation and whether zone-level power can be used to estimate occupancy.

## Video walkthrough

[Watch the video walkthrough](https://drive.google.com/file/d/15o7zp5Z0abPh86cXlFQZxFz4k_aQdzN2/view?usp=sharing)

## Data

A full-year data regarding a smart building (Gomes, Pinto & Vale, 2022), licensed CC BY 4.0. Zenodo: https://doi.org/10.5281/zenodo.6778782

The workbook has `building_energy` (whole-building consumption and generation every 5 minutes), `zone#1-5_energy` (power by HVAC, light and sockets for each zone), `building_sensor` and `zone#1-3_sensor` (temperature, humidity and lamp intensity). It covers 365 days with 288 five-minute points per day (105,120 rows) and has no calendar date. The file is included in this repository at `data/raw/dataset.xlsx`.

## Key findings

- The building's median daily consumption shows lowest at 02:05 (2740 W) and highest at 16:00 (5453 W). 963 points (0.92%) exceed the 1.5xIQR upper bound.
- 16 days contain anomalies: 5 days are frozen, 8 days contain long zero (missing) periods, and days 92, 244 and 302 lock at small constant values.
- Zone 2 uses the most power (mean 1681.6 W), driven by sockets (about 1000 W a day) and a continuously running HVAC#2 (about 600 W); zone 2 stays around 1500 W even at night.
- PV generation averages 660.2 W, 17.8% of mean consumption (3700.1 W). Generation peaks at 12:50 (2620 W) and consumption peaks at 15:50 (5277 W), about 3 hours apart; 49.41% of 5-minute records have zero generation, mostly at night.
- Using lamp-on as an occupancy proxy, a midpoint threshold gives the highest accuracy in zone 1 (0.892), then zone 3 (0.822) and zone 2 (0.647); zone 2's precision is only 0.299 because its sockets take up close to half of the total power.

## Repository structure

- `src/IJC437_IOT.ipynb` - all analysis code; produces fig1-fig13
- `figures/` - all exported figures
- `requirements.txt` - Python dependencies

## How to run

The analysis runs on Python 3.12 with pandas, numpy and matplotlib.

1. `pip install -r requirements.txt`
2. The dataset is already at `data/raw/dataset.xlsx` (or download it from the Zenodo link above if needed).
3. Open `src/IJC437_IOT.ipynb` and run all cells in order.

The code uses no randomness, so numbers and figures in the report can be reproduced by running the notebook.

## References

- Gomes, L., Pinto, T., & Vale, Z. (2022). *A full-year data regarding a smart building* (Version 1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.6778782
- Candanedo, L. M., & Feldheim, V. (2016). Accurate occupancy detection of an office room from light, temperature, humidity and CO2 measurements using statistical learning models. *Energy and Buildings, 112*, 28-39. https://doi.org/10.1016/j.enbuild.2015.11.071
- Chen, Z., Jiang, C., & Xie, L. (2018). Building occupancy estimation and detection: A review. *Energy and Buildings, 169*, 260-270. https://doi.org/10.1016/j.enbuild.2018.03.084
- Nguyen, T. A., & Aiello, M. (2013). Energy intelligent buildings based on user activity: A survey. *Energy and Buildings, 56*, 244-257. https://doi.org/10.1016/j.enbuild.2012.09.005
