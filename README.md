# Natural Gas Storage and Henry Hub Prices

A Python analysis of whether US natural gas storage, measured against its five-year average, explains Henry Hub spot prices. Built with EIA open data.

![Storage vs 5-year average](images/01_storage_vs_5yr_avg.png)

## Question

When storage is above or below its seasonal norm, how much do prices move, and does that relationship hold on data the model has not seen?

## Data

- Weekly Lower 48 working gas in underground storage (Bcf), US Energy Information Administration (EIA), 2010 to present.
- Daily Henry Hub natural gas spot price (USD per MMBtu), EIA, converted to weekly (last price of each week ending Friday).
- Both pulled through the EIA open data API.

## Method

1. Cleaned and checked both series (missing values, duplicates, gaps, outliers).
2. Built the storage gap: storage relative to the average of the same week over the previous five years.
3. Built a storage surprise proxy: this week's change in storage minus the five-year-average change for the same week. (Analysts use consensus forecasts, which are not freely available.)
4. Model A: log price on the storage gap (levels). Model B: weekly price change on the storage surprise (changes).
5. Fitted on 2015-2021 and tested on 2022 onward.

## Results

R² figures in the table are for the model fitted on 2015-2021 and tested on 2022 onward. Fitted on the full 2015-2026 sample, Model A has R² of 0.28.

| Model | In-sample R² (2015-2021) | Out-of-sample R² (2022 onward) |
| --- | --- | --- |
| A: price level vs storage gap | 0.255 | 0.199 |
| B: weekly price change vs storage surprise | 0.008 | -0.013 |

- **Model A:** tighter storage goes with higher prices. Across the full 2015-2026 sample, each 1 percentage point of storage above its five-year average is associated with a Henry Hub price about 1.4% lower (statistically significant, using standard errors that allow for correlated weeks). At average storage the model's price is about $3.02/MMBtu. This is an association, not proof of cause, since weather and LNG demand also move both storage and prices. Fitted on 2015-2021 alone, the estimate is about 0.85% lower, so the size of the effect is not stable across periods.
- **Where it missed:** average log-price error was 0.73 in 2022, versus 0.09 in 2023 and 0.19-0.24 in 2024-2026. Excluding 2022 leaves out-of-sample R² at 0.19, so the modest explanatory power is not just a 2022 effect.
- **Model B:** no reliable relationship between the weekly storage surprise and weekly price changes (R² near zero). The direction call was right 58% of the time against a 53% base rate of rising weeks, too small an edge to claim skill.

![Model A fit and residuals](images/04_model_a_fit_and_residuals.png)
![Model A out of sample](images/05_model_a_out_of_sample.png)

## Limitations

- The storage surprise is a proxy (actual weekly change minus the five-year-average change), not the consensus-based surprise traders use, which isn't freely available.
- The model leaves out weather, LNG exports and production, and its explanatory power is modest (R² about 0.2 out of sample).
- It covers US natural gas only, and the relationship was less stable after 2021.

## How to run

```
pip install -r requirements.txt
export EIA_API_KEY="your_key_here"   # free key from eia.gov/opendata
jupyter notebook gas_storage_model.ipynb
```

## Author

Seraphina Ngo
