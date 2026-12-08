# 📊 COT Report Analyzer

Streamlit dashboard that scrapes and analyses the CFTC **Commitments of Traders** reports to track how large speculators are positioned across FX, equity indices, metals, energy and crypto futures.

> **Credits:** co-developed with [Sanji-dev](https://github.com/Sanji-dev), based on the original [COT-analysis-app](https://github.com/Sanji-dev/COT-analysis-app) (MIT License). This repository is an English-language version.

**Stack:** Python · pandas · BeautifulSoup · Streamlit · matplotlib / seaborn

## Run it

```bash
pip install -r requirements.txt
streamlit run Accueil_a.py
```

`main_scraper_a.py` refreshes the CSV files in `csv_folder/` from cftc.gov.

The goal of this tool is to make it easier to analyze **Commitments of Traders** reports from [cftc.gov](https://www.cftc.gov/).

## What is the COT?

The Commitment of Traders report is a weekly publication that reveals the net long and short positions taken by speculative and institutional traders.
It shows how large institutions are positioned in the financial markets. From this, we can infer the direction in which most liquidity (order flow) is oriented.

#### Learn more

To understand how to use a report and what it contains, visit **[https://www.cftc.gov/MarketReports/CommitmentsofTraders/AbouttheCOTReports/index.htm](https://www.cftc.gov/MarketReports/CommitmentsofTraders/AbouttheCOTReports/index.htm)**

## Objective

The retrieved data are **non-commercial futures** positions, mainly for the major forex currencies.
💵 💴 💶 💷
The aim is to infer the **Smart Money order flow** as probabilistically as possible based on our analyses.

## Applications

### ⚖️ Asset Comparator

The asset comparator helps identify the buy and sell order flow of a given asset, then compare it with another asset.
The tables show all weekly COT reports published over the past several months.
Thus, two negatively correlated assets will show that the asset pair tends toward a strong order flow.

#### Example

* The number of **longs** on EUR keeps **increasing**.
* The number of **shorts** on USD keeps **increasing**.

**Conclusion**: A **long setup** on the EUR/USD pair is preferable.

### 💸 Top Metrics

An algorithm identifies and ranks the assets that received the largest injections of positions, according to the most recent **Commitments of Traders** reports published on the latest Friday.

#### Step 1: First pass on each asset

For a given asset:

1. Retrieve the **long position volume** from the latest report (long additions + short closures).
2. Retrieve the **short position volume** from the latest report (short additions + long closures).
3. Compute the difference between long and short volumes to identify the order flow.
4. Repeat the same process for all previous reports (data sample of about one year, since January 4, 2022).
5. Rank all **long** volumes on one side and all **short** volumes on the other side, **from largest to smallest**.
6. Using this ranking, compare the latest injected position volume with all previously injected volumes.
7. The higher the rank of the latest injected volume, the more interesting the asset likely is due to strong order flow.
8. *(Example: If the latest injected volume ranks 1st, then it’s the largest order injection of the year for that asset.)*

#### Step 2: New sorting

Finally, we produce a new ranking made up of the **rank of the latest injected volumes** for each asset (from Step 1).
This ranking is shown below as a metric.

![image](https://user-images.githubusercontent.com/80407460/207116695-ca7cfd49-18ed-4b17-813e-81aa96235bfd.png)

# Assets & Data sources

| Asset              | Symbol  | Type            | Data source                                                                                      |
| ------------------ | ------- | --------------- | ------------------------------------------------------------------------------------------------ |
| US Dollar          | USD     | Major currency  | [https://www.cftc.gov/dea/futures/deanybtsf.htm](https://www.cftc.gov/dea/futures/deanybtsf.htm) |
| Euro               | EUR     | Major currency  | [https://www.cftc.gov/dea/futures/deacmesf.htm](https://www.cftc.gov/dea/futures/deacmesf.htm)   |
| Japanese Yen       | JPY     | Major currency  | [https://www.cftc.gov/dea/futures/deacmesf.htm](https://www.cftc.gov/dea/futures/deacmesf.htm)   |
| Australian Dollar  | AUD     | Major currency  | [https://www.cftc.gov/dea/futures/deacmesf.htm](https://www.cftc.gov/dea/futures/deacmesf.htm)   |
| New Zealand Dollar | NZD     | Major currency  | [https://www.cftc.gov/dea/futures/deacmesf.htm](https://www.cftc.gov/dea/futures/deacmesf.htm)   |
| Canadian Dollar    | CAD     | Major currency  | [https://www.cftc.gov/dea/futures/deacmesf.htm](https://www.cftc.gov/dea/futures/deacmesf.htm)   |
| Swiss Franc        | CHF     | Major currency  | [https://www.cftc.gov/dea/futures/deacmesf.htm](https://www.cftc.gov/dea/futures/deacmesf.htm)   |
| Mexican Peso       | MXN     | Minor currency  | [https://www.cftc.gov/dea/futures/deacmesf.htm](https://www.cftc.gov/dea/futures/deacmesf.htm)   |
| Brazilian Real     | BRL     | Minor currency  | [https://www.cftc.gov/dea/futures/deacmesf.htm](https://www.cftc.gov/dea/futures/deacmesf.htm)   |
| South African Rand | ZAR     | Minor currency  | [https://www.cftc.gov/dea/futures/deacmesf.htm](https://www.cftc.gov/dea/futures/deacmesf.htm)   |
| Bitcoin            | BTC     | Cryptocurrency  | [https://www.cftc.gov/dea/futures/deacmesf.htm](https://www.cftc.gov/dea/futures/deacmesf.htm)   |
| Ethereum           | ETH     | Cryptocurrency  | [https://www.cftc.gov/dea/futures/deacmesf.htm](https://www.cftc.gov/dea/futures/deacmesf.htm)   |
| NASDAQ-100         | NASDAQ  | Index           | [https://www.cftc.gov/dea/futures/deacmesf.htm](https://www.cftc.gov/dea/futures/deacmesf.htm)   |
| S\&P 500           | S\&P500 | Index           | [https://www.cftc.gov/dea/futures/deacmesf.htm](https://www.cftc.gov/dea/futures/deacmesf.htm)   |
| Dow Jones          | DJ      | Index           | [https://www.cftc.gov/dea/futures/deacbtsf.htm](https://www.cftc.gov/dea/futures/deacbtsf.htm)   |
| Oil                | OIL     | Depleting asset | [https://www.cftc.gov/dea/futures/deanymesf.htm](https://www.cftc.gov/dea/futures/deanymesf.htm) |
| Gas                | GAS     | Depleting asset | [https://www.cftc.gov/dea/futures/deanymesf.htm](https://www.cftc.gov/dea/futures/deanymesf.htm) |
| Silver             | SILVER  | Metals          | [https://www.cftc.gov/dea/futures/deacmxsf.htm](https://www.cftc.gov/dea/futures/deacmxsf.htm)   |
| Copper             | COPPER  | Metals          | [https://www.cftc.gov/dea/futures/deacmxsf.htm](https://www.cftc.gov/dea/futures/deacmxsf.htm)   |
| Gold               | GOLD    | Metals          | [https://www.cftc.gov/dea/futures/deacmxsf.htm](https://www.cftc.gov/dea/futures/deacmxsf.htm)   |

## License

MIT License, see [LICENSE](LICENSE). Original copyright © 2022 Sanji-moku.
