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
- Rationale: This question helps users maintain awareness of their recent financial activity. By knowing when they last recorded an income or expense, users can identify gaps in tracking their finances, avoid forgetting transactions, and stay consistent with their budgeting habits. From the business perspective, tracking user activity timing can help detect engagement patterns and optimize notifications or reminders.
- Implementation: Each transaction (income or expense) is timestamped when recorded. The app queries the most recent transaction from the user’s stream of movements and displays the date or time in the UI, for example, in a summary section or in the home dashboard.


4. What is the most common type of income recorded?
- Rationale: This question helps both the user and the business understand patterns in income sources. For the user, seeing which type of income they most frequently receive (e.g., salary, freelance, gifts) can provide awareness and help with budgeting. For the business, identifying common income types can inform personalized recommendations, notifications, or features tailored to typical user behavior. II can even provide information to automate an income that repeats itself. 
- Implementation: Each income transaction includes a “type” field. The app aggregates all income transactions per type, counts their frequency, and identifies the type that appears most often. This can be visualized as a bar chart or list in the dashboard.

**Type 3 – Features Analysis**

5. How does our feature set compare with competitors most popular functionalities ?

- Rationale: This question evaluates how Monify’s current features align with the core and advanced functionalities offered by leading personal finance apps like Mint, YNAB, and Simplifi. Understanding these differences helps identify areas of strength (such as manual tracking, savings goals, and financial overviews) and gaps that limit competitiveness. From a product perspective, this analysis guides strategic feature development to enhance user experience and market position.

- Implementation: Monify currently includes essential features such as manual expense entry, goal tracking, and cloud-based authentication. However, competitors differentiate themselves with automated bank syncing, advanced budgeting, investment and net worth tracking, credit score monitoring, and bill/subscription management. Closing these gaps would involve integrating APIs for financial data aggregation (e.g., Plaid), developing dynamic budgeting tools, and expanding analytics to provide users with a more automated and holistic financial experience.

# Analytic Pipeline
![alt](https://github.com/MovilesG13/Wiki/blob/main/Pictures/Pipeline.png)

# Implemented Features 

1. User authentication screen (login & welcome screens, basic navigation flow).
2. Expense and income registration (forms to add transactions with category, amount, and date).
3. Saving goals management (view, and track saving goals with progress indicators).
4. Financial overview dashboard (home screen with income, expenses, and balance chart).
5. Notes screen with camera integration (users can take pictures with device camera to add expenses later).
6. Bottom navigation menu (Home, Savings, Reports, Profile, Notes).
7. In-app analytics visualizations (pie charts for spending categories, progress bars for saving goals).
8. Firebase integration for data storage (expenses, incomes, goals, and user actions stored in Firestore).

a) Sensor → cámara en notas.

b) Type 2 → progress update of goals

d) Smart feature → progreso dinámico de metas.

e) Authentication → login.

f) External service → Firebase Firestore.

# Arquitectural Design

Monify follows a client–server architecture with two main clients: one developed in Flutter and another in Kotlin.
Both clients handle the user interface, presentation logic, and local management of temporary data.
The server is implemented using Firebase, which acts as a Backend-as-a-Service. Firebase manages user authentication, cloud storage, and the database that stores users’ income, expenses, and savings goals.
Both clients communicate with Firebase through secure APIs, using the corresponding Firebase SDKs for each platform (Flutter SDK and Firebase Android SDK). This ensures a unified integration for services such as:
Firebase Authentication → for user sign-up and login.
Cloud Firestore → to store financial records like incomes, expenses, and goals.
Firebase Storage → to save images or receipts linked to financial transactions.

![](https://github.com/MovilesG13/Wiki/blob/main/Pictures/estuctura.png)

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

## Observer (Flutter)

In our financial application, we employ the Observer design pattern to keep the user interface in sync with real-time transaction data. Specifically, the app uses a Stream to represent a continuous flow of user movements (incomes and expenses). The StreamBuilder widget acts as the observer, subscribing to this stream and automatically rebuilding the relevant portions of the UI whenever new data is emitted. This ensures that the displayed balance and associated charts are always up-to-date without requiring manual refreshes. The rationale behind this choice is to provide a responsive and reactive user experience while maintaining a clean separation between the data source (observable) and the presentation layer (observer), aligning with modern reactive programming principles in Flutter.

![](https://github.com/MovilesG13/Wiki/blob/main/Pictures/Observer.png)

We chose the observer pattern because the application requires real-time updates to the user interface whenever transaction data changes. By using a stream of user movements as the observable and StreamBuilder as the observer, we achieve automatic synchronization between the data layer and the UI layer.This ensures that the displayed balance, charts and widgets reflect correct and latest data without manual intervention. 

## Builder (Flutter) 

In Monify, Flutter widgets such as StreamBuilder, BarChart, AppBar, and progress indicators exemplify the Builder pattern. These widgets take configuration parameters and dynamically construct complex UI elements based on those parameters. For example, the app uses bar charts to display incomes, expenses, and balance, a pie chart to show expense categories, and progress bars to visualize saving goals. The StreamBuilder widget acts as a dynamic builder that reacts to the transaction stream, updating all dependent components—charts, AppBar, and progress indicators—automatically whenever the underlying data changes. By leveraging this pattern, the application can generate highly configurable and reusable components that adapt to real-time data and user interactions.

<img src="https://github.com/MovilesG13/Wiki/blob/main/Pictures/graph1.png" width="500">

<img src="https://github.com/MovilesG13/Wiki/blob/main/Pictures/graph2.png" width="500">

<img src="https://github.com/MovilesG13/Wiki/blob/main/Pictures/graph3.png" width="300">


We chose to use those builder pattern elements to improve flexibility, modularity, and maintainability. It allows UI components to be easily customized without duplicating code, supports dynamic updates from streams or state changes, and promotes a clear separation between configuration and construction. In the context of Monify, it ensures that charts, progress bars, and balance displays are automatically rebuilt whenever a new expense or income is added, providing a reactive and consistent user experience. This improves responsiveness, and makes the interface highly adaptable. 

# Ethics Video
https://youtu.be/sMpanAMeFn4


