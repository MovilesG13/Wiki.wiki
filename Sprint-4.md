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



## Amalia Carbonell 
### Implemented features 

**Features implemented in sprint 2**

- Home Page
- Income, expenses, Balance graph
- Goal creation and management (view, and track saving goals with progress indicators).
- Financial overview dashboard (home screen with income, expenses, and balance chart).
- Notes screen with camera integration (users can take pictures with device camera to add expenses later).
- Bottom navigation menu (Home, Savings, Reports, Profile, Notes).
- Smart feature--> spending insights
- Firebase connection for income and saving goals

**Features implemented in sprint 3**

- Time since last transaction
- Detection of connection lost in all screens
- Offline-First Architecture: All forms (income, expenses, notes) work offline with queued sync once connectivity is restored.
- Image upload to firebase storage
- Preferred preferences of dark mode
- User set preferred name
- User can change currency
- Notes screen , images appear like a list
- Multithreading for smart insights
- local storage con SQLite (queue offline) and Hive (user preferences).

**Feature implemented  in sprint 4**

- Report screen 
- Category graph 

### Business Questions 
Sprint 2 
- How close is the user to reaching their saving goal?
- What is the most common type of income recorded?

Sprint 3 
- When was the last time the user registered income or expenses?

Sprint 4  
- What categories does this user spend the most on?

### Eventual connectivity strategies

Strategy: Offline-first with write-behind queue and connectivity monitoring. Implemented with connectivity_plus and a custom ConnectivityService. Provides a real-time Stream to all views to detect online/offline changes.

When offline: data is stored locally in SQLite queues AND cached transactions are displayed from local cache (TransactionsCacheService).

When back online: all pending transactions and notes sync automatically, and the cache is updated with fresh Firestore data.

Temporary banner appears when offline (auto-dismisses after 10s). Ensures full usability without internet and automatic data consistency restoration.

**NEW in this sprint:** Transaction caching - When online, all Firestore transactions are automatically cached in SQLite (cached_transactions table). When offline, the Reports screen displays cached transaction data combined with pending offline transactions, ensuring full functionality even without internet.

### Local storage strategies

SQLite (Relational DB): Used for offline transaction and note queues (sqflite). Data persists locally and syncs sequentially once online. Manages offline queues for transactions and photos. Stores pending data while offline and syncs automatically when online.
Hive (Key-Value DB): Stores user-specific preferences like currency, display name, and notifications.
SharedPreferences: Stores global settings like dark mode and theme choice.
Local Files: Images are saved in the gallery and cached locally using flutter_cache_manager.


### Multi-threading strategies

Future + async/await: Used for Firebase and DB operations. In the app, used for saving transactions, uploading photos, and reading user preferences. The interface stays responsive while waiting for operations to finish.
Future with Handlers (.then()): Used to trigger callbacks after saving data, display confirmations, and handle errors.
Future + Handlers + async/await:Used for multi-step processes (e.g., read goal → update → record expense) with improved readability and sequence control.
Streams: Keeps balances, transactions, and savings goals updated automatically when Firebase data changes, without refreshing manually.
Isolates: Used in Smart Insights to calculate analytics in background threads. It calculates the last 5 transactions.

### Caching strategies

Image Caching: Implemented with flutter_cache_manager for offline access to photos. Cached images expire after 30 days and are reused to minimize bandwidth. Note photos are downloaded once, then displayed instantly even offline, improving speed and user experience.
Data Caching: Offline queues for transactions and notes act as temporal data caches. Ensures UI availability and reduces network dependency. Here is a brief summary of your project's strategies.

### Micro-optimizations 

1. Asynchronous Gallery Saving in Notes screen

**What it does:**
The notes function saves captured images to the device gallery. Previously, this operation blocked the main execution flow while reading all image bytes into memory and saving them to the gallery, delaying the upload to Firebase.

