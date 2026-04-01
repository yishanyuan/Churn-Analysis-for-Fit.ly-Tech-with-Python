# Churn-Analysis-for-Fit.ly-Tech-with-Python
This practical exam is a core requirement for obtaining DataCamp's Data Analyst Certification

## Project goal:
* Find out the reasons for the users to churn, reduce the churn rates, and provide suggestions on the future actions.


## Workflow Overview:
* Set Business Metric -> Data Validation -> Data Visualization ->  Final Summary (Key Findings and Recommendations)


## Set Business Metric: Decrease in Churn Rate

* **Definition**: Churn rate means the rate of churns. I count the churn rates by groups in the following analysis. A group could be a state, a plan, a plan list price, a topic, or a login count. For example, if I want to count the churn rate in different states, I will group all the users by states, and then for each state, count the churn rate, which equals to the number of churns in that state divided by the number of users in that state.

* **Reasons**:
  1. Churn rate can help us evaluate the proportion of client loss, which impacts the potential revenues of the company in the future. The larger the churn rate, the more possible the company faces the loss of potential revenues. If we see a decerase in churn rate, we can expect that the potential revenues will increase.
  2. I count the churn rates by group in the following analysis, so that I can remove the influence of the number of samples in a group. Assuming that the chure rate in a group reflect a systematic issue in that group and that the churn rate in that group remains the same, when the number of users in the group grows, there will be more churns in that group. Therefore, using churn rate by group can let us focus on the specific group, and it is more cost-effective to try to increase the churn rate of some targetd groups which face the most problematic issue.

* **Baselines**:
From the graphs below, we can see the baselines of the churn rates by group. Take the graph "Churn Rate by State" for example, the baseline of churn rate in New Jersy is approximately 0.67. If the churn rate in New Jersey in the future is 0.65, we can say we successfully meet our goal.


## Data Validation

1. `da_fitly_account_info.csv`

    The original data in `da_fitly_account_info.csv` is **400 rows** and **8 columns**. After validation, there were still **400 rows** remaining. The following describes what I did to each column:

   * **customer_id**: I extracted the numeric part of the string as new customer ids, transformed the data type into "integer", and then renamed this column as "user_id". Therefore, I could merge this table with others using "user_id" as index. There were 400 unique IDs, as expected.
   * **email**: There were 400 unique emails, as expected.
   * **state**: There were 50 unique states, suggesting that some states are duplicated, as expected.
   * **plan**: There were 4 types, including Free, Basic, Pro, and Enterprise, as expected.
   * **plan_list_price**: There were 106 uniqle values, ranging from 0 to 148, and no missing values.
   * **churn_status**: There are 2 categories, "Y" and empty values. I replaced the empty values with "N".

2. `da_fitly_customer_support.csv`

    The original data in `da_fitly_customer_support.csv` is **918 rows** and **7 columns**. After validation, there were **918 rows** remaining. The following describes what I did to each column:

   * **ticket_time**: There were 918 unique values, as expected. I transformed the data type into "datetime".
   * **user_id**: There were 918 unique IDs, as expected. This column is the key linking to other tables.
   * **channel**: There were 4 categories, including 3 channels and unknown channel, which is labeled as "-". I replaced "-" with "Unknown".
   * **topic**: There were 4 types, including billing, technical, account, and other.
   * **resolution_time_hours**: There were 735 uniqle values, ranging from 0.52 to 32.46, and there were no missing values.
   * **state**: There were 2 categories, "0" and "1". I renamed this column as "support_state" to prevent ambiguity.
   * **comments**: There were 46 comments, and were all about requesting the company to erase their information.

3. `da_user_activity.csv`

    The original data in `da_fitly_user_activity.csv` is **445 rows** and **3 columns**. After validation, there were still **445 rows** remaining. The following describes what I did to each column:

   * **event_time**: There were 445 unique IDs, as expected. I transformed the data type into "datetime".
   * **user_id**: There were 445 unique emails, as expected. This column is the key linking to other tables.
   * **event_type**: There were 4 event types, including rea_article, watch_video, track_workout, and share_workout.

4. Merged file

    After validating `da_fitly_account_info.csv`, `da_fitly_customer_support.csv`, and `da_user_activity.csv`, I merged all three files into one using "user_id" as key. The main reason why I merged them all was that I could easily link the data, know the relationship among the datapoints, and manipulate them. The original data in the merged file is **1441 rows** and **15 columns**. After validation, there were **1257 rows** remaining. The following describes what I did to each column in the merged file:

   * **channel**: Filled the empty values with "No ticket"
   * **topic**: Filled the empty values with "No ticket"
   * **resolution_time_hours**: Filled the empty values with "0"
   * **support_state**: Filled the empty values with "No ticket" 
   * **event_type**: Filled the empty values with "No event" 
   * **comments**: I selected the users who left at least one comment, and then deleted their data for legal compliance. Then, I dropped this column.



## Data Visualization for single variables

1. `da_fitly_account_info.csv`

   * **Number of Accounts by State**: From the bar chart, we can see the distribution of the number of accounts in different states. Most accounts are in Virginia, Florida, and Vermont, and the least accounts are in New Hampshire and Maine.
   * ![alt text](Images/image.png)
   * **Number of Accounts by Plan**: From the bar chart, we can see the distribution of the number of accounts in different plans. Most people subscribe the basic plan, and the least people subscribe Pro plan. 
   * ![alt text](Images/image-1.png)
   * **Plan List Price Distribution**: From the histogram, we can see the distribution of the plan list prices. The lower the plan list price is, the more people there are paying that price.
   * ![alt text](Images/image-2.png)
   * **Number of Churns**: From the bar chart, we can see the number of churns. Most people do not churn.
   * ![alt text](Images/image-3.png)

