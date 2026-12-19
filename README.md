# Network Intrusion Detection on CIC-IDS2017

Machine-learning detection of DoS, DDoS and port-scan attacks from network flow features, with a focus on honest evaluation.

I cleaned about 1.2 million flows from the [CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) dataset and compared Decision Tree, Random Forest and XGBoost classifiers. A standard random split gives a macro-F1 of about **0.998**. A group-based split that keeps similar flows apart gives about **0.915**. Both results are reported below.

[![Open 01 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eya568/cicids2017-intrusion-detection/blob/main/notebooks/01_cleaning.ipynb) [![Open 02 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eya568/cicids2017-intrusion-detection/blob/main/notebooks/02_modeling.ipynb)

## Data

Three CIC-IDS2017 capture files are used:

| File | Traffic |
|---|---|
| Wednesday-workingHours | DoS (Hulk, GoldenEye, slowloris, Slowhttptest) and Heartbleed |
| Friday-WorkingHours-Afternoon-DDos | DDoS |
| Friday-WorkingHours-Afternoon-PortScan | Port scan |

The other capture days are not used, so web attacks, brute force, botnet and infiltration are out of scope. The raw data is not in this repository; download it from the dataset page.

## Pipeline

### 1. Cleaning (`notebooks/01_cleaning.ipynb`)

| Step | Result |
|---|---|
| Merge the three files and strip column names | 1,204,915 flows, 79 columns |
| Zero-duration flows have infinite rate features | Rows kept, with `±inf` replaced and a `ZeroDuration` flag added |
| Remove exact duplicate rows | 164,970 rows removed (PortScan lost 43%, Hulk 25%) |
| Remove constant columns and 5 duplicate features | Verified identical with `df.equals` before dropping |
| Drop Heartbleed | Only 11 flows, too few to stratify |
| Cap BENIGN at 200,000 flows | 612,583 flows, 64 features, 7 classes |

I kept the zero-duration flows because 63% of them are attacks, so dropping them would remove attack examples.

![Class distribution](figures/class_distribution.png)

### 2. Modeling (`notebooks/02_modeling.ipynb`)

- The data is split 70/30 with stratification and a fixed seed.
- Seven configurations are compared: Decision Tree (3 variants), Random Forest (2) and XGBoost (2).
- A leakage audit checks for identifier columns and duplicate feature vectors.
- Every model is scored with the same function, which reports macro-F1, balanced accuracy, MCC and timings.

## Results

**Random stratified split** (183,775 test flows):

| Model | Macro-F1 | MCC | Training time | Prediction time per flow |
|---|---|---|---|---|
| Random Forest | 0.9979 | 0.9991 | 102 s | 4.8 µs |
| XGBoost | 0.9978 | 0.9995 | 110 s | 15.5 µs |
| XGBoost (regularised) | 0.9977 | 0.9995 | 247 s | 36.0 µs |
| Random Forest (tuned) | 0.9975 | 0.9992 | 208 s | 9.1 µs |
| Decision Tree (weighted) | 0.9964 | 0.9991 | 16 s | 0.24 µs |
| Decision Tree | 0.9962 | 0.9990 | 22 s | 0.26 µs |
| Decision Tree (constrained) | 0.9903 | 0.9979 | 18 s | 0.25 µs |

The 3-fold cross-validated macro-F1 is 0.9958 for the Decision Tree, 0.9975 for Random Forest and 0.9980 for XGBoost, each with a standard deviation of about 0.0003 or less. The ranking of the top models is therefore close, and the Decision Tree predicts about 60 times faster than XGBoost.

![Model comparison](figures/model_comparison.png)

![Random Forest confusion matrix](figures/confusion_matrix_random_forest.png)

### Group-based split

Flows from the same attack burst look almost identical, so a random split lets near-copies land in both train and test. To measure this, the flows are grouped by destination port and one-second duration bucket, and no group appears on both sides of the split.

| Evaluation | Macro-F1 (Random Forest) |
|---|---|
| Random stratified split | 0.998 |
| Group-based split | 0.915 |

Random Forest is also the best model when selected on a validation set carved out of the training data, so the choice is not tuned to the test set. The drop of about 0.08 shows that the random-split score overestimates how well the model would do on unseen traffic.

## Limitations

- The grouping by port and duration is a rough stand-in for separating capture sessions, and a stricter split would be to train on one day and test on another.
- Only DoS, DDoS and port-scan traffic is covered.
- 23 flows have identical features but different labels. I treated this as dataset noise and kept them.
- BENIGN was undersampled, so precision on real traffic, where benign flows dominate, would be lower than reported here.

## Run it

The notebooks were written for Google Colab and read from Google Drive. Put the three CSV files in `MyDrive/cicids2017/data/`, then run `01_cleaning.ipynb` followed by `02_modeling.ipynb`. To run locally, change the `ROOT` path at the top of each notebook and remove the Drive-mount cell.

```bash
pip install -r requirements.txt
```

## Author

Eya Soyed ([@eya568](https://github.com/eya568))
