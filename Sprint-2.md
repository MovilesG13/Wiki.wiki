# Business Questions 

The following list shows the business questions that were implemented in this sprint, with their respective type and rationale

**Type 1 – App’s Telemetry**
1. What is the distribution of iOS and Android devices where the app is installed?
- Rationale: Helps understand user base distribution and prioritize testing, bug fixing, and design decisions for the dominant platform.
- Implementation: The app logs device type (iOS/Android) at installation/login → stored in users table in Supabase → aggregated in Power BI → displayed as pie/bar chart.
2. What is the average app loading time, and is it within our performance goal?
- Rationale: Ensures the app meets usability standards; slow loading times negatively affect retention.
- Implementation: App logs loading_time for each session → stored in sessions table in Supabase → Power BI calculates average and distribution → visualized in line or bar charts.

**Type 2 – Direct User Experience Improvement**

3. When was the last time the user registered income or expenses?
- Rationale: Detects inactive users and helps design re-engagement strategies.
- Implementation: Each transaction has a created_at timestamp in transactions table → Power BI calculates last activity per user and aggregate inactivity metrics.

4. What categories does this user spend the most on?
- Rationale: Identifies main spending habits → can inform app recommendations or personalized feedback.
- Implementation: Each transaction is tagged with category in Supabase → aggregated spend per category → Power BI shows top categories via pie/bar chart.

5. How close is the user to reaching their saving goal?
- Rationale: Provides motivation to users and helps identify overall progress trends.
- Implementation: Each goal in Supabase has target_amount and saved_amount → Power BI computes % progress per user and aggregates across all users.

6. How often does this user track their expenses (daily, weekly, monthly)?
- Rationale: Shows user engagement patterns and highlights frequent vs. occasional users.
- Implementation: Power BI groups transactions.created_at by user and frequency buckets (daily/weekly/monthly).

**Type 3 – Features Analysis**

7. How often do users personalize their spending categories compared to using the default ones?
- Rationale: Evaluates the importance of customization in user satisfaction.
- Implementation: Supabase logs whether a category is default or custom → Power BI counts proportion of transactions per type.

8. Which type of savings goals (short-term vs. long-term) are most commonly created and actually completed?
- Rationale: Identifies which goals are most motivating and achievable for users.
- Implementation: Supabase stores goal_type (short/long) and status (completed/pending) → Power BI aggregates completion rates by type.

**Type 4 – Benefits from Data**

9. Which spending categories could be most attractive to potential partners (e.g., food delivery apps, transport companies, entertainment services) for targeted promotions or advertising?
- Rationale: Reveals potential business partnerships and monetization opportunities.
- Implementation: Power BI aggregates spending by category from transactions table → identifies top categories → visualized as ranked bar chart.

10. Which times of the month (beginning, middle, end) show the highest expense peaks across all users?
- Rationale: Provides insight into spending cycles (e.g., salary dates, end-of-month rush). Useful for timing promotions or notifications.
- Implementation: Supabase stores transactions.date → Power BI creates calculated column grouping into Beginning (1–10), Middle (11–20), End (21–31) → aggregate spend → bar chart.

**Type 5 – Mixed Nature**

11. How does the frequency of notifications/reminders interact with user engagement (too few vs. too many)?
- Rationale: Balances communication without overwhelming the user.
- Implementation: Supabase logs notifications sent (notifications table) and user actions (transactions, goals) → Power BI correlates notifications count with engagement level → scatter or line chart.

12. Is there a relationship between app loading time and whether users complete financial tasks (logging expenses, setting goals) during that session?
- Rationale: Links technical performance with task completion → shows if slow performance reduces productivity.
- Implementation: Supabase stores sessions with loading_time and session_id → joined with user_actions table → Power BI calculates completion rate per loading time bucket → bar chart.