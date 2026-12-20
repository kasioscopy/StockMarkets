# MarketPulse — Entity Relationship Diagram

## 1. Purpose

This diagram provides a visual representation of the MarketPulse logical data model.

It illustrates the core entities, their attributes, primary keys (PK), foreign keys (FK), and relationships.

## 2. Entity Relationship Diagram

```mermaid
erDiagram

    SECTOR ||--o{ INDUSTRY : contains

    INDUSTRY ||--o{ COMPANY : classifies

    COMPANY ||--o{ SECURITY : issues

    EXCHANGE ||--o{ SECURITY : lists

    SECURITY ||--o{ MARKET_OBSERVATION : has

    SECTOR {
        int sector_id PK
        string sector_name UK
    }

    INDUSTRY {
        int industry_id PK
        string industry_name
        int sector_id FK
    }

    COMPANY {
        int company_id PK
        string company_name
        string cik
        int industry_id FK
    }

    SECURITY {
        int security_id PK
        string ticker_symbol
        string security_name
        string security_type
        string currency
        int company_id FK
        int exchange_id FK
    }

    EXCHANGE {
        int exchange_id PK
        string exchange_name
        string exchange_code UK
        string country
    }

    MARKET_OBSERVATION {
        int observation_id PK
        int security_id FK
        date trading_date
        decimal open_price
        decimal high_price
        decimal low_price
        decimal close_price
        decimal adjusted_close
        bigint volume
    }
```

## 3. Relationship Description

| Relationship | Cardinality | Description |
|---|---|---|
| Sector - Industry | 1:N | A sector can contain multiple industries |
| Industry - Company | 1:N | An industry can classify multiple companies |
| Company - Security | 1:N | A company can issue multiple securities |
| Exchange - Security | 1:N | An exchange can list multiple securities |
| Security - Market Observation | 1:N | A security can have multiple daily observations |

## 4. Key Constraints

- Every entity has a primary key.
- Foreign keys maintain referential integrity.
- Each industry belongs to one sector.
- Each company belongs to one industry in the initial model.
- Each security is associated with one company and one exchange.
- Each market observation belongs to one security.
- A security can have at most one market observation per trading date.

### 4.1 Composite Unique Constraint

The following constraint maintains the grain of the Market Observation entity:

```sql
UNIQUE (security_id, trading_date)
```

## 5. Diagram Notation

| Symbol | Meaning |
|---|---|
| PK | Primary Key |
| FK | Foreign Key |
| UK | Unique Key |
| `||` | Exactly one |
| `o{` | Zero or many |
| `||--o{` | One-to-many relationship |

## 6. Scope

This ERD represents the initial logical data model.

Future extensions may introduce financial statement observations, economic indicators, dividends, stock splits, and historical company classifications.