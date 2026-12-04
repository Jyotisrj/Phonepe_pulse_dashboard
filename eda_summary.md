# PhonePe Pulse – Exploratory Data Analysis (EDA) Summary

## 1. Project Overview

The objective of this Exploratory Data Analysis (EDA) is to understand digital payment transaction patterns, user adoption, mobile brand distribution, growth trends, and geographical performance across India using PhonePe Pulse data.

The analysis is divided into four major areas:

1. Transaction Overview
2. User Analysis
3. Growth Analysis
4. District Insights

The dashboard uses Power BI to present the findings through KPI cards, maps, bar charts, line charts, and interactive filters.

---

## 2. Transaction Overview Analysis

### Q1. What is the overall transaction volume represented in the dashboard?

The district transaction KPI displays approximately **71,723.73 million transactions**, equivalent to around **71.72 billion transactions**.

The transaction category chart also shows approximately 71,723 million transactions when the displayed category values are added together.

This indicates a large volume of digital payment activity across the available data.

### Q2. Which states have the highest transaction counts?

According to the Top 10 States chart, the leading states are:

| State | Transaction Count |
|---|---:|
| Maharashtra | 10,389.480M |
| Karnataka | 9,570.043M |
| Telangana | 9,143.815M |
| Andhra Pradesh | 5,321.988M |
| Rajasthan | 5,130.074M |
| Uttar Pradesh | 4,636.626M |
| Madhya Pradesh | 4,463.696M |
| Delhi | 3,274.905M |
| Bihar | 2,745.429M |

Maharashtra has the highest transaction count, followed by Karnataka and Telangana.

This suggests that these states are major centres of digital payment activity in the analysed dataset.

### Q3. Which transaction category has the highest transaction volume?

The Transaction Category Distribution chart shows the following values:

| Transaction Category | Transaction Count |
|---|---:|
| Merchant payments | 33,126M |
| Peer-to-peer payments | 29,091M |
| Recharge & bill payments | 9,241M |
| Others | 194M |
| Financial Services | 71M |

Merchant payments contribute the highest transaction volume, followed by peer-to-peer payments.

Together, these two categories account for the majority of the transaction volume shown in the dashboard.

### Q4. What is the total transaction amount?

The Transaction Overview KPI displays **₹12,140.59K crore**.

This represents the transaction value displayed by the dashboard, but the amount and unit formatting should be validated before treating it as the final confirmed total.

### Q5. What is the average transaction value?

The dashboard displays an average transaction value of approximately **₹1.69K**, or around ₹1,690.

This is the average value shown by the KPI card. It should be rechecked against the underlying transaction amount and count measures before final reporting.

### Q6. Which state is the top-performing state?

The Top Performing State KPI identifies **Maharashtra**.

Maharashtra also leads the Top 10 States chart, with approximately 10,389.480 million transactions.

This indicates its strong contribution to transaction activity in the dashboard.

---

## 3. User Analysis

*The User Analysis page has Year 2021 and Quarter 3 selected so all data had according to this slicer.*

### Q7. How many registered users are displayed?

The Registered Users KPI displays approximately **328.35 million**.

This is the aggregated registered-user figure represented by the district-level records in the dashboard. It should not automatically be interpreted as a count of unique individual users.

### Q8. Which states have the highest registered-user counts?

The Top 10 States by Registered Users chart shows:

| State | Registered Users |
|---|---:|
| Maharashtra | 43M |
| Uttar Pradesh | 34M |
| Karnataka | 28M |
| Andhra Pradesh | 21M |
| Rajasthan | 20M |
| Telangana | 20M |
| West Bengal | 19M |
| Tamil Nadu | 19M |
| Madhya Pradesh | 17M |
| Gujarat | 17M |

Maharashtra has the highest registered-user count, followed by Uttar Pradesh and Karnataka.

This indicates that these states have comparatively large registered-user bases in the selected period.

### Q9. Which mobile brand has the highest number of users?

The Mobile Brand Distribution chart shows:

| Mobile Brand | Users |
|---|---:|
| Xiaomi | 81M |
| Vivo | 65M |
| Samsung | 61M |
| Oppo | 42M |
| Realme | 24M |
| Others | 24M |
| Apple | 9M |
| Motorola | 6M |
| OnePlus | 5M |
| Huawei | 5M |
| Tecno | 3M |

Xiaomi has the highest displayed mobile brand user count, followed by Vivo and Samsung.

### Q10. What is the mobile brand market share distribution?

The Mobile Brand User Share chart shows:

