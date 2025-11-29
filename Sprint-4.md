## Propose and justify the value proposition 

Propose and justify the value proposition of your app basing on
your implemented features, implemented business questions, proposed revenue
model, and collected data

### **Value Proposition**
Our app empowers students and young professionals to take control of their finances through a simple, personalized, and intelligent financial management experience. By combining offline-first capabilities, real-time insights, smart categorization, savings goal tracking, and a clean, motivating interface, the app transforms personal finance from a stressful task into an accessible daily habit. Users can seamlessly record income, expenses, and notes— even without internet—while the system automatically syncs and updates insights once connectivity returns. Through personalized analytics, such as spending breakdowns, saving progress, and recent activity summaries, the app provides meaningful guidance that helps users understand their financial behavior and make better decisions. Unlike traditional budgeting tools that are overwhelming or too rigid, our solution focuses on usability, personalization, and context-based insights, giving users clarity, motivation, and confidence as they work toward their financial goals. Ultimately, the app positions itself as a supportive financial companion designed to help young users build long-lasting, healthy money habits.

### **Revenue Model**
To ensure sustainable monetization while maintaining a positive user experience, we adopt a freemium model supported by diverse and ethical revenue streams:
1. In-App Advertising (lightweight and non-intrusive)
Native ads integrated naturally into the interface.
Optional rewarded video ads (e.g., unlock extra insights temporarily).
Minimal banners for free-tier users, placed carefully to avoid disruption.
2. In-App Purchases & Subscriptions
One-time or monthly payment to remove ads entirely.
Premium features for subscribers, including:
Advanced analytics
Personalized financial recommendations
Enhanced Smart Insights
Multi-goal tracking with deeper breakdowns
3. Data Monetization (aggregated and anonymized)
Aggregate spending trends may be valuable for banks, fintech companies, and retailers.
Always done ethically, transparently, and without any identifiable personal data.
4. Optional Donations
Users who appreciate the free version can voluntarily support development through small contributions.
This diversified model allows the app to remain accessible to all users while generating revenue through upgrades and responsible data analysis.
### **Business Questions and Their Value**
The app implements several core business questions that drive user value, product intelligence, and strategic insights. Each one contributes to personalization, better decisions, and long-term engagement.
1. What categories does this user spend the most on?
Helps users identify spending patterns.
Provides context for budgeting and savings goals.
Supports personalized recommendations and targeted insights.
2. How close is the user to reaching their saving goal?
Increases user motivation by showing progress.
Strengthens goal-oriented habits and financial discipline.
Creates opportunities for premium features like advanced goal analytics.
3. When was the last time the user registered income or expenses?
Provides a quick understanding of user activity and consistency.
Supports engagement strategies (e.g., reminders for inactivity).
Enhances Smart Insights by adding temporal context.
4. What is the most common type of income recorded?
Helps users understand recurring financial inflows.
Useful for planning, forecasting, and personalized suggestions.
Allows the app to adapt dynamically to user patterns.
5. How does our feature set compare with competitors’ most popular functionalities?
Demonstrates that our value proposition is differentiated.
Highlights strengths such as offline-first architecture, photo notes, customizable preferences, and smart insights.
Helps refine the product roadmap based on market gaps.
### **Integrated Justification**
By addressing these business questions and implementing the features that support them—offline queues, SQFlite storage, Firebase synchronization, caching, isolates for smart analytics, photo notes, personalized preferences, and real-time streams—the app delivers high value to users while generating actionable product intelligence. The combination of data collection, user insights, and a flexible revenue model allows the app to scale sustainably while offering a meaningful, personalized financial-management experience.

# PORFAVOR NO BORREN LO QUE NO ESTE EN LA SECCION DE SU NOMBRE 

## Amalia Carbonell 

## Nicolas Coca

## Sebastian Ramirez

### Functionalities Delivered

**Features implemented in Sprint 4**

1.  **User Profile & Preferences:**
    * Profile view to edit basic information.
    * User can set a preferred display name.
    * **Theme Management:** Implementation of Night/Light mode.
    * **Persistence:** Storage of user preferences using **Jetpack DataStore** (Kotlin)

2.  **Advanced Reports Module:**
    * **Tab Layout Navigation:** Separation of financial data into "Categories" and "Trends".
    * **Categories Tab:** Monthly summary with a Pie Chart distribution and detailed list.
    * **Trends Tab:** Line graph displaying a **6-month historical comparison** of expenses.
    * **Smart Financial Insights:** Automatic generation of financial advice based on the user's spending habits (e.g., comparisons with the previous month, average spending alerts).

3.  **Offline-First & Connectivity:**
    * Full offline support for the Reports screen.
    * Connectivity Observer integration to detect network changes in real-time.

### Performance Micro-Optimizations

To ensure the application runs smoothly on lower-end devices and conserves battery life, we implemented specific micro-optimizations targeting CPU cycles and Memory allocation.

**Methodology**

We followed a "Measure-Optimize-Verify" approach:

- Baseline Measurement: Profiling the app under stress conditions to identify bottlenecks.

- Implementation: Applying targeted code changes to reduce object allocation.

- Verification: Re-profiling to quantify the improvements.

