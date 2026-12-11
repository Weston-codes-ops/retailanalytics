# Dataset Profile

**Workbook:** `data/raw/superstore_db.xlsx`  
**Profile scope:** Workbook sheets and their loaded dimensions, columns, and inferred data types. The raw workbook was not modified.

Shapes are reported as `(rows, columns)`. Data types are those inferred when each sheet is loaded with pandas.

## Orders

**Shape:** `(10194, 21)`

| Column | Data type |
|---|---|
| Row ID | int64 |
| Order ID | str |
| Order Date | datetime64[us] |
| Ship Date | datetime64[us] |
| Ship Mode | str |
| Customer ID | str |
| Customer Name | str |
| Segment | str |
| Country/Region | str |
| City | str |
| State/Province | str |
| Postal Code | object |
| Region | str |
| Product ID | str |
| Category | str |
| Sub-Category | str |
| Product Name | str |
| Sales | float64 |
| Quantity | int64 |
| Discount | float64 |
| Profit | float64 |

## Returns

**Shape:** `(296, 2)`

| Column | Data type |
|---|---|
| Order ID | str |
| Returned | str |

## People

**Shape:** `(4, 2)`

| Column | Data type |
|---|---|
| Regional Manager | str |
| Region | str |