Amazon Product Performance & Customer Analytics Dashboard

📊 Project Overview
This project is a Power BI portfolio project built to analyze Amazon product performance across product categories, pricing, discounts, ratings, customer reviews, and customer engagement.

The objective is to transform a raw product dataset into an interactive, multi-page business intelligence dashboard that helps answer questions such as:
Which product categories have the most products?
Which categories have the highest average selling prices?
Which products receive the highest customer ratings?
Which products have the highest review counts?
Where are the largest discounts being offered?
How do price, discount, rating, and review activity relate to one another?
Which categories generate the strongest customer engagement?
What rating bands contain the largest number of products?
> \*\*Note:\*\* This is a portfolio analysis project. The dataset is treated as a product-analysis dataset and should not be interpreted as an official Amazon business report.
---

1. Business Problem
E-commerce product datasets can contain a large amount of information, but raw data alone does not easily communicate business insights.
This project was designed to create a decision-friendly dashboard for analyzing:
Product Performance
Product volume by category
Product rating distribution
Highly rated products
Highly reviewed products
Pricing
Average actual price
Average discounted price
Price difference
Category-level pricing differences
Discounts
Average discount percentage
Discount bands
Highest-discount products
Discount impact across categories
Customer Engagement
Review volume
Review count per product
Rating distribution
Relationship between ratings and reviews
---

2. Tools & Technologies
Tool	Purpose
Power BI Desktop	Dashboard development and visualization
Power Query	Data cleaning and transformation
DAX	Measures and analytical calculations
CSV	Source dataset
GitHub	Project version control and portfolio hosting
LinkedIn	Professional project showcase
---

3. Data Preparation
The dataset was cleaned before dashboard development.
Main data-cleaning activities
Removed/handled invalid values
Corrected data types
Converted price fields into numeric values
Converted rating and review-count fields into numeric data
Created calculated pricing fields
Created a Discount % calculation
Created a Discount Category / Discount Band
Standardized category values
Checked missing and inconsistent values
Verified calculations before building visuals
Important calculated fields
Discount Percentage
```DAX
Discount % =
DIVIDE(
    \[Actual Price] - \[Discounted Price],
    \[Actual Price],
    0
)
```
Price Difference
```DAX
Price Difference =
\[Actual Price] - \[Discounted Price]
```
The exact field names may need to be adjusted to match the Power BI model.
---

4. Dashboard Structure
The report contains 4 analytical pages, with each page designed for a different business question.
---
Page 1 — Amazon Product Performance Dashboard
Purpose
The first page provides an executive-level overview of the product dataset.
KPI Cards
Total Products: 1.351K
Categories: 9
Average Rating: 4.09
Total Reviews: 24M
Average Selling Price: ₹3.30K
Average Discount: 45%
Visualizations
1. Products by Category
A horizontal bar chart showing the number of products in each category.
Key observation:
Electronics has the largest product count.
Home & Kitchen and Computers & Accessories also represent major portions of the catalog.
Several categories have very small product counts.
2. Product Distribution by Category
A treemap provides a quick visual comparison of category size.
3. Average Rating by Category
Shows how customer ratings differ across product categories.
4. Average Selling Price by Category
Highlights pricing differences between categories.
Interactive Element
A category slicer allows users to filter the dashboard and explore individual categories.
Business Question
> \*\*Where is the product catalog concentrated, and how do category-level rating and pricing differ?\*\*
---

Page 2 — Product Ratings, Reviews & Pricing Analysis
Purpose
The second page focuses on product-level performance.
KPI Cards
Highest Rating
Highest Review Count
Highest Discount
Average Rating
Main Visualizations
1. Top 10 Highest-Rated Products
Identifies products with the highest customer ratings.
2. Top 10 Most-Reviewed Products
Highlights products receiving the greatest amount of customer review activity.
3. Top 10 Highest-Discount Products
Identifies products with the largest discount percentages.
4. Product Price vs Customer Rating
A scatter plot compares:
Discounted Price
Customer Rating
Review Count
Product Category
This helps explore whether expensive products necessarily receive higher ratings.
5. Product-Level Detail Table
The table provides detailed product information such as:
Product Name
Category
Rating
Rating Count
Actual Price
Discounted Price
Discount %
Business Question
> \*\*Which individual products stand out in terms of ratings, reviews, discounts, and pricing?\*\*
---

