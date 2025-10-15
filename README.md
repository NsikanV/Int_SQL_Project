# Intermediate SQL - Sales Analysis

## Overview
Analysis of customer behavior, retention and lifetime value for an e-commerce company to improve customer retention and maximize revenue.

## Business Questions
1. **Customer Segmentation:** What are the different categories of customer based on their total lifetime value?
2. **Cohort Analysis:** How do different customer groups generate revenue?
3. **Retention Analysis:** Which customers haven't purchased recently?

## Analysis Approach

### 1. Customer Segmentation
- Categorized customers based on total lifetime value (LTV)
-  Used **percentiles (25% and 75%)** to divide customers into three segments: High, Mid and Low-value
- Compared total revenue and number of customers across the three groups.


Query: [1_customer_segmentation.sql](/1_customer_segmentation.sql)

**Visualization:**

![customer_segmentation_chart](/images/customer_segmentation_chart.png)

**Key Findings**
- High-value segment (25% of customers) drives 66% of revenue ($135.6M)
- Mid-value segment: (50% of customers) generates 32% of revenue ($66.4M)
- Low-value segment: (25% of tcustomers) accounts for 2% of revenue ($4.3M) 


**Business Insight**
- High-Value (66% revenue):
    - Offer **premium membership program** to 12,372 VIP customers
    - Provide  **exclusive benefits** (early access to new prooducts and dedicated support)
    - Focus on **retention**, as even small churn here causes major revenue loss.
- Mid-Value (32% revenue):
    - Develop upgrade offers for 24,743 customers through **personalized promotions**
    - Target with **"next best product" recommendations** based on high-value patterns
    - **Automate engagement** to keep communication efficient.
- Low-Value (2% revenue):
    - Introduce **re-engagement campaigns** for 12,372 customers to increase purchase frequency
    - Test price sensitive promotions to encourage more frequent purchase 
    - Focus on converting $4.3M segment to mid-value through targeted offers


### 2. Cohort Analysis
- Tracked revenue and customer count per cohorts
- Cohorts were grouped by year of the first purchase
- Analyzed customer rentention at a cohort level

Query: [2_cohort_analysis.sql](/2_cohort_analysis.sql)

**Visualization:**

![customer_revenue_by_year_chart](/images/customer_revenue_by_year_chart.png)

**Key Findings:**
- Revenue per customer shows an alarming decreasing trend time.
- 2022-2024 cohorts are consistently performing worse than earlier cohorts
- In 2023 we saw a drop in number of customers acquired, which is concerning.
    - NOTE: Although net revenue is increasing, this is likely due to a larger customer base, which is not reflective of customer value

**Business Insight:**
- Value extracted from customers is decreasing over time and needs further investigation.
- Focus on **increasing early LTV** for recent cohorts (post-2020) through personalized re-engagement offers.
- **2016–2019** customers performed best — Replicate the successful strategies that drove those high performance to newer customers.


### 3. Customer Retention
- Identified customers at risk of churning
- Analyzed last purchase patterns
- Calculated customer_specific metrics

Query: [3_retention_analysis.sql](/3_retention_analysis.sql)

**Visualization:**

![total_customer_retention_and_churn_by_cohort_year](/images/total_customer_retention_and_churn_by_cohort_year.png)

**Key Findings**
- Cohort churn stabilizies at -90% after 2-3 years, indicating a predictable long-term retention pattern.
- Retention rates are consistently low (8-10%) across all cohorts, suggesting retention issues are systemic rather than specific to certain years.
- Newer cohorts (2022-2023) show similar churn trajectories, signaling that without intervention, future cohorts will follow the same pattern.

**Business Insight**
- Strengthen **early engagement strategies** to target the first 1-2 years with onboarding incentives, loyalty rewards, and personalized offers to improve long-term retention.
- Re-engage high-value churned customers by focusing on **targeted win-back campaigns** rather than broad retention efforts, as reactivating valuable users may yield higher ROI.
- Predict & preempt churn risk and **use customer-specific warning indicators** to proactively intervene with at-risk users before they lapse.


## Strategic Recommendations

1. **Customer Value Optimization** (Customer Segmentation)
    - Launch a VIP program targeting the 12,372 high-value customers who generate 66% revenue of the total revenue.
    - Develop personalized upgrade offers for the mid-value segment and tap into the $66.4M - $135.6M growth opportunity.
    - Introduce value-based promotions for low-value segment to boost their purchase frequency and engagement.

2. **Cohort Performance Strategy** (Customer Revenue by Cohort)
    - Target 2022-2024 cohort with personalized re-engagement offers to rebuild activity and increase repeated spending.
    - Implement loyalty/subscription programs to stabilize revenue fluctuations.
    - Apply successful strategies from high-spensing 2016-2019 cohort to drive similiar performance among newer customers.

3. **Retention & Churn Prevention** (Customer Retention)
    - Strengthen first 1-2 year engagement through onboarding incentives and loyalty rewards to build stronger retention foundations.
    - Run targeted win-back campaigns aimed at high-value churned customers focusing on personalized reactivation offers.
    - Implement proactive intervention system to identify and engage at-risk customers before they become inactive.

## Technical Details
- **Database:** PostgreSQL
- **Analysis Tools:** PostgreSQL, Dbeaver, pgAdmin
- **Visualization:** ChatGPT