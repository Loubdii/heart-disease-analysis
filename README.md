# Heart Disease Data Analysis

Which clinical measurements separate patients with and without heart disease, and how well can a simple classifier tell them apart? This project uses the UCI Cleveland dataset (297 patients after removing 6 incomplete records).

**Tools:** Python, NumPy, Matplotlib, the `datascience` library, Jupyter

## Key findings

| Question | Method | Result |
|---|---|---|
| Who has higher disease rates? | Exploratory analysis | Men 55.7% vs. women 26.0%; asymptomatic patients had the highest rate by chest pain type (72.5%) |
| Does maximum heart rate differ by diagnosis? | Permutation test (10,000 repetitions) and bootstrap | Patients without heart disease averaged 19.5 bpm higher (95% CI: 14.7 to 24.3) |
| Can six measurements predict diagnosis? | k-nearest neighbors | 73–77% test accuracy for odd k from 1 to 19, vs. a 50% baseline |

![Bootstrap distribution of the difference in mean maximum heart rate](figures/fig7_boot_ci.png)

![kNN test accuracy by k](figures/fig8_knn_accuracy.png)

## Limitations

- At k = 3 the classifier missed 10 of the 30 heart disease patients in the test set, so it is not suitable for medical screening.
- k was compared on the same 60-patient test set used to report accuracy, so the best score (76.7%) is likely a little optimistic. Cross-validation would be a better way to choose k.
- The patients were referred to one hospital in the 1980s. They are not a random sample, and the data are observational, so the results show association, not cause.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook heart_disease_analysis.ipynb
```

The random seed is fixed, so the results should match the numbers above.

## Files

- `heart_disease_analysis.ipynb`: full analysis with outputs
- `data/cleveland_heart.csv`: dataset
- `figures/`: charts from the analysis

## Data source

Janosi, A., Steinbrunn, W., Pfisterer, M., & Detrano, R. (1988). *Heart Disease* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C52P4X

## About

Course project for Introduction to Data Science at Cal State East Bay, Fall 2026. The kNN and simulation code follows methods taught in the course, based on [Computational and Inferential Thinking](https://inferentialthinking.com/). Gemini was used to brainstorm the report structure, check that the code stayed within course methods, and edit wording.
