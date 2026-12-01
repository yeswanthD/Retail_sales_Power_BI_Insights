# Data Dictionary — Maven Roasters Sales

## 1. Purpose

This document describes the source fields and the analytical fields used in the Maven Roasters coffee shop sales analysis. It is intended to make the dataset easier to understand, validate, and reuse in Python, SQL Server, and Power BI.

## 2. Dataset overview

| Attribute | Description |
|---|---|
| Dataset | Maven Roasters Coffee Shop Sales |
| Analysis period | January–June 2023 |
| Rows observed | 149,116 |
| Source format | CSV |
| Field delimiter | Pipe (`|`) |
| Stores represented | 3 |
| Product categories observed | 9 |
| Distinct products observed | Approximately 80 |

The source file is pipe-delimited. When loading it with pandas, specify `sep="|"` rather than relying on the default comma delimiter.

## 3. Source columns

| Column | Meaning | Recommended data type | Notes |
|---|---|---|---|
| `transaction_id` | Identifier associated with a transaction record | Integer or text | Treat as an identifier, not a measure. The analyzed file contained 149,116 distinct IDs. |
| `transaction_date` | Calendar date of the transaction | Date | Parse to a date/datetime type before time-based analysis. |
| `transaction_time` | Time of the transaction | Time or text | Source values are represented as clock times; parse before extracting the hour. |
| `transaction_qty` | Number of units in the record | Whole number | Used with unit price to calculate revenue. |
| `store_id` | Identifier for the store | Integer or text | Treat as a categorical identifier, not a quantity to sum. |
| `store_location` | Store location/name | Text | The three observed locations are Astoria, Hell's Kitchen, and Lower Manhattan. |
| `product_id` | Identifier for the product | Integer or text | Treat as a categorical identifier. |
| `unit_price` | Price per unit | Decimal number | Monetary value; project reporting uses USD. |
| `product_category` | Broad product category | Text | Nine categories were observed in the analyzed dataset. |
| `product_type` | More specific product type | Text | Useful for category and product mix analysis. |
| `product_detail` | Product description/detail | Text | Used to distinguish individual products; approximately 80 distinct products were observed. |

Recommended types are guidance for loading and modeling; confirm the actual imported types in the tool being used. Preserve identifiers as text if leading zeros or non-numeric identifier formats are possible.

## 4. Derived analytical columns

These fields are created during analysis; they are not additional source columns.

| Derived field | Definition | Purpose |
|---|---|---|
| `revenue` | `transaction_qty * unit_price` | Sales value attributed to each source record. |
| `transaction_hour` | Hour component extracted from `transaction_time` | Hour-of-day sales analysis. |
| `month` | Month number extracted from `transaction_date` | Chronological month grouping and sorting. |
| `month_name` | Month name derived from `transaction_date` | Readable monthly reporting labels. |
| `weekday` | Weekday number derived from `transaction_date` | Weekday-level grouping; in pandas, Monday is 0 and Sunday is 6. |
| `day_name` | Weekday name derived from `transaction_date` | Readable day-of-week reporting. |
| `day_type` | Weekday or Weekend classification | Weekday-versus-weekend comparisons. |

### Revenue calculation

```python
df["revenue"] = df["transaction_qty"] * df["unit_price"]
```

Revenue is a derived sales measure. It is not profit: the source dataset does not provide product costs, operating expenses, or margin data.

## 5. Dataset grain and interpretation

The analysis was performed at the source-record level. In the analyzed file, the row count and distinct `transaction_id` count were both 149,116. Confirm this property again if the source file is replaced or transformed.

Do not automatically assume that a transaction ID always represents a multi-line basket or that each row is a complete customer visit. Validate the source's transaction grain before labeling a metric as average order value (AOV) or using transaction IDs to aggregate basket-level behavior.

## 6. Data quality and validation rules

Use these checks when importing a refreshed copy of the dataset:

1. Confirm the file is parsed with the pipe delimiter and that all expected columns are present.
2. Check missing values in every source column.
3. Check exact duplicate rows and investigate repeated identifiers according to the intended data grain.
4. Parse transaction dates and times; investigate invalid or out-of-period values.
5. Investigate non-positive quantities and unit prices rather than silently accepting them.
6. Recalculate revenue as quantity multiplied by unit price and reconcile totals after transformations.
7. Check that store and product category values are consistent and spelled consistently.
8. Flag unusual prices, quantities, or revenue values for investigation. Do not remove outliers automatically without a documented business reason.

## 7. Modeling guidance

- Use `transaction_date` to create or relate to a dedicated calendar/date table in Power BI.
- Use whole-number or text identifiers for relationships as appropriate; do not sum ID columns.
- Use decimal/fixed-decimal types for `unit_price` and `revenue` to avoid unnecessary floating-point rounding in financial reporting.
- Keep source columns distinct from derived columns so that calculations remain traceable.
- Document any filters, exclusions, or transformations applied to future versions of the dataset.

## 8. Known limitations

- The available analysis period is January through June 2023. Year-over-year comparisons require prior-year data and should not be interpreted as available from this six-month extract alone.
- No customer identifier, product cost, discount, tax, or profit field is included in the listed source schema.
- Revenue represents calculated sales value based on quantity and unit price; it should not be described as profit.
