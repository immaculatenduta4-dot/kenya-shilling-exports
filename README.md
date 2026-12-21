# Does a weaker shilling help Kenya sell more abroad?

An Excel analysis of Kenya's exchange rate and exports, using monthly Central Bank of Kenya (CBK) data from January 2015 to September 2026.

![Dashboard](dashboard.png)

## The question

When the Kenyan shilling weakens, Kenyan goods such as tea, coffee and flowers become cheaper for foreign buyers, so in theory we should sell more. Does that actually happen?

## The short answer

**I found no consistent evidence that a weaker shilling raised Kenya's exports.**

- It now takes about **42% more shillings to buy one US dollar** than in January 2015 (KSh 91.36 then, KSh 129.54 in September 2026).
- Between 2015 and 2025, exports measured in shillings grew by **92%**, but measured in US dollars they grew by only **46%**. Part of the rise in shillings is just the weaker shilling itself.
- The link between exchange rate changes and export changes is very weak for total exports, and tea, coffee and horticulture respond differently and unsteadily.

## Main results

The table shows the correlation between the yearly change in the exchange rate and the yearly change in exports. A positive number means exports tended to rise when the shilling weakened. Below 0.2 (ignoring the sign) is very weak.

| Timing | Total exports (US$) | Tea | Coffee | Horticulture |
|---|---|---|---|---|
| Same month | -0.18 | 0.06 | -0.24 | 0.13 |
| After 3 months | -0.11 | 0.23 | -0.33 | 0.18 |
| After 6 months | -0.08 | 0.16 | -0.21 | 0.14 |
| After 12 months | 0.05 | -0.02 | 0.35 | -0.01 |

- The exchange rate explains very little of the movement in exports: R-squared is 3.4% or less for total dollar exports.
- The link was no better in 2022 to 2026, when the shilling moved most. For total dollar exports the same-month correlation was about -0.39.
- Coffee changes sign between 3 and 12 months, so there is no steady response.

## Data

All data comes from the Central Bank of Kenya:

- [Exchange rate statistics](https://centralbank.go.ke/statistics/exchange-rate-statistics/) (monthly average, KES per USD)
- [Value of selected domestic exports](https://centralbank.go.ke/statistics/value-selected-domestic-exports/) (KSh million)
- [Principal exports: volume, value and unit prices](https://centralbank.go.ke/statistics/principal-exports-volume-value-and-unit-prices/) (tonnes of tea, coffee and horticulture)

The download dates are recorded in the `Notes` sheet.

## Method

1. Pasted the three CBK tables unchanged into raw sheets, and checked for gaps, repeats and non-numbers.
2. Built a clean monthly table from January 2015 to September 2026.
3. Converted exports to US dollars (shilling value divided by that month's average exchange rate), so the result is not inflated by the weaker shilling.
4. Compared each month with the same month a year earlier, which removes seasonal patterns.
5. Measured how closely the exchange rate change moved with the export change at the same time and after 3, 6 and 12 months.
6. Added a simple regression, yearly totals, an index (2015 = 100) and a comparison of calm years (2016 to 2021) with volatile years (2022 to 2026).
7. Rebuilt the main correlations separately as a check. All 16 matched.

## Data issues and limitations

- **Horticulture tonnes in 2017 look too low** (about 289,000 tonnes against about 452,000 in 2016 and 454,000 in 2018, while the value rose). This is probably a recording problem in the source, not a real drop. I left it unchanged. It affects the horticulture results only.
- **CBK's 2018 totals** do not equal the sum of their categories from February to December. I used CBK's published totals.
- **Horticulture in March 2026** is unusually high (124,547 tonnes). It matches the source, so I kept it.
- **Correlation is not cause.** Weather, world prices, shipping costs and inflation were not tested.
- **The yearly changes overlap**, so p-values look more convincing than they are. I judge results by the size of the correlation.
- The figures for 2026 stop in September, so 2026 is not compared with full years.

The `Notes` sheet in the workbook explains all of this in more detail, along with plain-language definitions of every term.

## Files

- `Shilling_Exports.xlsx`: the full workbook (`Notes`, raw data, `Clean`, `Analysis`, `Annual` and `Dashboard` sheets)
- `dashboard.png`: picture of the dashboard

## Next steps

- Repeat the test using the inflation-adjusted exchange rate.
- Add world prices for tea and coffee.
- Rerun the horticulture results without 2017 and 2018.

## Author

[Your name], Economics and Statistics student, Maseno University
