# Customer Segmentation | Who Buys Again?

[Open the executed notebook](Customer_Segmentation.ipynb) · [Run on Kaggle](https://www.kaggle.com/code/mohamed1970/customer-segmentation-who-buys-again) · [Mohamed Farouk](https://mfarouk2012-cell.github.io/#segmentation)

Two groups last purchased a median of 15 and 16 days before September 2011. Over the next 91 days, **92.4% of frequent buyers** and **58.2% of recent lighter buyers** placed another order. Recency alone hides a difference in purchase history.

## What happened next?

| Segment | Customers | Median orders | Gross spend share | Bought again |
|---|---:|---:|---:|---:|
| Frequent buyers | 503 | 8 | 61.6% | 465 (92.4%) |
| Established, less recent | 906 | 3 | 24.1% | 584 (64.5%) |
| Recent, lighter buyers | 536 | 2 | 7.1% | 312 (58.2%) |
| Quiet, low spend | 1,369 | 1 | 7.2% | 505 (36.9%) |

Of 3,314 identified customers, 1,866 placed another qualifying order. The analysis uses positive merchandise purchases. Credits and anonymous purchases are excluded.

## How the groups were chosen

The notebook measures recency, frequency and monetary value from December 2010 through August 2011. It log-transforms and standardizes those features, then compares K-means solutions with two to five clusters. Two clusters gave the strongest separation. Four groups distinguish two recent buyer profiles and achieved a median adjusted Rand index of 0.984 across eight subsamples.

September through November purchases are used only for follow-up. Seasonal demand, different customer histories and the mix of wholesale and retail customers limit generalization.

**Suggested test.** Randomly assign eligible recent lighter buyers to a product follow-up or no message. Measure incremental purchases and margin before expanding the campaign. The observed rates cannot establish the effect of a message.

## Reproduce the analysis

Install dependencies with `python -m pip install jupyterlab pandas numpy matplotlib openpyxl scikit-learn threadpoolctl`. Run the notebook in order. The first cell retrieves the workbook from UCI. For offline use, place [online+retail.zip](https://archive.ics.uci.edu/static/public/352/online+retail.zip) in the working directory.

Chen, D. (2015). [Online Retail](https://doi.org/10.24432/C5BW33). UCI Machine Learning Repository. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This analysis filters and aggregates the original invoice lines.