2. `da_fitly_customer_support.csv`

   * **Number of Supports by Channel**: From the bar chart, we can see the distribution of the number of tickets received from different channels. Except for unknown channel, all the channels received almost the same amounts of tickets.
   * ![alt text](Images/image-4.png)
   * **Number of Supports by Topic**: From the bar chart, we can see the distribution of the number of tickets regarding about different topics. There are almost the same amounts of tickets for each topic.
   * ![alt text](Images/image-5.png)
   * **Distribution of Resolution Time Hours**: From the histogram, we can see the distribution of the resolution time. Most tickets were closed within 12 hours.
   * ![alt text](Images/image-6.png)


3. `da_user_activity.csv`

   * **Number of Event Types**: From the bar chart, we can see the distribution of the number of times that people engage in various activities.
   *![alt text](Images/image-7.png)


## Data Visualization for two variables

* **Distribution of Plan List Price by Plan**: From the box plot, we can see the distribution of plan list price for different plans. As expected, the more advanced the plan is, the higher the plan list price is.
* ![alt text](Images/image-8.png)
* **Distribution of Resolution Time by Churn Status**: From the box plot, we can see the distribution of resulution time for different churn status. The variable "Average resolution time" means the average resolution time for each user. If the average resolution time for a person equals to zero, then that person has not requested any support. If a person has requested multiple supports, we sum the resolution times of all requests to calculate the average for that person. As expected, the average resolution time for the churn is higher than for the non-churn. Therefore, it is important for the company to reduce the resolving time perhaps by increasing the operational efficiency.
* ![alt text](Images/image-9.png)

## Data Visualization for churn rates

* **Churn Rate by State**: From the bar chart, we can see the distribution of churn rates in different states. The churn rates are the highest in New Jersey and Louisiana. I suggest increasing marketing campaigns and advertising for the users in the two states.
* ![alt text](Images/image-10.png)
* **Churn Rate by Plan**: From the bar chart, we can see the distribution of the churn rates in different plans. The churn rate is the highest for free plan. For users with free plan, I suggest to offer incentives, such as coupons, for them, or encourage them to upgrade their plan. 
* ![alt text](Images/image-11.png)
* **Churn Rate by Plan List Price**: From the scatter plot, surprisingly, we can see that there is no clear relationship between plan list price and churn rate.
* ![alt text](Images/image-12.png)
* **Churn Rate by Topics**: From the bar chart, we can see the distribution of the churn rates in different topics. The churn rate is the highest for billing. That is, the churn rate for the users who encountered billing issues and requested the supports is the highest. It's recommmended that the company focuses more on addressing the billing issues and maybe streamlining the billing process.
* ![alt text](Images/image-13.png)
* **Churn Rate by Number of Logins**: From the bar chart, we can see the distribution of the churn rate and the number of logins. As expected, the churn rate is the highest for no login count, and with more login counts, the churn rates are lower. It's suggested that encourage the users to log in more frequently, maybe by introducing a daily check-in incentive.
* ![alt text](Images/image-14.png)

## Final summary 

* **Way to address the problem**: After setting the "Decrease in churn rate" as business metric, I explore the churn rates in different groups. From the graphs above, I found the churn rates in specific groups are high, so the company can aim at those groups and try to control their churn rates. To find out what drives churn, we need to further explore whether there are casual effects of the groups on the churn rates. For example, Does living in New Jersey cause the high churn rate in New Jersey? We can examine the casual relationship by conducting A/B tests, random experiments, etc.

* **Key Findings and Recommendations**:
  1. **Distribution of Resolution Time by Churn Status**: The average resolution time for the churn is higher than for the non-churn. Therefore, it is important for the company to reduce the resolving time perhaps by increasing the operational efficiency.
  2. **Churn Rate by State**: The churn rates are the highest in New Jersey and Michigan. I suggest increasing marketing campaigns and advertising for the users in the two states.
  3. **Churn Rate by Plan**: The churn rate is the highest for free plan. For users with free plan, I suggest to offer incentives, such as coupons, for them, or encourage them to upgrade their plan. 
  4. **Churn Rate by Topics**: The churn rate for the users who encountered billing issues and requested the supports is the highest. It's recommmended that the company focuses more on addressing the billing issues and maybe streamlining the billing process.
  5. **Churn Rate by Number of Logins**: The churn rate is the highest for no login count, and with more login counts, the churn rates are lower. It's suggested that encourage the users to log in more frequently, maybe by introducing a daily check-in incentive.
  6. **Other Recommendations**: I suggest to collect the reasons for churn directly from the users by adding the column for them to fill in at the time when they choose to unsubscribe the plan. In addition, the company can provide coupons for the users at the time when they choose to churn so as to keep them from unsubscription.

* **Benchmark Baseline**:
Based on the key findings, we can evaluate the churn rates for targeted states, targeted plan, and targeted topic in the future. By comparing the future values with baselines, we can tell whether the churn rates successfully decrease. Here are the baselines:
  1. Churn rate by state
  * ![alt text](Images/image-15.png)
  2. Churn rate by plan
  * ![alt text](Images/image-16.png)
  3. Churn rate by topic
  * ![alt text](Images/image-17.png)