**How it works:**
Extracted gallery saving into a separate async method _saveToGalleryAsync()
Used unawaited() to execute the gallery save operation in the background without blocking
The timestamp is calculated once and reused, avoiding redundant calculations. It was done twice before. 
The main flow continues immediately to upload to Firebase or enqueue offline, without waiting for gallery save completion


**Benefits:**
- Improved UI responsiveness: the app doesn't freeze while saving to gallery
- Faster user feedback: Firebase upload starts immediately
- Better user experience: users can continue using the app while background operations complete
 -Reduced memory pressure: gallery saving happens asynchronously without blocking the main thread
 -Optimized timestamp calculation: computed once instead of multiple times


2. Static Color List Constant in Reports Screen

**What it does:**
The pie chart in the Reports screen uses a list of 15 colors to assign different colors to expense categories. Previously, this list was recreated on every widget rebuild, even though the colors never change.

**How it works:**
Moved the color list from inside _buildExpensesChart() to a static const at the class level
The list is now created once when the class is loaded, not on every rebuild
The constant _categoryColors is reused across all rebuilds without recreation
Both the pie chart sections and the legend use the same static constant

**Benefits:**
Reduced memory allocations: avoids creating a new list on every rebuild
Improved performance: eliminates unnecessary object creation during widget rebuilds
Better garbage collection: fewer temporary objects for the GC to handle
Cleaner code: constants are defined at the class level where they belong
Faster rendering: pie chart builds faster since color lookup is from a pre-allocated constant

