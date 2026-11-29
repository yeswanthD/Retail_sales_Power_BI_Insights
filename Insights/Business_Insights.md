# Maven Roasters – Business Insights & Recommendations

## 1. Executive summary

This analysis examines Maven Roasters transaction data from January through June 2023. The dataset contains **149,116 transaction records** across **3 store locations**, **9 product categories**, and approximately **80 distinct products**.

| KPI | Result |
|---|---:|
| Total revenue | $698,812.33 |
| Total quantity sold | 214,470 |
| Transaction records | 149,116 |
| Average revenue per transaction record* | $4.69 |
| Store locations | 3 |
| Product categories | 9 |

\*This average uses the available transaction-record count as the denominator. Confirm whether `transaction_id` is unique per row or whether multiple rows can belong to one customer transaction before labelling this as average order value.

## 2. Store performance

| Store | Revenue | Share of total revenue |
|---|---:|---:|
| Hell's Kitchen | $236,511.17 | 33.84% |
| Astoria | $232,243.91 | 33.23% |
| Lower Manhattan | $230,057.25 | 32.92% |

### Interpretation

- Hell's Kitchen generated the highest revenue among the three stores.
- Revenue is relatively evenly distributed across the locations; no single store dominates the total.
- The gap between the highest- and lowest-revenue stores is modest compared with overall revenue.

### Recommendations

1. Compare store-level transaction counts and average basket value, not revenue alone.
2. Review staffing and inventory against each location's hourly demand profile.
3. Investigate whether product mix, promotions, or local customer patterns explain the small revenue differences.
4. Replicate successful practices across locations only after validating the underlying drivers.

## 3. Product category performance

The completed exploratory analysis identified **Coffee as the leading product category by revenue**.

### Recommendations

- Protect availability of high-demand coffee products during peak periods.
- Review category-level revenue, quantity, and contribution together; high volume does not always mean high revenue or margin.
- Evaluate complementary product bundles, such as pairing beverages with bakery items, using transaction-level basket analysis.
- Review slow-moving products before changing assortment; consider seasonality and stock availability.

## 4. Time-based sales analysis

The Python analysis examined monthly trends, weekday versus weekend performance, and hourly sales distribution.

These views can support operational decisions, but specific peak periods and month-to-month changes should be quoted only after checking the underlying grouped results or Power BI visuals. This document intentionally avoids inventing peak hours or growth rates.

### Recommendations

- Align employee schedules with observed hourly transaction demand.
- Compare weekday and weekend product mix before planning promotions.
- Track monthly revenue and quantity together to distinguish price/mix effects from changes in demand.
- Check whether unusual monthly changes are caused by operating days, stock availability, or promotions.

## 5. Management KPI scorecard

| KPI | Why it matters |
|---|---|
| Total Revenue | Tracks overall sales performance |
| Total Quantity | Measures unit demand |
| Distinct Transactions | Measures transaction volume |
| Average Order Value | Indicates average spend per actual transaction |
| Revenue by Store | Compares location performance |
| Revenue by Category | Shows product category contribution |
| Revenue MoM % | Tracks month-over-month movement |
| Revenue per Operating Hour | Helps compare trading efficiency |
| Product Contribution % | Identifies products with a large share of revenue |

Use a distinct transaction/order identifier for Average Order Value. If the source transaction ID represents individual line records rather than a complete customer order, group the relevant lines into orders before calculating it.

## 6. Suggested next analysis

To turn these findings into stronger business recommendations, the next iteration should quantify:

- Top and bottom products by revenue and quantity.
- Category contribution percentages.
- Peak sales hours and weekday patterns.
- Month-over-month revenue and quantity changes.
- Basket combinations and cross-sell opportunities.
- Store-level average order value and revenue per operating hour.
- Gross margin, if product cost data becomes available.

## 7. Data limitations

- The dataset covers January–June 2023 only; it is not sufficient by itself for year-over-year comparisons.
- The supplied data includes unit price and quantity but does not provide product cost, so revenue should not be described as profit.
- Store revenue differences do not explain their causes. Further analysis is required before attributing performance to staffing, promotions, location, or customer behavior.
- The average revenue per record shown above is not necessarily average order value unless the transaction identifier's grain is confirmed.

## 8. Conclusion

The six-month dataset provides a useful baseline for monitoring sales across stores, categories, and time periods. Hell's Kitchen leads the stores by revenue, while Coffee is the leading category. The next step is to connect these descriptive findings to quantified demand patterns, transaction-level basket analysis, and operational context before making investment or staffing decisions.

---

**Project:** Maven Roasters Sales Analysis  
**Tools:** Python, Pandas, SQL Server, Power BI, DAX  