### Collection Processing Optimization (Lazy Evaluation)
Problem: The ReportsViewModel processes transaction lists combining Cloud and Local data. Using standard Iterable operations (filter, map) creates a new temporary list in memory for each step, causing "Memory Churn".

Implementation: We migrated to Kotlin Sequences (asSequence()).

Benefit: Sequences evaluate operations lazily (element by element) avoiding intermediate collection allocation. This reduces the frequency of Garbage Collection events during tab switching.

### Code Snippet:

Kotlin

// Before (Inefficient)
val pendingInMonth = pendingExpenses.filter { ... }

// After (Optimized)
val pendingInMonth = pendingExpenses.asSequence().filter { ... }.toList()

### Profiling Results (Evidence)
To validate these strategies, we conducted a stress test rapidly switching between Categories and Trends tabs (15 interactions).

**Baseline (Before Optimization)**

Memory Usage: Peaked at 143.3 MB.

Analysis: High fragmentation in the "Others" category (102 MB) due to temporary objects.

<img width="1799" height="813" alt="Screenshot 2025-11-28 225543" src="https://github.com/user-attachments/assets/95deb54d-936a-4c5a-9873-a4c6a975c0e0" />


**Optimized (After Implementation)**

Memory Usage: Dropped to 115.2 MB.

Analysis: A ~20% reduction in total memory consumption (saving approx. 28 MB). The memory graph is flatter, proving that asSequence() successfully prevented the allocation of unnecessary intermediate objects.

<img width="1802" height="813" alt="Screenshot 2025-11-28 230736" src="https://github.com/user-attachments/assets/dc261d2c-0cd8-4dd1-a380-1d4054ef788b" />


### Business Questions
* **Which app features are underused by users?**

**Rationale:**
Tracking which app features are underused is critical to analyzing the relevance of new developments (specifically the new "Trends" tab). Responding to these questions allows for data-driven product decisions, potentially reducing maintenance costs if a new feature does not achieve expected engagement results.

**Implementation Strategy:**
This feature is implemented using **Firebase Analytics**. We integrate analytic counters to track screen views and interactions:
* `screen_view`: Triggered when the user switches between the "Categories" and "Trends" tabs.
* By comparing the traffic volume between the default view (Categories) and the new feature (Trends), we can determine the adoption rate.

### Eventual Connectivity Strategies
*Strategy:* Offline-first architecture with specialized behaviors per module.

**Profile Management Strategy:**

- Critical Data (Name/Currency): Follows a "Restricted Access" pattern. To prevent data consistency conflicts with the backend, editing these specific fields is disabled (enabled = false) when the device is offline.

- UI Preferences (Theme): Follows an "Optimistic Local" pattern. Theme changes (Night/Light mode) are applied instantly and persisted locally via DataStore regardless of network status, ensuring immediate user feedback.

**Reports Hybrid Sync:**

- Offline: The app displays data from the local Room database (Pending + Cached Synced transactions).

- Online: When connectivity is restored, the ReportsViewModel automatically fetches fresh data from Firebase Cloud Functions and merges it with local pending transactions to update the charts without manual refreshing.

- User Feedback: A temporary red banner appears to notify the user of offline activity, ensuring transparency regarding data currency.

### Local Storage Strategies
**Room Database:**

- Reserved for complex, structured data: Transactions (Pending & Synced) and Budgeting Goals.

- Acts as the single source of truth for the offline mode in Home and Reports screens.

**Jetpack DataStore (Preferences):**

- Used to store lightweight key-value pairs: Theme Choice, Currency (USD/COP), and User Display Name.

- Benefit: Acts as a high-performance cache, allowing the HomeViewModel to display the personalized user greeting immediately upon launch without waiting for a database query.

### Multi-threading Strategies
**Parallel Data Fetching (Tendency Screen):**

The Tendency feature utilizes Kotlin Coroutines with async/await to perform parallel network requests.

- Process: The ReportsViewModel triggers 6 simultaneous calls to the backend—one for each of the last 6 months—inside Dispatchers.IO.

- Benefit: This "Scatter-Gather" pattern significantly reduces loading time compared to sequential fetching.

**Reactive Flow Combination (Home Screen):**

We utilize Flow.combine within the viewModelScope to merge independent data streams: Transaction History (from Room) and User Profile Settings (from DataStore).

- Benefit: This ensures that if the user updates their Name or Currency in the Profile screen, the Home screen recalculates balances and updates the UI instantly and asynchronously without requiring a full screen refresh.

- Background Calculation: Complex aggregations (merging Offline Room data + Online Firebase data) are offloaded to Dispatchers.Default to prevent UI freezing (ANR).

### Caching Strategies

**Hybrid Data Merging (Read-Through):** The app implements a robust merging strategy. When displaying reports:

- It instantly loads available data from the Local Database.

- It fetches fresh data from the Cloud (if online).

- It intelligently merges both sources (Cloud History + Local Pending) to display the most up-to-date financial snapshot.

Preference State Caching: The MainViewModel exposes User Preferences as StateFlows (Hot Flows). This keeps the current Theme and User Name in memory, preventing repeated disk reads on every UI recomposition and ensuring smooth theme transitions.

View State Caching: The Line Chart and Insights data are retained in the TrendsUiState. This ensures that data persists during configuration changes (like switching tabs or screen rotation) without triggering unnecessary network calls.

## Ali Cifci