Page 3 — Pricing, Discounts & Price Difference Analysis
Purpose
The third page focuses on pricing strategy and discount behavior.
KPI Cards
Average Actual Price: ₹5.69K
Average Discount: 47%
Average Price Difference: ₹2.39K
Discounted Products: 1.31K
Main Visualizations
1. Average Actual Price by Category
Shows which categories contain higher-priced products.
Electronics is significantly higher than most other categories.
2. Count of Products by Discount Band
The dashboard divides products into discount groups:
0–10%
10–25%
25–50%
50–75%
75%+
The largest groups are concentrated around 25–50% and 50–75% discounts.
3. Price vs Discount Relationship
A scatter plot compares actual price against discount percentage.
This helps identify:
High-priced products with large discounts
Low-priced products with high discounts
Potential pricing outliers
Whether discount percentage changes with product price
4. Average Customer Savings by Category
This shows the average monetary saving generated by discounts in each category.
Electronics produces the largest average savings because its products also have substantially higher prices.
5. Product-Level Pricing Table
The table combines:
Product
Category
Actual Price
Discounted Price
Discount %
Price Difference
Discount Category
Business Question
> \*\*How aggressive are product discounts, and which categories create the greatest monetary customer savings?\*\*
---

Page 4 — Customer Engagement & Rating Analysis
Purpose
The fourth page focuses on customer behavior and engagement.
KPI Cards
Average Rating: 4.09
Total Reviews: 24M
Average Reviews per Product: 17.62K
Highly Rated Products: 1.01K
Main Visualizations
1. Average Customer Rating by Category
Compares customer satisfaction across product categories.
2. Customer Engagement by Category
Compares total review activity across categories.
Electronics generates the largest volume of customer review activity.
3. Customer Rating vs Review Count
The scatter plot explores the relationship between:
Rating
Review Count
Product
Category
This helps identify highly reviewed products and possible outliers.
4. Product Distribution by Rating Band
Products are grouped into rating ranges such as:
Below 3
3.0–3.4
3.5–3.9
4.0–4.4
4.5–5.0
The dashboard shows that a large proportion of products are concentrated in the higher rating bands.
5. Product Detail Table
Provides product-level information for deeper investigation.
Business Question
> \*\*Which categories generate the most customer engagement, and how is customer satisfaction distributed across the catalog?\*\*
---

5. Key Insights
The dashboard demonstrates several useful analytical findings.
Product Catalog
The dataset contains approximately 1.35K products across 9 categories.
Electronics is one of the dominant categories by product volume.
Home & Kitchen and Computers & Accessories also represent major portions of the catalog.
Customer Ratings
Overall average rating is approximately 4.09/5.
Most products are concentrated in relatively high rating bands.
Several categories maintain average ratings above 4.
Customer Engagement
The dataset contains approximately 24M reviews.
Electronics has the strongest review activity.
A relatively small group of products attracts extremely high review counts.
Pricing
Average actual price is approximately ₹5.69K.
Average selling/discounted price is approximately ₹3.30K.
Electronics has the highest average price among the major categories.
Discounts
Average discount is approximately 45–47%, depending on the page/measure used.
Approximately 1.31K products have discounted prices.
The 25–50% and 50–75% discount bands contain the largest number of products.
Electronics generates the highest average monetary savings because of its higher product prices.
---

6. Analytical Story
The four pages are designed to tell a progression:
Page 1 → What does the product catalog look like?
↓
Page 2 → Which products perform best?
↓
Page 3 → How are pricing and discounts structured?
↓
Page 4 → How are customers engaging with products?
This structure turns the dashboard from a collection of charts into a coherent analytical story.
---

7. Recommended Portfolio Skills Demonstrated
This project demonstrates practical experience with:
Data Cleaning
Data Transformation
Power Query
Data Modeling
DAX
KPI Development
Dashboard Design
Data Visualization
Exploratory Data Analysis
Category Analysis
Pricing Analysis
Discount Analysis
Customer Engagement Analysis
Interactive Slicers
Drill/filter-based analysis
Business Insight Generation
---

8. Suggested Future Improvements
For a future version, the project could be extended with:
Product search functionality
Drill-through product detail page
Dynamic Top N analysis
Dynamic KPI titles
Tooltip pages
Bookmarks and navigation buttons
More advanced DAX measures
Correlation analysis
Category profitability simulation
Price-band analysis
Anomaly/outlier detection
More advanced decomposition-tree analysis
---

9. Project Limitations
This analysis should be interpreted within the limitations of the dataset.
The dataset does not necessarily represent the complete Amazon marketplace.
Product-level observations may not represent sales volume.
Review count is used as a proxy for customer engagement.
Rating does not necessarily represent product quality objectively.
Discount percentage does not prove that a product is commercially more attractive.
No direct revenue/profit data is available, so profitability cannot be calculated reliably.
These limitations are important because professional analysts should distinguish between what the data shows and what the data cannot prove.
---
