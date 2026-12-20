# Logical Data Model

## 1. Purpose

This document defines the logical data model for the MarketPulse platform.

It describes the core entities, their attributes, primary keys (PK), foreign keys (FK), relationships, and data integrity rules.

The logical data model serves as the foundation for the physical PostgreSQL database schema.

## 2. Modeling Principles

The following principles guide the design:

- **Surrogate keys:** Each entity uses an internally generated primary key.
- **Referential integrity:** Foreign keys maintain relationships between entities.
- **Normalization:** Business entities are separated to minimize unnecessary duplication.
- **Data integrity:** Constraints prevent invalid and duplicate records.
- **Historical preservation:** The architecture should support tracking changes to business classifications over time.
- **Separation of concerns:** Company information, tradable securities, and market observations are represented independently.

## 3. Entity Definitions

### 3.1 Company

**Description:** Represents a business organization that issues financial instruments.

| Attribute | Data Type (Logical) | Key | Description |
|---|---|---|---|
| company_id | Integer | PK | Unique internal company identifier |
| company_name | String | | Official company name |
| cik | String | | SEC Central Index Key, when available |
| industry_id | Integer | FK | Associated industry |

### 3.2 Security

**Description:** Represents a financial instrument issued by a company and available for trading.

| Attribute | Data Type (Logical) | Key | Description |
|---|---|---|---|
| security_id | Integer | PK | Unique internal security identifier |
| ticker_symbol | String | | Trading symbol |
| security_name | String | | Name of the security |
| security_type | String | | Type of security |
| company_id | Integer | FK | Issuing company |
| exchange_id | Integer | FK | Listing exchange |
| currency | String | | Trading currency |

### 3.3 Exchange

**Description:** Represents a marketplace where securities are traded.

| Attribute | Data Type (Logical) | Key | Description |
|---|---|---|---|
| exchange_id | Integer | PK | Unique internal exchange identifier |
| exchange_name | String | | Official exchange name |
| exchange_code | String | | Exchange identifier |
| country | String | | Country where the exchange operates |

### 3.4 Sector

**Description:** Represents a broad classification of a company's economic activity.

| Attribute | Data Type (Logical) | Key | Description |
|---|---|---|---|
| sector_id | Integer | PK | Unique internal sector identifier |
| sector_name | String | | Sector name |

### 3.5 Industry

**Description:** Represents a specific classification of business activity within a sector.

| Attribute | Data Type (Logical) | Key | Description |
|---|---|---|---|
| industry_id | Integer | PK | Unique internal industry identifier |
| industry_name | String | | Industry name |
| sector_id | Integer | FK | Parent sector |

### 3.6 Market Observation

**Description:** Represents daily market data for a particular security on a particular trading date.

**Grain:** One record per security per trading date.

| Attribute | Data Type (Logical) | Key | Description |
|---|---|---|---|
| observation_id | Integer | PK | Unique internal observation identifier |
| security_id | Integer | FK | Observed security |
| trading_date | Date | | Trading date |
| open_price | Decimal | | Opening price |
| high_price | Decimal | | Highest price |
| low_price | Decimal | | Lowest price |
| close_price | Decimal | | Closing price |
| adjusted_close | Decimal | | Adjusted closing price |
| volume | Big Integer | | Trading volume |

## 4. Entity Relationships

| Parent Entity | Child Entity | Cardinality | Relationship Description |
|---|---|---|---|
| Sector | Industry | 1:N | A sector can contain multiple industries |
| Industry | Company | 1:N | An industry can contain multiple companies |
| Company | Security | 1:N | A company can issue multiple securities |
| Exchange | Security | 1:N | An exchange can list multiple securities |
| Security | Market Observation | 1:N | A security can have multiple daily market observations |

### 4.1 Relationship Constraints

- Every industry must belong to one sector.
- Every company must be associated with an industry in the initial model.
- Every security must be associated with one company.
- Every security must be associated with one exchange.
- Every market observation must reference one existing security.

## 5. Data Integrity Rules

### 5.1 Primary Keys

Every entity must have a unique primary key.

Primary keys are internally generated surrogate identifiers rather than external business identifiers.

### 5.2 Foreign Keys

Foreign keys must reference existing records in their respective parent entities.

This ensures referential integrity across the database.

### 5.3 Unique Constraints

The following uniqueness rules should be enforced:

| Entity | Attribute(s) | Constraint |
|---|---|---|
| Sector | sector_name | UNIQUE |
| Industry | sector_id, industry_name | UNIQUE |
| Exchange | exchange_code | UNIQUE |
| Security | exchange_id, ticker_symbol | UNIQUE |
| Market Observation | security_id, trading_date | UNIQUE |

The composite uniqueness constraint on Market Observation prevents duplicate daily observations for the same security.

### 5.4 Market Data Validation

Market observations must satisfy the following conditions:

- Prices must be greater than zero.
- Trading volume must be non-negative.
- High price must be greater than or equal to low price.
- Open and close prices must fall within the daily low-high range.
- Trading dates must be valid dates.

## 6. Design Decisions

### 6.1 Surrogate Keys

Internal surrogate keys are used as primary keys.

This separates database identification from external business identifiers such as ticker symbols and SEC CIKs.

### 6.2 Company and Security Separation

Company and Security are modeled as separate entities.

A company represents a business organization, whereas a security represents a tradable financial instrument.

This allows one company to issue multiple securities.

### 6.3 Sector and Industry Hierarchy

Sector and Industry are represented as separate entities.

An industry belongs to one sector, while a sector can contain multiple industries.

Companies are associated with industries, allowing sector classification to be derived through the industry relationship.

### 6.4 Market Observation Grain

Market Observation has the grain of one record per security per trading date.

A composite unique constraint on security_id and trading_date ensures that this grain is maintained.

### 6.5 Historical Classification

The initial model associates each company with one industry.

Future implementation should preserve historical classification changes using Slowly Changing Dimension Type 2 (SCD Type 2).

This will allow historical market analysis using the company classification that was valid at a particular point in time.

### 6.6 Ticker Symbol Management

Ticker symbols are not used as primary keys because they can change over time.

Internal security identifiers provide stable references within the platform.

## 7. Future Extensions

The logical model may be extended with additional entities:

| Entity | Purpose |
|---|---|
| Financial Statement Observation | Stores company financial statement data |
| Economic Indicator | Defines macroeconomic indicators |
| Economic Observation | Stores historical economic indicator values |
| Dividend | Records dividend distributions |
| Stock Split | Records stock split events |
| Corporate Action | Records events affecting securities |

These entities are not included in the initial implementation.
