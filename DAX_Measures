# DAX measures and calculated columns

All measures are stored in the `_Measures` table. Some support the analysis and are not shown on a report page.

## Core measures

```dax
Total Revenue = SUM ( Sales[Sales Amount] )

Total Orders = CALCULATE ( DISTINCTCOUNT ( SalesOrder[Sales Order] ), Sales )

Total Cost = SUMX ( Sales, Sales[Order Quantity] * Sales[Product Standard Cost] )

Gross Profit = [Total Revenue] - [Total Cost]

Profit Margin % = DIVIDE ( [Gross Profit], [Total Revenue], 0 )

Average Basket Size = DIVIDE ( [Total Revenue], [Total Orders] )
```

`Total Orders` counts unique order numbers, not order lines. `Average Basket Size` is average revenue per order.

## Time intelligence

The fiscal year starts on 1 July.

```dax
YTD Revenue = TOTALYTD ( [Total Revenue], 'Date'[Date], "6/30" )

Prior Year Revenue =
CALCULATE ( [Total Revenue], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )

Prior Year YTD Revenue =
CALCULATE ( [YTD Revenue], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )

YoY Growth % =
DIVIDE ( [Total Revenue] - [Prior Year Revenue], [Prior Year Revenue] )

Prior Month Revenue =
CALCULATE ( [Total Revenue], PREVIOUSMONTH ( 'Date'[Date] ) )

MoM Growth % =
DIVIDE ( [Total Revenue] - [Prior Month Revenue], [Prior Month Revenue] )

Rolling 3-Month Average =
VAR MonthsInWindow =
    CALCULATETABLE (
        VALUES ( 'Date'[Month] ),
        DATESINPERIOD ( 'Date'[Date], LASTDATE ( 'Date'[Date] ), -3, MONTH )
    )
RETURN
    AVERAGEX ( MonthsInWindow, [Total Revenue] )
```

The rolling average uses fewer than three months at the start of the data.

## Customer measures

`CustomerKey = -1` is a placeholder and is excluded.

```dax
Customer Lifetime Value =
DIVIDE (
    CALCULATE ( [Total Revenue], Sales[CustomerKey] <> -1 ),
    CALCULATE ( DISTINCTCOUNT ( Sales[CustomerKey] ), Sales[CustomerKey] <> -1 )
)

Median CLV =
CALCULATE (
    MEDIANX ( Customer, [Customer Lifetime Value] ),
    Customer[CustomerKey] <> -1
)

Active Customers =
CALCULATE ( DISTINCTCOUNT ( Sales[CustomerKey] ), Sales[CustomerKey] <> -1 )

Retention % =
DIVIDE ( [Active Customers], CALCULATE ( [Active Customers], ALL ( 'Date' ) ) )
```

`Customer Lifetime Value` here means historical revenue per customer. It is not a profit figure or a forecast.

## Calculated columns (Customer table)

```dax
First Order Key = CALCULATE ( MIN ( Sales[OrderDateKey] ) )

Cohort Year =
VAR FirstOrder = Customer[First Order Key]
RETURN
    IF (
        ISBLANK ( FirstOrder ),
        BLANK (),
        LOOKUPVALUE ( 'Date'[Fiscal Year], 'Date'[DateKey], FirstOrder )
    )

Customer Segment Column =
VAR CLV = [Customer Lifetime Value]
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( CLV ), "N/A",
        CLV < 500, "Low Value",
        CLV <= 3000, "Mid Value",
        "High Value"
    )
```
