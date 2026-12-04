# Assignment 01 · King County house price prediction

**Shichuan Cheng · CISC7204 · Module 06 final project**

This showcase summarizes the submitted housing analysis and includes a small reproduction of the reported linear models. The course exercise uses the [IBM Skills Network version of the King County house sales data](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DA0101EN-SkillsNetwork/labs/FinalModule_Coursera/data/kc_house_data_NaN.csv), covering 21,613 sales from May 2014 to May 2015. The source data and course notebook stay at their original locations.

## Question and workflow

How well do living area and other property attributes explain observed sale prices? The notebook inspects data types and missing values, compares waterfront and non-waterfront price distributions, and plots above-ground floor area against price. It then fits linear models with different feature sets.

| Linear model | Training R² |
| --- | ---: |
| Longitude only | 0.0005 |
| Living area only | 0.4929 |
| Eleven property and location features | 0.6577 |

Living area explains substantially more variation than longitude alone. The combined model improves in-sample fit. These scores use the same observations for fitting and scoring. A temporal holdout would be needed to assess performance on future sales.

## Reproduce the table

Run this with pandas and scikit-learn. Supply the linked CSV as `housing.csv`.

```python
import pandas as pd
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LinearRegression
from sklearn.pipeline import make_pipeline

sales = pd.read_csv("housing.csv")
feature_sets = {
    "Longitude": ["long"],
    "Living area": ["sqft_living"],
    "Combined": [
        "floors", "waterfront", "lat", "bedrooms", "sqft_basement", "view",
        "bathrooms", "sqft_living15", "sqft_above", "grade", "sqft_living",
    ],
}
for label, columns in feature_sets.items():
    model = make_pipeline(SimpleImputer(strategy="mean"), LinearRegression())
    model.fit(sales[columns], sales["price"])
    print(label, round(model.score(sales[columns], sales["price"]), 4))
```
