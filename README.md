## Olist Data Analysis

### Project Goal
Analyze Olist’s delivery performance and identify peaks in sales volume and revenue, using the public Olist ecommerce datasets.

### Challenge 1 - Delivery Performance
For fully delivered orders (where both `order_approved_at` and `order_delivered_customer_date` are available), we computed the time between order approval and final delivery to the customer.

- **Median Delivery Time**: **9.85 days**  
- **Mean Delivery Time**: **12.13 days**

These metrics provide a baseline view of typical delivery performance, while also indicating the presence of longer-tail delays that pull the mean above the median.

### Challenge 2 - Peak Sales Analysis
Using the merged orders and payments data, we aggregated at the month level (based on `order_approved_at`) to identify peaks in both order volume and revenue.

- **Peak Month (Order Volume)**: **November 2017** with **7,149 orders**  
- **Peak Month (Total Revenue)**: **November 2017** with **R$ 1,226,381.71** in total `payment_value`

This indicates that November 2017 is the clear high point for both the number of orders and total payments.

### Conclusion
The analysis confirms a **strong seasonal sales peak** in **November 2017**, consistent with Black Friday effects, and establishes **baseline delivery metrics** (median 9.85 days, mean 12.13 days) for ongoing performance monitoring and comparison across time periods or operational changes.


