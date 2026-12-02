# Knee abnormality detection on unseen hospitals

DS 504/704 Data Mining, team T2: Ablay Abdimalinov, Dinmukhammed Sagatbekov.

Data: Po-Hao Chen et al. *RSNA Knee Abnormality Detection*.
https://www.kaggle.com/competitions/rsna-knee-abnormality-detection, 2026. Kaggle.

```
src/knee/            code; src/knee/nb/ has one entry point per notebook
notebooks/           every Kaggle notebook that was run, with its output, in order, by CRISP-DM stage
results/             hidden-test scores and main results (CSV)
results/decisions/   keep-rule records for loops 1 and 3, computed outside Kaggle from the notebooks'
                     summaries (knee.nb.n13.decide, decide_batch; n13s.decide_slices; n13d.decide_dropout)
```

Each notebook is exported from Kaggle as it ran: cell 1 installs this package (originally the development
repository at a pinned commit), cell 2 calls one entry point and prints the run's summary. The Kaggle originals
stay private because their output files hold per-study data. The hidden-test notebooks show only Kaggle's
small public test run; their scores are in `results/hidden_test_scores.csv`. Left out: one notebook that only
displayed image slices for visual checks. No data, labels or predictions are included (competition rules).
