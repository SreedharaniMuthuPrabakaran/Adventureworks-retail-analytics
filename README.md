# AdventureWorks Retail Analytics

A Power BI report analysing sales, profitability, customers and products, built on Microsoft's [AdventureWorks Sales sample](https://github.com/microsoft/powerbi-desktop-samples/tree/main/AdventureWorks%20Sales%20Sample). The data covers July 2017 to June 2020 (fiscal years FY2018 to FY2020, starting in July).

## What it demonstrates

- Star schema: a Sales fact table with Customer, Date, Product, Reseller, SalesOrder and SalesTerritory dimensions
- DAX time intelligence: fiscal year-to-date, prior year, month-on-month and rolling 3-month average
- Customer segmentation and annual cohort retention
- Drill-through from product category to subcategory

## Key findings

- **Growth:** revenue rose each fiscal year, from about $24M (FY2018) to $34M (FY2019) and $52M (FY2020).
- **Profitability:** total revenue was $109.81M, with $12.55M gross profit (11% margin).
- **Products:** the top 10 products by revenue brought in about 28% of revenue and 47% of gross profit.
- **Categories:** Bikes made up about 86% of revenue. Within Bikes, margins were about 16% for Mountain, 10% for Road and 2% for Touring.
- **Regions:** the United States was the largest country, and Southwest the largest region (about 22% of revenue).
- **Customers:** average revenue per identified customer was about $1,588, against a median of about $270, so a smaller group of high spenders pulls the average up.

## Report pages

### Executive Sales Overview
<img width="697" height="388" alt="01-Executive-Overview" src="https://github.com/user-attachments/assets/cc25ed8b-4f64-4bf1-bb90-7a0d56ce669d" />


### Time Intelligence Analysis
<img width="694" height="386" alt="02-Time-Intelligence" src="https://github.com/user-attachments/assets/272445f7-9228-4daa-9b6d-62850ef02bf6" />


### Customer Segmentation
<img width="695" height="386" alt="03-Customer-Segmentation" src="https://github.com/user-attachments/assets/ffba7a92-6eba-498a-ab3e-1986a6b42f39" />


### Product & Regional Performance
<img width="692" height="386" alt="04-Product-Regional" src="https://github.com/user-attachments/assets/c1e2303a-c022-4d8c-a4c7-4197a4ff7052" />


### Category Detail (drill-through)
<img width="695" height="386" alt="05-Category-Detail" src="https://github.com/user-attachments/assets/e0565705-e2b3-4ee7-b687-34853cd615c9" />


## Notes and limitations

- **Customer analysis covers only part of revenue.** About $80M of $109.81M is recorded against a placeholder customer (`CustomerKey = -1`, treated here as reseller or anonymous sales). It is excluded from customer-level measures.
- **Segments** are based on lifetime revenue per customer: Low (under $500), Mid ($500 to $3,000), High (over $3,000).
- **Retention:** the FY2018 cohort shows 7.65% active in FY2019 and 84.99% in FY2020. This unusual pattern may reflect how the sample data was generated.
- **Date filters:** some trend charts exclude months after June 2020, where transactions end. The month-on-month chart also excludes early months, where small values distort the percentages.

## Tools

Power BI Desktop and DAX. Measure definitions are in [DAX_Measures.md](DAX_Measures.md).
