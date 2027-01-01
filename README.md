# EFN430 Financial Analytics and Coding: Data

This repository contains the three datasets used in EFN430 at Queensland University of Technology.

| Data | Files | One row is | Used in |
|---|---|---|---|
| **Stocks** | `year2020.txt` to `year2024.txt` | one stock on one trading day | Assignments 1 and 2 |
| **Market index** | `sp500.txt` | the S&P 500 index on one trading day | Lectures, Assignments 1 and 2 |
| **Houses** | `ames_clean.txt` | one house that was sold | Lectures and tutorials |

> For students enrolled in EFN430 only. Please do not share or repost the data.

## 1. Stock data

Daily data of the 500 largest US stocks, 2020 to 2024. There is one file per year, with about 125,000 rows each. The columns are separated by tabs.

### Variables

| Variable | Meaning | Unit |
|---|---|---|
| `ticker` | The stock, for example `AAPL` for Apple | text |
| `date` | Trading day | YYYY-MM-DD |
| `price` | Closing price, adjusted for stock splits but not for dividends | US$ |
| `marketcap` | Market value of the stock: price × number of shares on that day | US$ million |
| `return` | Daily return, including dividends | 0.01 = 1% |
| `turnover` | Shares traded on that day ÷ all shares of the stock | 0.01 = 1% |

### Good to know

- **Which stocks?** For each year, we take the 500 US common stocks with the largest market value on the last trading day of the year before. These stocks stay in the file for the whole year. ETFs, real estate investment trusts (REITs) and companies registered outside the US are not included.
- **The list changes every year.** A stock can be in the 2022 file but not in the 2021 file.
- **Some stocks stop during a year**, for example because the company was bought. So there are 500 stocks at the start of each year, and slightly fewer at the end.
- **Use `return` for all returns.** Do not calculate returns from `price`, because `price` does not include dividends.
- **One stock, one ticker.** If a company changed its ticker, we use the latest one in all years. For example, Facebook is `META` in every file.
- **Tickers with a number.** `BF`, `BRK`, `CZR` and `UHAL` each stand for two different stocks. Here a number is added to the ticker, so that you can tell them apart.

Source: calculated from CRSP data, accessed through WRDS.

### Read the data in Python

```python
import pandas as pd

url = 'https://raw.githubusercontent.com/jialigggg/EFN430_data/main/'
files = [url + f'year{y}.txt' for y in range(2020, 2025)]
stocks = pd.concat([pd.read_csv(f, sep='\t', parse_dates=['date']) for f in files])
stocks.head()
```

## 2. Market index

The S&P 500 Total Return index on every trading day from January 1997 to December 2026. The columns are separated by tabs. We use this index as **the market**, for example to estimate beta.

### Variables

| Variable | Meaning | Unit |
|---|---|---|
| `date` | Trading day | YYYY-MM-DD |
| `level` | Closing level of the S&P 500 Total Return index (dividends included) | index points |

### Good to know

- **The return of the market** is the percentage change of `level` from one trading day to the next.
- The lectures use all 30 years. The assignments use 2020 to 2024.

Source: Yahoo Finance, symbol `^SP500TR`.

### Read the data in Python

```python
import pandas as pd

url = 'https://raw.githubusercontent.com/jialigggg/EFN430_data/main/'
sp500 = pd.read_csv(url + 'sp500.txt', sep='\t', parse_dates=['date'], index_col='date')
market = sp500['level'].pct_change()      # daily return of the market
market.tail()
```

## 3. House data

2,925 houses sold in Ames, Iowa (USA) between 2006 and 2010. The columns are separated by tabs.

### Variables

| Variable | Meaning | Unit |
|---|---|---|
| `price` | Sale price | US$ |
| `area` | Living area above ground | square metres |
| `bedrooms` | Number of bedrooms above ground (basement not counted) | number |
| `year_built` | Year in which the house was built | year |
| `quality` | Overall material and finish of the house | 1 (very poor) to 10 (very excellent) |
| `garage` | Does the house have a garage? | 1 = yes, 0 = no |
| `aircon` | Does the house have central air conditioning? | 1 = yes, 0 = no |

### Good to know

- The original dataset has 2,930 houses and about 80 variables. We keep 7 variables, and leave out 5 unusually large houses (more than 4,000 square feet, about 372 square metres).
- The original living area is in square feet. We changed it to square metres.
- There are no missing values.

Source: De Cock, D. (2011). Ames, Iowa: Alternative to the Boston Housing Data as an End of Semester Regression Project. *Journal of Statistics Education*, 19(3).

### Read the data in Python

```python
import pandas as pd

url = 'https://raw.githubusercontent.com/jialigggg/EFN430_data/main/'
homes = pd.read_csv(url + 'ames_clean.txt', sep='\t')
homes.head()
```
