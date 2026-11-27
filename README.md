# Supply-driven inflation indicators

Construction and comparison of price indicators associated with supply-side factors in Mexico and the United States.

![Supply factors](figures/Factores_de_oferta_2005-2024.png)

## Research question

Which price categories are most closely associated with supply-side forces, and how do their inflation dynamics compare between Mexico and the United States?

## Method

The project classifies price categories by supply-related characteristics, aligns source series, estimates long-run relationships, and constructs aggregate indicators for the two economies. It includes validation tables and graphical comparisons by category.

## Scope note

This is the most exploratory repository in the portfolio. It is published as a transparent research workflow, not as a production indicator. The classification assumptions and aggregation choices should be reviewed before extending the estimates.

## Reproduce

From `src`, install the packages listed in `analysis.Rmd` and render with `rmarkdown::render("analysis.Rmd")`. The two input files are `data/raw/inflation_supply_factors.xlsx` and `data/raw/classification.xlsx`.

## Data and attribution

The workbooks contain research inputs assembled from official Mexican and US price and labor-market statistics. Confirm the source metadata and redistribution terms before reuse.

## Author

María Harfush. Derived from the empirical evidence in *Efectos de la política económica sobre la dinámica inflacionaria* (undergraduate thesis, UNAM).
