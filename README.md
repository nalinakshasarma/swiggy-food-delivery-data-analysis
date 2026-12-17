# 🍔 Swiggy Food Delivery – Exploratory Data Analysis (Python)

## Author
**Nalinaksha Sarma**

Data Analyst | Excel | SQL | Python | Power BI

## 1. Project Overview

This project focuses on analyzing Swiggy food delivery data to understand customer ordering behaviour, evaluate business performance and identify opportunities for improvement. The analysis explores 15,000 food delivery records across 10 Indian cities, covering customer preferences, restaurant performance, food categories, delivery efficiency and ordering trends. Using Python, the project identifies important patterns and relationships that can help food delivery platforms and restaurant partners make data-driven business decisions. The findings are used to provide actionable recommendations for improving delivery services, customer satisfaction and overall business growth.

## 2. Dataset Overview

The dataset contains **15,000 rows and 15 columns**, representing food delivery transactions recorded throughout 2025.

| Dataset Details | Description |
|---|---|
| Total Records | 15,000 |
| Original Columns | 15 |
| Date Range | January 2025 – December 2025 |
| Unique Customers | 12,981 |
| Cities Covered | 10 |
| Restaurants | 40 |
| Food Categories | 10 |
| Payment Methods | 5 |
| Order Status Categories | 3 |

### Dataset Sections and Analysis Coverage

| Section | Analysis Focus |
|---|---|
| Customer & Order Patterns | Customer ordering habits, spending behaviour, popular food categories, restaurants, cities, ratings, payment preferences and order status. |
| Delivery Performance | Relationship between order value, delivery time and customer ratings, along with city-wise average order values. |
| Business Performance | Comparison of food category sales, delivery efficiency, customer ratings and restaurant performance across different cities. |
| Ordering Trends | Identification of busiest ordering days, peak hours and food category preferences across different time periods. |
| Business Recommendations | Suggestions to improve delivery efficiency, customer retention, restaurant performance and business growth. |

## 3. Tools Used

- **Python:** Primary programming language for data analysis.
- **Jupyter Notebook:** Interactive environment for executing Python code and documenting the analysis.
- **Pandas:** Data manipulation, cleaning, grouping and aggregation.
- **NumPy:** Numerical operations and statistical calculations.
- **Matplotlib:** Data visualization and graphical representation.
- **Seaborn:** Statistical visualizations and exploratory data analysis.

## 4. Business Objectives

The project was divided into five major objectives:

1. **Understand Overall Order and Customer Patterns**
   - Analyze customer ordering behaviour and spending patterns.
   - Identify popular food categories and restaurants.
   - Examine city-wise order distribution.
   - Understand customer ratings, payment preferences and order status.
   - Evaluate customer ordering frequency and repeat customers.

2. **Understand Relationships Between Customer Orders and Delivery Performance**
   - Examine whether higher-value orders take longer to deliver.
   - Identify cities with higher average order values.
   - Analyze the relationship between delivery time and customer satisfaction.
   - Identify food categories receiving higher customer ratings.

3. **Compare Business Performance Across Different Groups**
   - Identify food categories generating higher order amounts across cities.
   - Compare average delivery times across different cities.
   - Analyze customer ratings across cities and food categories.
   - Identify restaurants and food categories performing well in different locations.

4. **Understand Ordering Trends and Patterns**
   - Identify the days with the highest number of orders.
   - Determine the busiest ordering hours.
   - Analyze food category preferences across different time periods.

5. **Suggest Business Improvements**
   - Recommend strategies to improve delivery services.
   - Identify opportunities to increase customer satisfaction and retention.
   - Suggest ways to improve restaurant performance and business growth.

## 5. Data Preparation

Before performing exploratory data analysis, the dataset was inspected and prepared to ensure data consistency and accuracy.

### Data Cleaning and Validation

| Checks Performed | Results / Actions |
|---|---|
| Dataset Inspection | Examined shape, columns, data types, sample records and statistical summaries. |
| Missing Values | No missing values found across the 15,000 records. |
| Duplicate Records | No duplicate records found. |
| Date Conversion | Converted `Order_Date` into datetime format. |
| Data Type Correction | Converted `Delivery_Time` from float to integer. |
| Column Validation | Checked unique values and consistency across categorical and numerical columns. |

### Feature Engineering