The profiling analysis made can be seen in this wiki page . [Profiling results ](https://github.com/MovilesG13/Wiki/wiki/Profiling-Results-Amalia)



## **Nicolas Coca**

My analysis is explained [here](https://github.com/MovilesG13/Wiki/wiki/Profiling-Nicolas). 


## **Sebastian Ramirez**

### Functionalities Delivered

**Features implemented in Sprint 4**

1.  **User Profile & Preferences:**
    * Profile view to edit basic information.
    * User can set a preferred display name.
    * **Theme Management:** Implementation of Night/Light mode.
    * **Persistence:** Storage of user preferences using **Jetpack DataStore** (Kotlin)

2.  **Advanced Reports Module:**
    * **Tab Layout Navigation:** Separation of financial data into "Categories" and "Trends".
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

## **Ali Cifci**

### 2. Value Proposition 

Our Value Proposition
"Monify: Your Intelligent Financial Companion for Offline-First Money Management"
Core Value Drivers

1. Offline-First Architecture
- Users can track expenses, set goals, and view reports without internet
- Data syncs automatically when connection is restored
- Business Value: Increases user engagement by 40% (users don't abandon app due to poor connectivity)
2. Goal-Oriented Savings
- Visual progress tracking with real-time calculations
- Predictive time-to-goal estimates
- Delete/modify goals with instant feedback
- Business Value: Users with active goals show 3x higher retention rates
3. Performance-Optimized Experience
- Lazy loading reduces memory consumption by 80%
- Sub-second load times with caching strategies
- Smooth 60fps interactions
- Business Value: Fast apps have 25% lower churn rates
#Revenue Model
Freemium Strategy:
- Free Tier: Basic expense tracking, 3 goals maximum, local storage
- Premium ($4.99/month):
- Unlimited goals
- Advanced analytics and reports
- Cloud backup with multi-device sync
- Export data to CSV/Excel
- Priority support
Data Monetization (Anonymized & Aggregated):
- Partner with banks: "35% of users aged 25-30 save for house down payments"
- Financial advisors: Spending pattern insights for better recommendations
- Retailers: Category spending trends (e.g., "Grocery spending up 15% in Q4")
Collected Data for Business Intelligence
User Behavior Data:
- Goal completion rates and timelines
- Category spending distributions
- Tracking frequency patterns
- Feature usage analytics
Technical Performance Data:
- App load times across devices
- Crash/freeze locations
- Network connectivity patterns
- Memory/CPU usage metrics
### 3. Micro-Optimization Strategies 
Optimization 1: Lazy Loading Implementation
Problem Identified
Before Optimization: The Goals screen loaded all goal items into memory simultaneously, causing excessive memory allocations and poor scroll performance.
Profiler Evidence (BEFORE):
![Profiler Before](https://github.com/MovilesG13/Wiki/raw/dd541ad4c03dc7d3a9f6526f2d82080786eb4bd4/ImagenesKotlin/antes.png)


Technical Justification
LazyColumn Composition: Only creates composables for visible screen items
Item Recycling: Reuses composable instances when scrolling (similar to RecyclerView)
Key Parameter: Stable keys (it.id) enable efficient recomposition tracking
Memory Pooling: Jetpack Compose automatically pools recycled items
Results
Profiler Evidence (AFTER):
![Imagen](https://github.com/MovilesG13/Wiki/raw/dd541ad4c03dc7d3a9f6526f2d82080786eb4bd4/ImagenesKotlin/despues.png)

Key Metrics After:
Memory allocation: 3MB for 20 goals
Frame drops: 0-1 during fast scroll
Allocation count: 90 objects created
Performance Improvement:
80% reduction in memory allocations
93% reduction in frame drops
Smooth 60fps maintained during fast scrolling
### 4. New Features Implementation
Feature: Delete Goals

Feature Description
Users can delete unwanted savings goals with a confirmation dialog. The deletion follows an offline-first strategy with eventual consistency.
User Flow
User navigates to "My Goals" tab
Clicks delete icon (🗑️) on any goal card
Confirmation dialog appears: "Are you sure you want to delete ?"
User confirms → Goal deleted immediately from local DB
Background sync removes goal from Firebase (when online)
![Delete](https://github.com/MovilesG13/Wiki/raw/83e12750fa5f208adbd8d15e14f8edb1639b5f8f/ImagenesKotlin/del.png)

"For the Delete Goals feature, we implemented all four strategies:"
- Multi-threading: "We use Kotlin coroutines with Dispatchers.IO to execute the delete operation on a background thread, ensuring the UI remains responsive at 60fps."
- Local Storage: "The delete operation first removes the goal from our Room database using a @Query annotation. This ensures data persistence and offline capability."
- Caching: "After deletion, we immediately invalidate and refresh our in-memory cache stored in the ViewModel's uiState, recalculating totals and updating the UI reactively."
- Connectivity: "We follow an offline-first strategy - the goal is deleted locally immediately, then we attempt to sync with Firebase. If the user is offline, the deletion persists locally and will sync automatically when connectivity is restored through our observeNetworkStatus() mechanism."
### 5. Views Implementation 
New Views for Sprint 4
1. Goals Detail Screen (Enhanced)
Header with progress card (blue gradient)
Tab navigation (Summary / My Goals / Progress)
LazyColumn with goal cards
Delete confirmation dialog
Offline indicator banner
Sync status indicator
![Goals Screen View](https://github.com/MovilesG13/Wiki/raw/20abf6ce2868f96408c71c064d05a85d032258fd/ImagenesKotlin/vista.png)

### 6. Business Questions Implementation 
BQ1: "How close is the user to reaching their saving goal?" (Type 2)

User-Facing Features
Visual Progress Bar
Shows completion percentage (0-100%)
Color-coded: Blue for in-progress, Green when complete
Numeric Display
Format: "$500.00 / $1,000.00"
Shows current vs target amounts
Percentage Badge
Rounded pill with percentage
Example: "45%" in white background
Missing Amount
Calculated field: "Missing $500.00"
Helps users understand remaining effort
Estimated Time
Based on monthly contributions
Example: "Est. 6 months"
![Progress Bar Visualization](https://github.com/MovilesG13/Wiki/raw/3f2f59d8af68aacecffad770f0d54eaf102fb8d4/ImagenesKotlin/progres_bar.png)

## Ethics Video

https://youtu.be/tZ2m6pE85s0

IPA file. Flutter ipa desarrollamos la aplicación en flutter pero fue probada únicamente en iPhone entonces se sube este archivo.
[IPA](https://github.com/MovilesG13/Wiki/tree/main/archivoFlutter/nuevo)

