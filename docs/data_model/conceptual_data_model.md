# Conceptual Data Model

1. Purpose

This document defines the main business entities within the MarketPulse platform and their relationships.

The conceptual data model provides a business-oriented representation of the information managed by the platform, independent of the underlying database implementation.

2. Core Business Entities

2.1 Company

Represents a business organization whose financial instruments are available on a stock exchange.

Examples:

-Apple
-Microsoft
-NVIDIA

2.2 Security

Represents a financial instrument issued by a company and available for trading.

Attributes include:

-Ticker symbol
-Security name
-Security type
-Exchange
-Currency

2.3 Exchange

Represents a marketplace where securities are traded.

Examples:

-NASDAQ
-New York Stock Exchange (NYSE)

2.4 Sector

Represents a broad economic classification of a company's business activities.

Examples:

-Information Technology
-Healthcare
-Financials

2.5 Industry

Represents a more specific classification within a sector.

Examples:
-Semiconductors
-Software
-Insurance

2.6 Trading Date

Represents a date on which a security may have a market observation.

2.7 Market Observation

Represents the observed market data for a particular security on a particular trading date.

Attributes include:

-Open price
-High price
-Low price
-Close price
-Adjusted close price
-Trading volume

3. Business Relationships

A company can issue one or more securities.

Each security is issued by one company.

A security is listed on an exchange.

An exchange can list many securities.

A company belongs to a sector and an industry.

A security can have multiple market observations over time.

Each market observation belongs to one security and one trading date.

A trading date can have market observations for many securities.

4. Initial Data Grain

The central market observation dataset has the following grain:

One record per security per trading date.

5. Future Extensions

The conceptual model may later be extended with:

Financial Statement Observation.

Economic Indicator.

Economic Observation.

Dividend.

Stock Split.

Corporate Action.