Four additional columns were created to support time-based analysis.

| New Column | Approach | Purpose |
|---|---|---|
| `Order_Month` | Extracted month name from `Order_Date`. | Analyze monthly ordering patterns. |
| `Order_Day` | Extracted day name from `Order_Date`. | Identify the busiest days of the week. |
| `Order_Hour` | Extracted hour from `Order_Time`. | Identify peak ordering hours. |
| `Time_Period` | Categorized orders into Morning, Afternoon, Evening and Night based on ordering hours. | Understand food preferences across different time periods. |

The time periods were categorized as:

- Morning: 6 AM – 11 AM
- Afternoon: 12 PM – 4 PM
- Evening: 5 PM – 8 PM
- Night: 9 PM – 5 AM

After feature engineering, the prepared dataset contained **15,000 rows and 19 columns**.

The cleaned dataset was also exported into a separate CSV file for further analysis and future use.

## 6. KPI Definitions

The following KPIs were calculated to summarize overall customer activity, order performance and delivery efficiency.

| KPI | Result | Formula / Calculation |
|---|---:|---|
| Total Orders | 15,000 | Count of all Order IDs |
| Unique Customers | 12,981 | Count of distinct Customer IDs |
| Average Order Value | ₹611.92 | Total Order Value / Total Orders |
| Average Delivery Time | 43.23 min | Total Delivery Time / Total Orders |
| Average Customer Rating | 3.99 / 5 | Sum of Ratings / Total Orders |
| Delivery Success Rate | 93.89% | (Delivered Orders / Total Orders) × 100 |
| Repeat Customer Rate | 14.26% | (Customers with Multiple Orders / Unique Customers) × 100 |


## 7. Dashboard Preview (AI Generated)

![Swiggy Food Delivery Analytics Dashboard](screenshots/Swiggy%20Food%20Delivery%20Analytics%20Dashboard.png)

*AI generated Project preview highlighting key business metrics, customer preferences, food category performance and ordering trends.*

## 8. Key Findings

The exploratory data analysis revealed several important insights regarding customer behaviour, restaurant performance and delivery operations.

### A. Customer and Order Behaviour

1. **Customer Base:** The dataset contains 12,981 unique customers across 15,000 orders, indicating that some customers placed multiple orders.

2. **Order Value Distribution:** Most orders fall within the ₹300–₹800 range. The average order value is ₹611.92, while the median is ₹558.46, indicating a positively skewed distribution.

3. **Popular Food Categories:** North Indian is the most popular category with 2,402 orders, followed by Biryani (1,986), South Indian (1,799) and Chinese (1,788).

4. **Restaurant Popularity:** Punjabi Tadka leads with 634 orders, followed by The Curry House (600) and Delhi Darbar (591).

5. **City-wise Order Distribution:** Hyderabad records the highest number of orders (1,574), followed by Lucknow (1,520) and Mumbai (1,515). Overall, order distribution is relatively uniform across all 10 cities.

6. **Customer Ratings:** Most ratings fall between 3.5 and 4.5, with an average rating of 3.99. The distribution is negatively (left) skewed, indicating generally positive customer feedback.

7. **Payment Preferences:** UPI is the most preferred payment method, accounting for 41.84% of transactions (6,276 orders), followed by Credit Cards (22.04%).

8. **Order Status:** 93.89% of orders were successfully delivered (14,083), while 4.65% were cancelled and 1.47% were returned.

9. **Customer Retention:** Only 14.26% of unique customers placed multiple orders, highlighting an opportunity to improve customer retention.

### B. Customer Orders and Delivery Performance

10. **Order Value vs Delivery Time:** The correlation coefficient is approximately 0.001, indicating almost no linear relationship between order value and delivery time.

11. **Average Order Value by City:** Chennai records the highest average order value at ₹618.70, followed by Pune (₹616.95) and Lucknow (₹615.82). Mumbai has the lowest average at ₹598.79.

12. **Delivery Time vs Customer Satisfaction:** A negative correlation of -0.389 indicates that longer delivery times tend to be associated with lower customer ratings.

13. **Food Category Ratings:** Average ratings across food categories are remarkably consistent, ranging from 3.98 to 4.00. Street Food has the highest average rating of 4.00.

### C. Business Performance Across Different Groups

