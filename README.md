# Knee abnormality detection on unseen hospitals

DS 504/704 Data Mining, team T2: Ablay Abdimalinov, Dinmukhammed Sagatbekov.
Data: [RSNA Knee Abnormality Detection](https://www.kaggle.com/competitions/rsna-knee-abnormality-detection) (Kaggle, 2026).

```
src/knee/      code; src/knee/nb/ has one entry point per notebook
notebooks/     every Kaggle notebook that was run, with its output, in order, by CRISP-DM stage
results/       hidden-test scores and main results (CSV)
```

Each notebook is exported from Kaggle as it ran: cell 1 installs this package (originally the development
repository at a pinned commit), cell 2 calls one entry point and prints the run's summary. The Kaggle originals
stay private because their output files hold per-study data. The hidden-test notebooks show only Kaggle's
small public test run; their scores are in `results/hidden_test_scores.csv`. No data, labels or predictions
are included (competition rules).
