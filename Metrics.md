# Metrics - HEART Framework

The HEART framework is a collection of metrics formulated to assess user experience (UX) and the overall effectiveness of a product. Developed by Google, it offers a structured approach for evaluating both qualitative and quantitative dimensions of product usage. The framework centers on five primary areas: Happiness, Engagement, Adoption, Retention, and Task Success.
***
### Happiness:
This mainly focuses on user satisfaction, attitudes, and the perceived value of the product.

### Key Metrics:

- Net Promoter Score (NPS): Indicates how likely users are to recommend the app to others.

- Customer Satisfaction (CSAT): Evaluates user contentment with their overall experience.

### Metrics Collection:

- NPS: Gathered through a survey after users log in, asking them to rate their likelihood of recommending the app on a scale from 0 to 10. The score is derived by subtracting the percentage of detractors from the percentage of promoters.

- CSAT: Collected via a survey where users rate their experience on a scale of 1 to 5. The score is calculated by dividing the number of satisfied users by the total survey responses and then multiplying by 100.
***
### Engagement:
This area measures how often and deeply users interact with the product.

### Key Metric:

- Daily Active Users (DAU): Represents the number of unique users engaging with the app each day.

### Metrics Collection:

- DAU: Captured using Firebase Authentication under the usage tab, which tracks daily active users.
***
Adoption
This focuses on the number of new users starting to use the product or specific features.

### Key Metrics:

- Registration Rate: The proportion of users who complete the registration process compared to the total who visit the registration page.

- Click-through Rate (CTR): The percentage of users who navigate through the app’s goal-setting sections, often referred to as the "Golden Path."

### Metrics Collection:

- Registration Rate: Monitored through Google Analytics.

- CTR: Tracked using custom events that measure interactions with goal-setting pages.
***
### Retention
This measures the product’s ability to retain users over time.

### Key Metrics:

- Retention Rate: The percentage of users who continue using the app across specific time frames (e.g., Day 1, Day 7, and Day 30).

- Time from Last Login: The duration since a user last logged into the app, helping to assess engagement frequency.

### Metrics Collection:

- Retention Rate: Captured through Firebase Analytics.

- Time from Last Login: Measured using Firebase.

***
### Task Success
This assesses how effectively users can accomplish tasks and achieve their goals.

### Key Metric:

- Goal Completion Rate: The percentage of users who successfully fulfill their objectives within the app.

### Metrics Collection:

- Goal Completion Rate: Collected through custom events configured in Firebase Analytics.