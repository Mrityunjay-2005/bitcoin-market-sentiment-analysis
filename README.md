<p align="center">
  <img src="docs/project-banner.svg" width="960" alt="Bitcoin Market Sentiment · An exploratory study of sentiment and trader outcomes">
</p>

# Bitcoin Market Sentiment

An exploratory study comparing Bitcoin Fear & Greed Index categories with historical trader activity and outcomes. Completed as an internship assessment.

## Start here

- [Project report](PrimeTrade_Report.pdf) for the methodology and reported findings.
- [Analysis notebook](PrimeTrade.ipynb) to inspect data cleaning, feature engineering, joins, charts, and statistical testing.
- [Sentiment data](data/fear_greed_index.csv) and [historical trade data](data/historical_data.csv) for the analysis inputs.

## Methods

The notebook uses one-way ANOVA to compare closed PnL and trade size across sentiment categories, Pearson correlation for trade size and closed PnL, and a chi-square test for the relationship between profitability flags and sentiment. The findings describe associations in the supplied data.

## Run locally

```bash
python -m pip install -r requirements.txt
jupyter notebook PrimeTrade.ipynb
```
