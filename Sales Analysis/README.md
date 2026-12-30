# Sales Analysis Dashboard — Revenue, Cost & Profitability

## 1. Dashboard Purpose — Business Problem

Looking at total sales is not enough to understand the health of a commercial operation. A region or segment can sell a lot and still leave a thin margin once the cost of the product is taken into account.

This dashboard was designed to answer key commercial questions such as:

- How much are we selling in total, and how does it evolve month by month?
- Which regions contribute the most to sales?
- Which products are the best sellers, and how concentrated are sales in the top 3?
- How is revenue distributed across customer segments (Basic, Premium, Corporate)?
- What is the average sales per customer?
- How much profit remains after the cost of the products sold?
- Which months and segments are more (or less) profitable?

The objective is to transform raw sales records into a single view that connects **sales, revenue and profitability**, so decisions about products, segments and regions are based on margin and not only on volume.

**Key figures (Jan–May 2024):**

| KPI | Value |
|---|---|
| Total Sales | 278K |
| Average Sales per Customer | 56K |
| Premium Segment Sales | 110K |
| Top 3 Products Sales | 75K |

---

## 2. What the Model Does

The model combines sales transactions with product costs, customers, regions and a calendar table to calculate sales, total cost, revenue and profitability dynamically, according to the filters selected by the user.

### Sales Calculation

`Ventas_Totales` aggregates the sales amount (quantity sold × unit price) and responds to every slicer in the report: month, product, region and segment.

---

### Cost and Revenue Calculation

The cost of each sale is the **unit cost of the product × quantity sold**. This is the key piece that allows moving from "how much did we sell" to "how much did we earn".

From it, the model derives:

- **Total Cost** (`Costo_Total`): cost of the products sold.
- **Total Revenue** (`Ventas_Totales`): total sales.
- **Gross Profit** (`Ingresos_Totales`): sales minus total cost.
- **Profitability** (`Rentabilidad`): gross profit relative to total sales.

---

### Profitability

Profitability is a DAX measure, so it recalculates correctly in every filter context (by month, by segment, by region, by product) instead of averaging pre-calculated percentages.

`Rentabilidad = Ingresos_Totales / Ventas_Totales`

This is why the chart *Sales, Revenue and Profitability by Segment* can show all three metrics on the same time axis: sales and revenue on the primary axis, and profitability as a percentage on the secondary axis.

---

### Customer, Segment and Product Insights

- **Average Sales per Customer** (`Prom_Ventas_Cliente`): total sales divided by the number of active customers in the current filter context.
- **Premium Segment Sales** (`Venta_seg_premium`): sales restricted to the Premium segment, independent of the segment slicer.

### Top 3 Products — RANKX vs. TOPN

The Top 3 logic is implemented with two different DAX patterns, each one
answering a different question:

- **`Top_3_Productos` → `RANKX`**: ranks every product by sales and returns the
  sales value only for products ranked 1–3 (BLANK otherwise). It works
  **row by row**, so it is the right choice for the table, where each product
  must be shown with its own value.
- **`Ventas_top3_productos` → `TOPN` + `SUMX`**: builds a virtual table with the
  three best-selling products and adds up their sales. It returns a **single
  aggregated number**, so it is the right choice for the KPI card.

```DAX
Top_3_Productos =
IF (
    ISINSCOPE ( Productos[Nombre del Producto] ),
    -- Filas de producto: valor solo si está en el top 3
    IF (
        RANKX ( ALL ( Productos[Nombre del Producto] ), [Ventas_Totales], , DESC ) <= 3,
        [Ventas_Totales]
    ),
    -- Fila Total: suma de los 3 mejores
    [Ventas_top3_productos]
)
```

```DAX
Ventas_top3_productos =
SUMX ( TOPN ( 3, Productos, [Ventas_Totales], DESC ), [Ventas_Totales] )
```

---

## 3. Solution Architecture

The solution follows a star schema: one fact table (sales) surrounded by dimension tables, plus a dedicated table for measures.

### Main Data Sources

The model uses the following logical tables:

#### Ventas (Fact table)

