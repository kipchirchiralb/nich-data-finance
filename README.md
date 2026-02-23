# EUR/USD Historical Data

This repository contains historical EUR/USD (Euro to US Dollar) currency exchange rate data sourced from Yahoo Finance.

## Data Source

The data is obtained from Yahoo Finance's historical data API for the EURUSD=X ticker symbol.

**Source URL:** https://finance.yahoo.com/quote/EURUSD%3DX/history/?period1=1571875200&period2=1771844802

**Time Period:** From October 24, 2019 to February 23, 2026 (approximately)

## Files

- `data.js` - Raw data in JavaScript object format (Yahoo Finance API response)
- `data.csv` - Clean CSV format suitable for data analysis and machine learning
- `convert_to_csv.js` - Script used to convert JS data to CSV format

## CSV Data Format

The `data.csv` file contains the following columns:

- **Date**: Trading date in YYYY-MM-DD format
- **Open**: Opening price for the trading day
- **High**: Highest price during the trading day
- **Low**: Lowest price during the trading day
- **Close**: Closing price for the trading day
- **Volume**: Trading volume (typically 0 for currency pairs)

### Sample CSV Data

```csv
Date,Open,High,Low,Close,Volume
2019-10-23,1.113263,1.116570,1.109385,1.113239,0
2019-10-24,1.110445,1.112595,1.108045,1.110396,0
2019-10-28,1.108475,1.110667,1.107714,1.108426,0
...
```

## Usage

### Loading CSV Data in Python

```python
import pandas as pd

# Load the data
df = pd.read_csv('data.csv', parse_dates=['Date'], index_col='Date')

# Basic analysis
print(df.head())
print(f"Data shape: {df.shape}")
print(f"Date range: {df.index.min()} to {df.index.max()}")
```

### Loading CSV Data in R

```r
# Load the data
data <- read.csv('data.csv')
data$Date <- as.Date(data$Date)

# Basic analysis
head(data)
summary(data)
```

### JavaScript Object Structure

The data is stored in `data.js` as a JavaScript object with the following structure:

```javascript
const data = {
  chart: {
    result: [
      {
        meta: {
          // Metadata about the currency pair
          currency: "USD",
          symbol: "EURUSD=X",
          instrumentType: "CURRENCY",
          // ... other metadata
        },
        timestamp: [
          // Array of Unix timestamps (seconds since epoch)
          1571871600, 1571958000, // ...
        ],
        indicators: {
          quote: [
            {
              low: [/* Low prices */],
              high: [/* High prices */],
              open: [/* Open prices */],
              close: [/* Close prices */],
              volume: [/* Volume data (usually 0 for forex) */]
            }
          ]
        }
      }
    ]
  }
};
```

## Data Characteristics

- **Total Records**: 1,653 trading days
- **Frequency**: Daily (1d)
- **Timezone**: GMT (Europe/London)
- **Price Precision**: 6 decimal places
- **Volume**: Typically 0 for currency pairs (Yahoo Finance limitation)
- **Date Range**: October 23, 2019 - February 23, 2026

## Notes

- Volume data is typically 0 for currency pairs as Yahoo Finance doesn't provide reliable volume data for forex markets
- All prices are in USD (base currency is EUR, quote currency is USD)
- The data includes weekends and holidays, which may have different trading characteristics
- Prices are OHLC (Open, High, Low, Close) data suitable for technical analysis

## License

This data is provided as-is for educational and research purposes. Please refer to Yahoo Finance's terms of service for usage restrictions on their data.