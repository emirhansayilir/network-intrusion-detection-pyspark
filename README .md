# Network Intrusion Detection with PySpark

Detecting cyber attacks in **2.3 million** network flows from the CIC-IDS2017 dataset with PySpark.

**Status:** In progress. Data cleaning is done; models are being trained and evaluated.

## Data

[CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) (Canadian Institute for Cybersecurity), 8 parquet files, one per day of captured traffic. 77 flow features (packet sizes, durations, flags) and a label with 14 attack types such as DDoS, DoS Hulk, brute force, botnet and port scan.

The data files are not in this repository because of their size.

## Step 1: Data cleaning (done)

- Checked every feature in all 8 files for null, NaN and infinite values with PySpark: none found
- Fixed broken characters in attack labels
- Removed **82,004** duplicate rows (all normal traffic): 2,313,810 → 2,231,806 rows
- Removed **8** constant columns: 77 → 69 features
- Added a binary label: 1,895,314 normal and 336,492 attack flows

| Attack type | Flows |
| --- | --- |
| DoS Hulk | 172,846 |
| DDoS | 128,014 |
| DoS GoldenEye | 10,286 |
| FTP-Patator | 5,931 |
| DoS slowloris | 5,385 |
| DoS Slowhttptest | 5,228 |
| SSH-Patator | 3,219 |
| PortScan | 1,956 |
| Web Attack - Brute Force | 1,470 |
| Bot | 1,437 |
| Web Attack - XSS | 652 |
| Infiltration | 36 |
| Web Attack - SQL Injection | 21 |
| Heartbleed | 11 |

## Step 2: Analysis and models (in progress)

- Cleaning pipeline rebuilt in PySpark
- Spark SQL analysis of attack types
- Stratified train / validation / test split (70 / 15 / 15)
- Logistic Regression and Random Forest with Spark MLlib, weighted for class imbalance
- Alert threshold chosen on validation data with at most 1% false alarms
- Recall per attack type, feature importance
- Unseen attack test: can the model catch an attack type it never saw in training?

## How to run

```bash
pip install pyspark pandas pyarrow matplotlib
```

Java 17 or newer is required. Set `KLASOR` in the notebook to the folder with the parquet files.
