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

Rationale:
This question evaluates how Monify’s current features align with the core and advanced functionalities offered by leading personal finance apps like Mint, YNAB, and Simplifi. Understanding these differences helps identify areas of strength (such as manual tracking, savings goals, and financial overviews) and gaps that limit competitiveness. From a product perspective, this analysis guides strategic feature development to enhance user experience and market position.

Implementation:
Monify currently includes essential features such as manual expense entry, goal tracking, and cloud-based authentication. However, competitors differentiate themselves with automated bank syncing, advanced budgeting, investment and net worth tracking, credit score monitoring, and bill/subscription management. Closing these gaps would involve integrating APIs for financial data aggregation (e.g., Plaid), developing dynamic budgeting tools, and expanding analytics to provide users with a more automated and holistic financial experience.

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
## MVVM + Repository Pattern
**Diagram 1 - Presentation/Data/Firebase Layers**

![alt](https://github.com/MovilesG13/Wiki/blob/main/Pictures/Arquitectura%20alto%20nivel%20_%20Mermaid%20Chart-2025-10-03-223416.png)

This diagram illustrates the overall architecture of the Monify application following the MVVM (Model-View-ViewModel) pattern with Repository abstraction. The Presentation Layer consists of Compose UI screens that observe state from ViewModels, which manage UI state and coordinate business logic. The Data Layer includes repositories that abstract data sources and handle communication with Firebase services. The Firebase Backend layer encompasses Authentication for user management, Cloud Functions for serverless business logic execution (createExpense, createIncome, getMonthlySummary), Firestore Database for persistent data storage, and Cloud Storage for receipt images. This layered architecture ensures separation of concerns, testability, and maintainability by clearly defining responsibilities for each component and establishing unidirectional data flow from the UI through ViewModels to Repositories and finally to Firebase services.

**Diagram 2 -  Database Schema**

![alt](https://github.com/MovilesG13/Wiki/blob/main/Pictures/Data%20model%20(Firestore).png)

This diagram presents the Firestore database schema organized hierarchically by user, demonstrating how data is structured and related within the application. Each authenticated user has a dedicated document under the users collection, containing subcollections for profile information, categories, expenses, incomes, goals, and metrics. The expenses collection stores transaction details including amount, currency, categoryId, optional description and notes, a timestamp field, and critically, a receiptImageUrl field that references the uploaded receipt photo in Cloud Storage. Similarly, the incomes collection maintains income records with source information and timestamps. The goals collection includes progress tracking through a nested subcollection that records percentage completion and delta amounts over time. This schema design ensures data isolation per user, efficient querying capabilities, and proper organization of related data while supporting the application's core features of expense tracking with receipt photos, income management, financial reporting, and savings goal monitoring.

**Diagram 3 - Sequence Diagram**

![alt](https://github.com/MovilesG13/Wiki/blob/main/Pictures/Arquitectura%20alto%20nivel%20_%20Mermaid%20Chart-2025-10-03-223559.png)

This sequence diagram details the complete flow for creating an expense with receipt photo capture, showcasing the integration of the device camera sensor with the Firebase backend. The process begins when the user fills the expense form and captures or selects a receipt photo through Android's camera intent or gallery picker. The UI delegates the image upload to the AddExpenseViewModel, which calls the ExpenseRepository's uploadReceiptImage method. The repository first authenticates the user via Firebase Auth to obtain the user ID, then uploads the image file to Cloud Storage under the path users/uid/receipts/receipt_id.jpg using FileProvider for secure URI handling. Once the upload completes, Cloud Storage returns a public download URL, which the repository passes back to the ViewModel to update the UI state. When the user submits the form, the ViewModel invokes createExpense on the repository with all expense data including the receipt image URL. The repository calls the Cloud Function createExpense via HTTPS Callable, which validates the data and writes the complete expense document to Firestore at /users/uid/expenses, storing the receipt URL alongside transaction details. This flow demonstrates proper separation of concerns, asynchronous operations handling, and the seamless integration of camera functionality with cloud storage and database persistence.

**Diagram 4 - Reports Architecture**

![alt](https://github.com/MovilesG13/Wiki/blob/main/Pictures/Arquitectura%20Reportes.png)

This diagram depicts the architecture of the Reports feature, which aggregates and visualizes expense data through a pie chart distribution by category. The ReportsScreen component observes the ReportsUiState managed by the ReportsViewModel, which contains the list of categories with calculated totals and percentages, along with loading and error states. When initialized, the ViewModel invokes the ExpenseRepository's getMonthlySummary method, which calls the corresponding Cloud Function. This serverless function queries Firestore to aggregate all expenses for the specified month, grouping them by categoryId and calculating totals for each category, as well as overall totals for expenses and income. The aggregated data returns through the repository to the ViewModel, which processes it by calculating percentages, assigning category-specific colors from the app's theme, and sorting categories by amount. The updated state triggers UI recomposition, rendering the PieChart component with visual representation of expense distribution and the CategoryList component showing detailed breakdowns. This architecture exemplifies the MVVM pattern's effectiveness in separating data aggregation logic (backend), presentation logic (ViewModel), and UI rendering (Composables) while leveraging Cloud Functions for efficient server-side data processing.


# Ethics Video
https://youtu.be/sMpanAMeFn4