One row per sales record: sale ID, date, product ID, quantity sold, unit price, customer ID, region ID and the cost fields.

#### Productos

Master data for each product: ID, name, category and **unit cost**.

#### Clientes

Customer master data: ID, name, **segment** (Basic, Premium, Corporate) and location.

#### Region

Region master data: ID and region name.

#### Calendario

Date dimension used for month-level analysis and time-based charts.

#### Medidas

Table that holds every DAX measure of the report, keeping the model organized.

---

### Model

<img width="640" height="371" alt="image" src="https://github.com/user-attachments/assets/8d62b1c3-b8a5-4788-b0c2-d9e4d989728d" />


---

## 4. Design Decisions — Power Query vs. DAX

This project was also a way to compare where each calculation should live, since it directly impacts the size and speed of the model.

### What was done in this version

- **Power Query** was used to bring the **unit cost per product** into the sales table and to calculate the **total cost** and the **total revenue** per record.
  - Doing the transformation in Power Query lets the engine **compress the information** at load time (VertiPaq stores the result as regular columns).
- **Profitability** was built as a **DAX measure**, because a ratio must be recalculated for every filter context and cannot be pre-aggregated.
- **DAX calculated columns were discarded from the beginning**, since they are computed at refresh time, are stored in the model and add significant load on it.

### What I would do for larger datasets

After building the report, I identified a more scalable approach: instead of materializing the cost in the fact table, use a **DAX measure** that retrieves the cost from the product dimension with `RELATED()` and calculates the total cost row by row with `SUMX()`:

```DAX
Costo_Total =
SUMX (
    Ventas,
    Ventas[Cantidad Vendida] * RELATED ( Productos[Costo] )
)
```

```DAX
Ventas_Totales =
SUMX (
    Ventas,
    Ventas[Cantidad Vendida] * Ventas[Precio Unitario]
)
```

```DAX
Ingresos_Totales =
[Ventas_Totales] - [Costo_Total]
```

```DAX
Rentabilidad =
DIVIDE ( [Ingresos_Totales], [Ventas_Totales] )
```

**Why it scales better:**

| Approach | Where it is calculated | Impact on the model |
|---|---|---|
| DAX calculated column | At refresh, stored in the model | Highest load — discarded |
| Power Query column | At load, stored (compressed) | Good for small/medium datasets |
| DAX measure (`SUMX` + `RELATED`) | At query time, nothing stored | Lightest model — best for large datasets |

With the measure approach, the fact table only needs the keys and the quantity: the cost lives **once** in the product dimension and is resolved through the relationship, so no extra column is stored for every sales row.

### Ranking logic as measures

The Top 3 products are also built as DAX measures, so they recalculate with every filter instead of being fixed columns:

- **`RANKX`** (`Top_3_Productos`) works row by row and is used in the table.
- **`TOPN` + `SUMX`** (`Ventas_top3_productos`) returns one aggregated value and is used in the KPI card.
- **`ISINSCOPE`** makes the table's Total row show the sum of the Top 3 instead of the grand total, which a plain `RANKX` would return by ranking the total as #1.

See section 2 for the full formulas.

---

## 5. Report Overview

The report is a single page, *Sales Analysis*, with the following elements:

- **KPI cards:** Average Sales per Customer, Premium Segment Sales, Top 3 Products Sales.
- **Sales by Region:** column chart comparing regions.
- **Sales by Product:** ranked bar chart.
- **Sales by Segment:** donut chart with the share of each segment.
- **Top 3 Products:** table highlighting the best-selling products.
- **Sales by Month:** line chart with the monthly trend.
- **Sales, Revenue and Profitability by Segment:** combined line chart with a segment selector.
- **Slicers:** Month, Product, Region and Segment.

### Report
<img width="1247" height="712" alt="image" src="https://github.com/user-attachments/assets/84778b65-0dae-42a2-9af6-865418fb94ea" />



---

## 6. Technologies Used

- **Power BI** — data modeling, DAX and visualization
- **Power Query** — data transformation
- **DAX** — measures: total sales, total costs, profitability, top N, averages
- **Excel** — source data (`DATA.xlsx`)


