# Flipkart-Customer-Service-Analysis-Excel
Business analysis of 30,000 Flipkart customer service records using Advanced Excel to identify customer satisfaction drivers, evaluate service performance, test business hypotheses, and develop an interactive dashboard.
# Flipkart Customer Service & Customer Satisfaction Analysis | Advanced Excel

## Project Overview

Flipkart, one of India's leading e-commerce platforms, identified declining customer retention as a business concern. This project focuses on analyzing customer service operations to understand the factors influencing customer satisfaction and identify potential areas for improvement.

Using 30,000 customer service records, I conducted an end-to-end business analysis in Microsoft Excel, covering business problem framing, metric identification, hypothesis formulation, exploratory data analysis, and dashboard development.

**Business Objective:** Identify customer service factors associated with customer satisfaction and provide data-driven recommendations to improve the overall customer experience.

## Business Problem

Customer service plays an important role in customer experience and loyalty. However, factors such as response time, service channels, customer sentiment, and call duration may influence how customers perceive the support they receive.

The objective was to investigate these factors, identify service-related friction points, and understand their relationship with Customer Satisfaction Score (CSAT).

## Project Approach

### 1. Business Understanding & Hypothesis Formulation

Identified relevant business metrics and developed four testable hypotheses:

- H1: Faster response time will increase CSAT and customer retention.
- H2: Day of the week influences CSAT.
- H3: Digital channels (Chatbot and Email) receive lower CSAT than human channels (Call Center and Web).
- H4: More negative sentiment is associated with lower CSAT.

### 2. Data Cleaning & Exploratory Data Analysis

Worked with 30,000 customer service records and prepared the dataset for analysis.

Key activities:
- Data cleaning and preparation.
- Handling missing values and standardizing data.
- Creating derived columns for sentiment ratings, response-time categories, SLA breaches, and call-duration categories.
- Descriptive statistical analysis.
- Correlation and hypothesis testing.
- Pivot-table analysis across customer sentiment, service channels, response time, and call center.
- Data visualization to identify trends and patterns.

### 3. Dashboard Development

Developed an interactive Excel dashboard to monitor customer service performance through key indicators:

- Total customer contacts
- CSAT response rate
- Average CSAT score
- SLA breach rate
- Customer satisfaction rate
- Negative sentiment percentage
- Average call duration

## Key Findings

The analysis produced the following results:

**Hypothesis 1 – Response Time and CSAT: Not Supported**

Average CSAT was 5.60 for calls above SLA, 5.57 for calls below SLA, and 5.52 for calls within SLA. The ANOVA test did not establish a statistically significant difference (p = 0.358).

**Hypothesis 2 – Day of the Week and CSAT: Not Supported**

Wednesday recorded the highest average CSAT (5.61), while Thursday recorded the lowest (5.43). However, the differences were not statistically significant (p = 0.39).

**Hypothesis 3 – Digital vs Human/Web Channels: Supported**

Digital channels recorded an average CSAT of 5.47, compared with 5.60 for Human/Web channels. The difference was statistically significant (p = 0.014).

**Hypothesis 4 – Customer Sentiment and CSAT: Supported**

A strong positive correlation (r = 0.895) was observed between sentiment rating and CSAT. Average CSAT increased from 2.46 at sentiment rating 1 to 9.49 at sentiment rating 5.

## Dashboard Highlights

The Excel dashboard reported:

| KPI | Result |
|---|---:|
| Customer Contacts | 30,000 |
| CSAT Response Rate | 37.38% |
| Average CSAT | 5.54 |
| SLA Breach Rate | 12.69% |
| Satisfaction Rate | 34.35% |
| Negative Sentiment | 51.75% |
| Average Call Duration | 25.01 minutes |

## Business Recommendations

Based on the analysis:

1. **Improve Digital Support Experience:** Investigate chatbot and email interactions to identify gaps in issue resolution and customer experience.
2. **Prioritize Negative Sentiment:** Introduce early identification and escalation of negative customer interactions.
3. **Monitor Service Quality Beyond Response Time:** Evaluate resolution quality and customer experience instead of relying only on SLA performance.
4. **Improve Customer Feedback Collection:** Increase CSAT response rates to obtain a more representative understanding of customer satisfaction.

## Tools & Techniques

**Tool:** Microsoft Excel

**Techniques:**
- Advanced Excel
- XLOOKUP / VLOOKUP
- IF / IFS
- COUNTIF / SUMIF / SUMIFS
- Pivot Tables
- Descriptive Statistics
- Correlation Analysis
- Hypothesis Testing
- Data Visualization
- Interactive Dashboard Development

## Key Learning

This project strengthened my understanding of how business analysis begins with defining the right problem and asking meaningful questions.

The most important takeaway was that data analysis is not just about performing calculations or creating dashboards. It is about formulating hypotheses, validating assumptions with data, interpreting findings, and translating them into actionable business recommendations.

**Important Note:** The dataset contains customer service and CSAT information but does not include a direct customer retention metric. Therefore, this analysis identifies relationships with customer satisfaction rather than establishing a direct impact on actual customer retention.

## Project Deliverables

- Business Metric Tree
- Hypothesis Documentation
- Cleaned Dataset
- Exploratory Data Analysis
- Statistical & Pivot Table Analysis
- Interactive Excel Dashboard
- Business Recommendations

**Learning Project:** NextLeap Business Analyst Fellowship | Cohort 14  
**Milestone:** 3/5 – Data Analysis Using Excel
