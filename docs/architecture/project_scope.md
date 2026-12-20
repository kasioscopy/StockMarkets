

## 1. Project Objective

Build a stock market intelligence data platform that demonstrates
data engineering and data architecture capabilities.

The platform will collect, store, transform, and serve financial
market data for analytical use.

## 2. Initial Scope

The first version will focus on:

- 10 selected US-listed companies.
- Daily historical stock prices.
- Company and security reference information.
- PostgreSQL as the primary database.
- Python-based data ingestion.
- SQL-based data transformations.

## 3. Initial Data Sources

| Source | Data | Purpose |
|---|---|---|
| Alpha Vantage | Daily stock prices | Market data |

SEC EDGAR and FRED will be considered for later versions.

## 4. Core Business Entities

- Company
- Security
- Exchange
- Sector
- Industry
- Trading Date
- Market Observation

## 5. Initial Analytical Requirements

The platform should eventually support:

- Daily stock returns.
- Moving averages (20, 50, and 200 days).
- Trading volume analysis.
- Historical price comparisons.
- Stock performance comparisons.

## 6. Out of Scope for the First Version

- Real-time market data.
- Automated trading.
- Investment recommendations.
- Complex machine learning models.