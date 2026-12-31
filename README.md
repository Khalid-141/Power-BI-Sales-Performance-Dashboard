# Power BI Sales Performance Dashboard

Sales performance analysis across three divisions, January 2024 to December 2026.

**All data in this project is invented sample data.** It does not describe any real company, customer or person.

## Preview

![Dashboard preview](dashboard_preview.png)

*Preview image generated with Python. It is not a screenshot of a Power BI report.*

## Data

`sales_sample_data.csv` has 20,000 sales lines: date, invoice mode, location, customer, salesperson, division, category, brand, product, quantity and net amount. Negative values are returns.

## Project process

### 1. Data preparation

- Generated the sample data with Python, one row per sales line.
- Used codes for customers, salespeople, brands and products.
- Stored dates without times, with returns as negative quantities and amounts.

### 2. Transformation (Power Query)

In Power BI Desktop: **Get data > Blank query > Advanced Editor**. Paste this, change the file path, and name the query `Sales`.

```
let
    Source = Csv.Document(File.Contents("C:\Data\sales_sample_data.csv"), [Delimiter=",", Encoding=65001]),
    Headers = Table.PromoteHeaders(Source),
    Types = Table.TransformColumnTypes(Headers, {
        {"Date", type date}, {"Invoice Mode", type text}, {"Province", type text},
        {"City", type text}, {"Customer", type text}, {"Salesperson", type text},
        {"Division", type text}, {"Category", type text}, {"Brand", type text},
        {"Product", type text}, {"Quantity", type number}, {"Net Amount", type number}}, "en-US"),
    Location = Table.AddColumn(Types, "Province - City", each [Province] & " - " & [City], type text),
    Code = Table.AddColumn(Location, "Invoice Code", each if [Invoice Mode] = "CREDIT" then 1 else 2, Int64.Type)
in
    Code
```

### 3. Data modelling (star schema)

Create the dimension tables with **Modeling > New table**:

```
Dim Date = ADDCOLUMNS(CALENDAR(DATE(2024,1,1), DATE(2026,12,31)),
    "Year", YEAR([Date]), "Month No", MONTH([Date]), "Month", FORMAT([Date], "MMM"),
    "Year Month", FORMAT([Date], "YYYY-MM"))
```
```
Dim Product = SUMMARIZE(Sales, Sales[Product], Sales[Brand])
```
```
Dim Customer = DISTINCT(SELECTCOLUMNS(Sales, "Customer", Sales[Customer]))
```
```
Dim Salesperson = DISTINCT(SELECTCOLUMNS(Sales, "Salesperson", Sales[Salesperson]))
```
```
Dim Location = SUMMARIZE(Sales, Sales[Province - City], Sales[Province], Sales[City])
```

In **Model view**, link each dimension to `Sales` as one-to-many, single direction:

| Dimension column | Sales column |
|---|---|
| Dim Date[Date] | Date |
| Dim Product[Product] | Product |
| Dim Customer[Customer] | Customer |
| Dim Salesperson[Salesperson] | Salesperson |
| Dim Location[Province - City] | Province - City |

Then mark `Dim Date` as the date table and sort `Month` by `Month No`. Division and Category stay in `Sales`.

### 4. Measures (DAX)

```
Net Sales = SUM(Sales[Net Amount])
```
```
Gross Sales = CALCULATE([Net Sales], Sales[Net Amount] > 0)
```
```
Returns = -CALCULATE([Net Sales], Sales[Net Amount] < 0)
```
```
Return Rate = DIVIDE([Returns], [Gross Sales])
```
```
Net Sales LY = CALCULATE([Net Sales], SAMEPERIODLASTYEAR('Dim Date'[Date]))
```
```
YoY % = DIVIDE([Net Sales] - [Net Sales LY], [Net Sales LY])
```

### 5. Visualisation

| Visual | Fields |
|---|---|
| Cards | Net Sales, Gross Sales, Return Rate |
| Line chart | Dim Date[Year Month], Net Sales |
| Bar chart | Division, Net Sales |
| Bar chart | Dim Location[Province], Net Sales |
| Bar chart (top 5 filter) | Dim Product[Brand], Net Sales |
| Bar chart (top 5 filter) | Dim Customer[Customer], Net Sales |
| Slicers | Dim Date[Year], Division, Invoice Mode |

2026 data ends on 30 December.
