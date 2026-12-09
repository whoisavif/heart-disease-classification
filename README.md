# Heart Disease Classification Analysis

**Which classifier catches the most positive cases, and what does it trade away?** This coursework project compared k-nearest neighbours (KNN), a decision tree, and logistic regression using a dataset of 300 observations.

## Model comparison

![ROC curves for KNN, the decision tree, and logistic regression](figures/roc-comparison.png)

| Model | Sensitivity | Precision | ROC AUC |
| --- | ---: | ---: | ---: |
| K-nearest neighbours | 81.5% | 87.0% | **0.901** |
| Decision tree | 85.5% | **87.7%** | 0.885 |
| Logistic regression | **91.3%** | 51.9% | 0.896 |

Logistic regression had the highest sensitivity at the evaluated thresholds, while KNN had the highest AUC. The report selected logistic regression because the analysis prioritised catching positive cases, with lower precision as the trade-off.

The analysis used five-fold cross-validation to tune KNN and the decision tree. The figures above are the report's coursework results.

[Read the full analysis report](report.pdf). The original analysis code and course dataset are unavailable in this repository.
