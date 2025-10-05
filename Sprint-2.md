# Business Questions 

The following list shows the business questions that were implemented in this sprint, with their respective type and rationale

**Type 2 – Direct User Experience Improvement**

1. What categories does this user spend the most on?
- rationale: This question helps the user gain awareness of their main spending habits by identifying which categories (e.g., food, transport, entertainment) account for the largest share of their expenses. By knowing this, users can make informed decisions, adjust their budgets, and find opportunities to save money. From the business side, understanding user spending categories can also improve recommendations and personalization in the app.
- Implementation: Expense data is logged with its category each time the user records a transaction. These records are aggregated by category, and totals are visualized (e.g., in a pie or bar chart) to show which categories account for the largest share of the user’s spending.
2. How close is the user to reaching their saving goal?
- Rationale: This question helps users stay motivated by showing their progress toward specific saving goals (e.g., a new phone or vacation). Visualizing how much they’ve saved compared to the target makes goals feel achievable and reduces the risk of users abandoning them.
- Implementation: Each saving goal has a target amount and a current saved value. The app calculates progress as a percentage (saved / target * 100) and displays it in real time through a progress bar or percentage indicator on the goals screen.

3. When was the last time the user registered income or expenses?

**Type 3 – Features Analysis**

4. How does our feature set compare with competitors most popular functionalities ?


# Analytic Pipeline
![alt](https://github.com/MovilesG13/Wiki/blob/main/Pictures/Pipeline.png)

# Implemented Features 

1. User authentication screen (login & welcome screens, basic navigation flow).
2. Expense and income registration (forms to add transactions with category, amount, and date).
3. Saving goals management (create, view, and track saving goals with progress indicators).
4. Financial overview dashboard (home screen with income, expenses, and balance chart).
5. Notes screen with camera integration (users can add notes with optional photos taken from the device camera).
6. Bottom navigation menu (Home, Savings, Reports, Profile, Notes).
7. In-app analytics visualizations (pie charts for spending categories, progress bars for saving goals).
8. Firebase integration for data storage (expenses, incomes, goals, and user actions stored in Firestore).

a) Sensor → cámara en notas.

b) Type 2 → progress update of goals

d) Smart feature → progreso dinámico de metas.

e) Authentication → login.

f) External service → Firebase Firestore.

# Arquitectural Design