| Mobile Brand | Share |
|---|---:|
| Xiaomi | 24.59% |
| Vivo | 19.90% |
| Samsung | 18.67% |
| Oppo | 12.81% |
| Realme | 7.37% |
| Others | 7.21% |
| Apple | 2.60% |
| Tecno | 0.76% |

Xiaomi has the largest share at 24.59%, followed by Vivo at 19.90% and Samsung at 18.67%.

This indicates that these three brands account for a substantial proportion of the mobile brand records represented in the dashboard.

### Q11. Which districts have the highest registered-user counts?

The Top 10 Districts by Registered Users chart displays:

| District | Registered Users |
|---|---:|
| Bengaluru Urban | 11M |
| Pune | 7M |
| Thane | 5M |
| Jaipur | 5M |
| Mumbai Suburban | 4M |
| Hyderabad | 4M |
| Ahmedabad | 3M |
| Rangareddy | 3M |
| North Twenty Four Parganas | 3M |
| Surat | 3M |

Bengaluru Urban has the highest displayed registered-user count, followed by Pune and Thane.

This highlights the concentration of registered-user records in major urban districts.

### Q12. What is the number of states covered in the selected user analysis?

The Number of States KPI displays **36**.

This indicates that the dashboard covers 36 state or union-territory geographical records in its user analysis.

### Q13. What is the transactions-per-user value?

The KPI displays **16.03 transactions per registered user** for the selected 2021 Q3 period.

This measure provides an indication of transaction activity relative to the registered-user records represented in the dashboard.

---

## 4. Growth Analysis

### Q14. What period does the Growth Analysis dashboard cover?

The Growth Analysis page displays quarterly trends from **2018 to 2022**.

It includes transaction count, transaction amount, and registered-user growth trends.

### Q15. How does transaction count change over time?

The Quarterly Transaction Growth Trend shows an overall upward movement from 2018 to 2022.

Transaction activity increases across the later periods, although the chart shows a small decline around the early 2020 period before the upward trend continues.

This indicates an overall expansion in transaction activity across the displayed period.

### Q16. How does transaction amount change over time?

The Quarterly Transaction Amount Trend shows an overall increase from 2018 to 2022.

The transaction amount rises across the later quarters, indicating an increase in the total value of digital payments represented in the dataset.

### Q17. How does registered-user activity change over time?

The Quarterly Registered User Growth Trend shows a steady upward pattern from 2018 to 2022.

The chart indicates that registered-user records increased throughout the displayed period.

This suggests growing adoption of digital payment services across the geographical records represented in the dataset.

### Q18. What is the purpose of Year-over-Year (YoY) growth KPIs?

The dashboard includes three YoY measures:

- Transaction Count YoY
- Transaction Amount YoY
- Registered Users YoY

These measures compare a selected year and quarter with the corresponding quarter of the previous year.

In the supplied PDF, all three KPI cards display "--" because the Year and Quarter slicers are set to All.

Therefore, the PDF does not provide exact numerical YoY percentages.

---

## 5. District Insights

### Q19. Which districts have the highest transaction counts?

The Top 10 Districts by Transaction Count chart displays:

| District | Transaction Count |
|---|---:|
| Bengaluru Urban – Karnataka | 6,113.67M |
| Hyderabad – Telangana | 4,525.56M |
| Pune – Maharashtra | 3,761.55M |
| Jaipur – Rajasthan | 2,444.45M |
| Central Delhi – Delhi | 1,303.88M |
| Bhopal – Madhya Pradesh | 1,237.60M |
| Rangareddy – Telangana | 1,202.71M |
| Mumbai Suburban – Maharashtra | 1,076.26M |
| Khordha – Odisha | 1,058.04M |
| Medchal Malkajgiri – Telangana | 1,019.12M |

Bengaluru Urban has the highest transaction count, followed by Hyderabad and Pune.

This indicates that these districts are major centres of digital payment transactions.

### Q20. Which districts have the highest transaction amounts?

The Top 10 Districts by Transaction Amount chart displays:

| District | Transaction Amount (displayed value) |
|---|---:|
| Bengaluru Urban – Karnataka | 0.78M |
| Hyderabad – Telangana | 0.77M |
| Pune – Maharashtra | 0.45M |
| Jaipur – Rajasthan | 0.40M |
| Rangareddy – Telangana | 0.20M |
| Central Delhi – Delhi | 0.19M |
| Patna – Bihar | 0.18M |
| Bhopal – Madhya Pradesh | 0.17M |
| Medchal Malkajgiri – Telangana | 0.17M |
| Visakhapatnam – Andhra Pradesh | 0.16M |

