# Assignment 02 · Automobile sales during recessions

**Shichuan Cheng · CISC7204 · Module 05 final project, Part 1**

This showcase summarizes Part 1 of the submitted analysis and includes a small reproduction of its recession comparison. The [IBM Skills Network automobile sales dataset](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/d51iMGfp_t0QpO30Lym-dw/automobile-sales.csv) contains 2,112 observations and 15 variables. The original data and group submission stay at their original locations.

## Question and workflow

How do automobile sales differ by vehicle type between recession and non-recession periods? The notebook uses pandas, Matplotlib, and Seaborn to compare sales over time, group average sales by vehicle type and economic period, and explore GDP, seasonality, consumer confidence, prices, advertising, and unemployment.

- Average sales are lower for all vehicle types in recession observations. Executive and sports cars show large declines.
- In non-recession observations, the Pearson correlation between advertising spend and automobile sales is approximately −0.012.
- The comparisons describe patterns in these observations. Differences in period length, seasonality, and other economic factors limit causal interpretation.

## Reproduce the vehicle comparison

Run this with pandas and Matplotlib. Supply the linked CSV as `automobile-sales.csv`.

```python
import matplotlib.pyplot as plt
import pandas as pd

sales = pd.read_csv("automobile-sales.csv")
by_vehicle = sales.pivot_table(
    index="Vehicle_Type",
    columns="Recession",
    values="Automobile_Sales",
    aggfunc="mean",
).rename(columns={0: "Non-recession", 1: "Recession"})
print(by_vehicle.round(1))
ax = by_vehicle.plot.bar(rot=25)
ax.set(ylabel="Mean automobile sales", xlabel="Vehicle type")
ax.figure.tight_layout()
plt.show()
```