14. **Food Category Sales Across Cities:** North Indian is the highest-selling food category in almost all cities, except Delhi, where Biryani leads.

15. **Highest Category Sales:** North Indian food in Lucknow generates the highest category-wise order value of approximately ₹1,75,665.

16. **City-wise Delivery Performance:** Lucknow records the highest average delivery time at approximately 43.89 minutes, followed by Chennai (43.72 minutes). Mumbai has the lowest average delivery time at approximately 42.77 minutes.

17. **Customer Ratings Across Cities:** Average ratings across city and food category combinations range from approximately 3.87 to 4.07. Pizza in Ahmedabad and Healthy food in Kolkata achieve the highest average rating of 4.07.

18. **Restaurant Performance Across Cities:** Shahi Rasoi in Lucknow generates the highest restaurant-level sales of approximately ₹49,061. Punjabi Tadka and Delhi Darbar also demonstrate strong performance across multiple cities.

### D. Ordering Trends and Patterns

19. **Busiest Ordering Day:** Tuesday records the highest number of orders (2,207), followed by Wednesday (2,170) and Monday (2,164). Friday has the lowest number of orders (2,080).

20. **Peak Ordering Hour:** 8 PM is the busiest ordering hour, recording 1,886 orders. The period between 6 PM and 10 PM represents the highest demand window.

21. **Food Preferences Across Time Periods:** Evening records the highest ordering activity across all food categories. North Indian leads with 1,002 evening orders, followed by Biryani (832) and Chinese (734).

22. **Consistent Food Preferences:** North Indian remains the most popular food category across all four time periods, indicating consistent customer demand throughout the day.

## 9. Business Recommendations

Based on the findings, the following recommendations can help improve delivery operations, customer experience and overall business performance.

1. **Improve Delivery Efficiency During Peak Hours:** Since 6 PM–10 PM is the busiest ordering window, Swiggy should allocate additional delivery partners during these hours to manage demand, minimize delays and improve delivery efficiency.

2. **Focus on Customer Retention:** With only 14.26% repeat customers, introduce loyalty programs, personalized offers, referral rewards and repeat-order discounts to encourage customers to order more frequently.

3. **Strengthen Popular Restaurant Partnerships:** Collaborate with high-performing restaurants such as Punjabi Tadka, The Curry House and Delhi Darbar to maintain food quality, improve service consistency and offer attractive promotions.

4. **Promote High-Demand Food Categories:** Give greater promotional visibility to North Indian, Biryani and Chinese food categories, as these consistently attract higher customer demand across different cities.

5. **Improve Delivery Performance in Slower Cities:** Focus on delivery operations in Lucknow and Chennai, which have relatively higher average delivery times. Better delivery coordination and route optimization can help reduce delays.

6. **Introduce City-Specific Marketing Strategies:** Use differences in city-wise order values, restaurant performance and food preferences to create targeted promotional campaigns rather than applying the same strategy everywhere.

7. **Optimize the UPI Payment Experience:** Since UPI accounts for 41.84% of transactions, ensure a smooth and reliable payment experience while continuing to support other payment options.

8. **Reduce Order Cancellations and Returns:** Investigate the reasons behind the 4.65% cancellations and 1.47% returns. Improve restaurant order preparation, order tracking and customer communication to minimize unsuccessful deliveries.

9. **Introduce Time-Based Food Promotions:** Launch evening meal combos and special offers on North Indian, Biryani and Chinese food during peak hours. Morning promotions can also encourage ordering during relatively quieter periods.

10. **Monitor Customer Feedback:** Although ratings are generally positive, longer delivery times tend to be associated with lower ratings. Regularly monitor customer feedback and identify restaurants, locations and delivery operations that require improvement.

## 10. Conclusion

This project provided a comprehensive understanding of customer ordering behaviour, food preferences, restaurant performance and delivery operations using Python-based Exploratory Data Analysis.

The analysis identified important business patterns, including the dominance of North Indian cuisine, strong evening ordering demand, UPI payment preference and the relationship between longer delivery times and lower customer ratings.

It also highlighted opportunities to improve customer retention, optimize delivery operations during peak hours, strengthen restaurant partnerships and introduce targeted marketing strategies.

Overall, this project demonstrates how Python and data visualization techniques can transform raw food delivery data into meaningful business insights and actionable recommendations that support data-driven decision-making.
