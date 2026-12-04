# Customer Behavior Analytics Dashboard

## Introduction
An interactive **Power BI** business intelligence solution backed by **SQL** and custom **DAX** measures to analyze retail customer purchasing patterns, subscription engagement, and demographic revenue drivers[cite: 5]. Built with dynamic slicers (`Subscription Status`, `Gender`, `Category`, and `Shipping Type`), this dashboard tracks **3.9K customers**, an average purchase value of **$59.76**, and a **3.75 average review rating** to help stakeholders optimize product assortment and subscription conversion.

## Dashboard
<img width="1347" height="732" alt="image" src="https://github.com/user-attachments/assets/3b968910-993b-494f-a4f4-03ce6888fe58" />

### Key Visual Components:
* **Executive KPI Cards:** Displays top-level performance metrics—**3.9K Total Customers**, **$59.76 Average Purchase Amount**, and **3.75 Average Review Rating**—dynamically updating based on selected filters.
* **Subscription Breakdown:** A donut chart showing customer distribution by subscription status (**73% Non-Subscribers** vs. **27% Subscribers**).
* **Category Performance:** Dual column charts comparing **Revenue by Category** and **Sales Volume by Category** across `Clothing`, `Accessories`, `Footwear`, and `Outerwear`.
* **Demographic Insights:** Horizontal bar charts analyzing **Revenue by Age Group** and **Sales by Age Group** (`Young Adult`, `Middle-aged`, `Adult`, and `Senior`).
* **Interactive Slicer Panel:** Left-hand filter pane enabling instant slicing by **Subscription Status**, **Gender**, **Product Category**, and **Shipping Type**

## Dataset
* **Scope & Scale:** 3,900 retail customer transaction records[cite: 5].
* **Customer Attributes:** Gender, Age Group (`Young Adult`, `Middle-aged`, `Adult`, `Senior`), and Subscription Status (`Yes` / `No`)[cite: 5].
* **Sales & Product Metrics:** Product Category (`Clothing`, `Accessories`, `Footwear`, `Outerwear`), Purchase Amount ($), Sales Count, Review Rating (1–5 scale), and Shipping Type
* **Tech Stack & Data Pipeline:** Data cleaned, structured, and queried using **SQL** before modeling in **Power BI** with custom **DAX** measures for customer counts, average spend, rating aggregations, and percentage shares.
* 
## Important Points
* **Top Revenue Driver:** **Clothing** leads all product categories in both total revenue (~$104K) and unit sales (~1,737 orders), followed by **Accessories** (~$74K revenue / ~1,240 orders)
* **Subscription Opportunity:** Only **27%** of the customer base is currently subscribed, highlighting a strong growth opportunity for targeted loyalty and membership campaigns among the remaining **73%** of one-time or non-subscribed buyers[cite: 5].
* **High-Value Age Segments:** **Young Adults** generate the highest revenue (~$62K+) and transaction volume (~1,028 sales), closely followed by **Middle-aged** shoppers (~$59K+)
* **Customer Satisfaction:** Overall product satisfaction remains steady at **3.75 / 5.00** across categories and demographics[cite: 5].

* 
## Conclusion
This project demonstrates end-to-end retail analytics—transforming raw customer transaction data into an executive-ready Power BI dashboard. By combining SQL data preparation, DAX calculations, and intuitive visual storytelling, the report uncovers key category leaders, high-performing age demographics, and actionable opportunities to grow subscription adoption.