Bengaluru Urban has the highest displayed transaction amount, followed closely by Hyderabad.

This shows that the leading districts by transaction count are also prominent in transaction value.

### Q21. What is the total district transaction count displayed?

The District Transactions KPI displays approximately **71,723.73 million**.

This is consistent with the approximate total obtained by adding the displayed transaction category counts on the Transaction Overview page.

### Q22. What geographical patterns can be identified?

The state-wise district transaction performance chart shows Maharashtra and Karnataka among the leading states, followed by Telangana and Andhra Pradesh.

At the district level, Bengaluru Urban, Hyderabad, Pune, and Jaipur are prominent transaction centres.

The map visualizations make it easier to explore how transaction activity is distributed geographically.

---

## 6. Overall Key Findings

Based on the four dashboard pages, the following findings were identified:

1. The dashboard's district transaction KPI displays approximately 71.72 billion transactions.
2. Maharashtra is the leading state in transaction count.
3. Merchant payments have the highest transaction volume at 33,126 million.
4. Peer-to-peer payments are the second-largest category at 29,091 million.
5. Maharashtra has the highest displayed registered-user count at 43 million in the selected user analysis.
6. Xiaomi leads mobile brand distribution with 24.59% share.
7. Bengaluru Urban has the highest displayed district transaction count at 6,113.67 million.
8. Bengaluru Urban also has the highest displayed district transaction amount at 0.78M.
9. Transaction count, transaction amount, and registered-user trends show an overall increase between 2018 and 2022.
10. The dashboard provides interactive analysis using year, quarter, and metric selection.

---

## 7. Business Insights and Recommendations

### Business Insights

- High transaction activity in Maharashtra, Karnataka, and Telangana highlights the importance of these states in the digital payment ecosystem represented by the data.
- Merchant payments and peer-to-peer payments are the two largest transaction categories, indicating their importance in digital payment activity.
- Xiaomi, Vivo, and Samsung have substantial representation in the mobile brand records.
- Bengaluru Urban, Hyderabad, and Pune are important district-level transaction centres.
- The upward trends in transaction activity and registered-user records indicate increasing digital payment adoption across the displayed period.

### Recommendations

1. Focus on improving digital payment services in states and districts with lower transaction activity.
2. Continue monitoring merchant and peer-to-peer payment trends because they represent the largest transaction categories.
3. Analyse mobile brand distribution to understand the device landscape among recorded users.
4. Monitor quarterly transaction and user growth to identify changes in digital payment activity.
5. Use district-level insights to identify regions where digital payment adoption may have opportunities to grow.

---

## 8. Data Validation and Limitations

The dashboard PDF contains a few values that should be checked against the underlying Power BI measures before final submission.

1. The Transaction Overview page displays a Total Transactions KPI of 12,14,05,928.11M, whereas the transaction category values add up to approximately 71,723M and the District Transactions KPI displays 71,723.73M. These figures do not agree.
2. The Transaction Overview page displays transaction value as ₹12,140.59K crore and average transaction value as ₹1.69K. These values appear broadly consistent with approximately 71,723.73 million transactions, but the total transaction KPI needs correction or clarification.
3. The District Transaction Amount KPI displays 12,14,05,928.11M, while the Top 10 Districts by Transaction Amount chart displays values between 0.16M and 0.78M. The units and aggregation should be checked.
4. The Growth Analysis PDF has Year and Quarter set to All, so its three YoY KPI cards display "--". Exact YoY percentages should be captured by selecting an individual year and quarter.
5. The User Analysis page shows 2021 Q3. Its user and mobile-brand figures should be interpreted in the context of that selected period.
6. Registered-user figures are aggregated district-level records and should not be described as a verified count of unique individual users.
7. The analysis is based on the available historical dataset and should not be described as real-time transaction monitoring.

These checks are important to ensure the accuracy and reliability of the final analysis.

---

## 9. Conclusion

The EDA shows how PhonePe Pulse data can be used to understand transaction activity, payment categories, user distribution, mobile brand representation, geographical performance, and growth trends across India.

The analysis identifies leading states and districts, highlights the most active transaction categories, and shows an overall increase in transaction and registered-user activity from 2018 to 2022.

The Power BI dashboard combines these findings into four interactive pages, making the data easier to explore and interpret.

This project demonstrates the use of data analysis, data modelling, DAX measures, KPI development, geographical visualization, and interactive reporting to generate meaningful insights from fintech data.