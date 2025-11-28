## 2. Eventual Connectivity Strategy

### **Overview**
The Finance App allows users to register their daily expenses and visualize spending analytics. Since users may not always have internet access, the app includes **eventual connectivity strategies** to ensure that all actions can still be performed offline and synchronized once connectivity is restored.

### **Scenarios to Manage**

#### 1. Adding expenses or income while offline
- When the user tries to add a new expense or income without an internet connection, the app temporarily stores the data in a local queue using `sqflite`.
- Each unsynced expense is marked as *pending* and displayed locally so the user can still see their recent additions.
- Once the device reconnects, the app automatically uploads these pending transactions to Firebase Firestore and updates their status to synced.

#### 2. Viewing data in offline mode
- If the user opens the dashboard without connectivity, the app retrieves data from the cached Firebase data stored locally.
- The interface displays a "Last updated at [timestamp]” message to inform that data might not be current.

#### 3. Slow or unstable network
- When the network is intermittent, the app retries failed Firebase writes using an exponential backoff strategy.
- If all retries fail, the data is added to the same local pending queue and handled in the next sync cycle.

---

### **Technical Design**

- **Connectivity Detection:**  
  Uses the `connectivity_plus` package to monitor real-time changes in network status (Wi-Fi, mobile data, none).  
  When the status changes to connected, the app triggers a background sync process.

- **Local Storage:**  
  Implemented with `sqflite` to temporarily store unsynced expenses, using a lightweight table with fields such as `id`, `amount`, `category`, `date`, and `synced (bool)`.

- **Sync Mechanism:**  
  - Implemented as a background process that listens for connection changes.  
  - When connectivity returns, it pushes all unsynced records to Firebase and marks them as synced.  
  - The user receives a SnackBar notification confirming synchronization.

- **Cache Management:**  
  Firebase automatically caches the most recent queries locally.  
  In addition, the app stores a small local summary (total expenses, last 5 transactions) to allow quick offline visualization.

---

### **Expected Behavior**

| Scenario | App Behavior |
|-----------|---------------|
| User adds an expense offline | Data saved locally → Automatically synced when online |
| Internet restored | Pending data synced to Firebase → “Data synced” message shown |
| Network unstable | Retries writes up to 3 times → moves to pending queue if still failing |

## 3. Business Questions implemented
**Sebastian Ramirez**
- When was the last time the user registered income or expenses?

**Amalia Carbonell**
- When was the last time the user registered income or expenses?

## 4 Functionalities 
## Amalia Carbonell 
### Functionalities delivered 
Features implemented in sprint 2
1. Home Page 
2. Income, expenses, Balance graph 
3. Goal creation and management (view, and track saving goals with progress indicators).
4. Financial overview dashboard (home screen with income, expenses, and balance chart).
5. Notes screen with camera integration (users can take pictures with device camera to add expenses later).
6. Bottom navigation menu (Home, Savings, Reports, Profile, Notes).
7. Smart feature--> spending insights 
8. Firebase connection only for income and saving goals 

Features implemented in sprint 3 
1. time since last transaction 
2. detection of connection lost in all screens
3. Offline-First Architecture: All forms (income, expenses, notes) work offline with queued sync once connectivity is restored.
4. Image upload to firebase storage 
5. preferred preferences of dark mode
6. User set preferred name 
7. User can change currency 
8. Notes screen , images appear like a list
9. Multithreading for smart insights 
10. local storage con SQLite (queue offline) and Hive (user preferences).


### Business questions 
- When was the last time the user registered income or expenses?
Rationale: 

Tracking the last recorded transaction helps measure user engagement and usage frequency.
It improves user experience by showing recent activity and giving temporal context for financial decisions.
From a business perspective, it supports activity analytics and inactive user detection.
Technically, it demonstrates real-time tracking and enables efficient debugging and auditing.

Implementation:

The data comes from TransactionService.userMovementsStream(), which streams all user transactions from Firestore, ordered by createdAt.
A background isolate computes the most recent timestamp without blocking the UI.
The result is displayed in the Smart Insights section as a relative time (“3 hours ago”, “2 days ago”, etc.).
It updates automatically when new transactions arrive or when offline data is synchronized.
If no transactions exist, the element remains hidden.

### Eventual connectivity strategies
- Strategy: Offline-first with write-behind queue and connectivity monitoring.
Implemented with connectivity_plus and a custom ConnectivityService.
Provides a real-time Stream<bool> to all views to detect online/offline changes.
- When offline: data is stored locally in SQLite queues.
- When back online: all pending transactions and notes sync automatically.
- Temporary banner appears when offline (auto-dismisses after 10s). Ensures full usability without internet and automatic data consistency restoration.

### Local storage strategies 

1. SQLite (Relational DB):
Used for offline transaction and note queues (sqflite).
Data persists locally and syncs sequentially once online.
Manages offline queues for transactions and photos. Stores pending data while offline and syncs automatically when online.
2. Hive (Key-Value DB):
Stores user-specific preferences like currency, display name, and notifications.
3. SharedPreferences:
Stores global settings like dark mode and theme choice.
4. Local Files:
Images are saved in the gallery and cached locally using flutter_cache_manager.

### Multi-threading strategies 
- Future + async/await: Used for Firebase and DB operations. In the app, used for saving transactions, uploading photos, and reading user preferences. The interface stays responsive while waiting for operations to finish.
- Future with Handlers (.then()): Used to trigger callbacks after saving data, display confirmations, and handle errors.
- Future + Handlers + async/await:Used for multi-step processes (e.g., read goal → update → record expense) with improved readability and sequence control.
- Streams: Keeps balances, transactions, and savings goals updated automatically when Firebase data changes, without refreshing manually.
- Isolates: Used in Smart Insights to calculate analytics in background threads. It calculates the last 5 transactions. 

### Caching strategies 

- Image Caching:
Implemented with flutter_cache_manager for offline access to photos.
Cached images expire after 30 days and are reused to minimize bandwidth. Note photos are downloaded once, then displayed instantly even offline, improving speed and user experience.
- Data Caching:
Offline queues for transactions and notes act as temporal data caches.
Ensures UI availability and reduces network dependency.
Here is a brief summary of your project's strategies.

## Sebastian Ramirez
### Functionalities Management

**Features implemented in Sprint 2**
1. **Home Page:** Central hub for navigation and summary.
2. **Financial Balance:** Real-time tracking of Income, Expenses, and Goals.
3. **Goal Management:** Creation, visualization, and progress tracking for saving goals.
4. **Financial Overview Dashboard:** dedicated reports screen displaying detailed expense analytics.
5. **Camera Integration:** Feature allowing users to capture receipt images via the device camera for expense validation.
6. **Navigation:** Bottom navigation menu implementation (Home, Goals, Reports, Profile).
7. **Cloud Connectivity:** Firebase integration restricted to income, expenses, and goals data.

**Features implemented in Sprint 3**
1. **Time Since Last Transaction:** Logic to calculate and display the time elapsed since the last offline activity.
2. **Connectivity Monitoring:** Real-time detection of connection loss across all application screens.
3. **Offline-First Architecture:** Enabled offline functionality for all forms (Income, Expenses, Home) with a queued synchronization system once connectivity is restored.
4. **Cloud Storage:** Image upload capability to Firebase Storage.
5. **Image Caching:** Local caching strategy for transaction photos.
6. **Async Home Page:** Management of the Home Page using multi-threading asynchronous implementation.
7. **Local Persistence:** Implementation of Room Database for storing offline transactions.

### Business questions
- **When was the last time the user registered income or expenses?**

**Rationale:**
Tracking the last recorded transaction ensures traceability of the user's financial activity and offers transparency regarding their habits. From a business perspective, this metric is essential to analyze user engagement, track activity frequency, and evaluate the overall performance of the product idea.

**Implementation:**
The timestamp is derived from the `SyncWorker`, which is triggered by the Home Page. When initiated, the `SyncWorker` is responsible for uploading all offline transactions stored in the local Room database and synchronizing them with Firestore. To ensure data consistency, every transaction in both Firestore and local storage utilizes a precise timestamp (`ts`).

### Eventual connectivity strategies
- **Offline Monitoring:** Managed by a custom `ConnectivityObserver` that tracks network status across all screens.
- **Local Persistence:** When offline, data is automatically stored in the local database.
- **Auto-Sync:** Upon restoring connectivity, all pending transactions and goals are synchronized automatically in the background.
- **User Feedback:** A temporary banner appears when the device goes offline, ensuring the user is aware of the state while maintaining full app usability.

### Local storage strategies

1. **Room (Relational DB):**
   Used to manage offline transactions. It acts as a reliable queue for data waiting to be synchronized with the cloud.
2. **Local Files:**
   Used to save receipt images from the gallery and cache them locally, ensuring media accessibility even without an internet connection.

### Multi-threading strategies applied to TransactionSyncWorker

- **Coroutines + Suspend Functions:**
  Used inside the `doWork()` method to handle high-latency I/O operations without blocking the thread. Specifically applied when calling `expenseRepo.uploadReceiptImage(uri)` and `expenseRepo.createExpense(...)`. The worker suspends execution while waiting for the image to upload to Firebase Storage and the data to reach Firestore, keeping the system efficient while waiting for the network response.

- **Try-Catch + Result Strategy:**
  Used to ensure the stability of the synchronization process. Each transaction is wrapped in a `try-catch` block; if a specific expense fails to sync (e.g., due to a corrupted image), the error is caught, logged, and the `incrementSyncAttempts` function is triggered locally. This ensures that a single failed item does not crash the entire batch process.

- **Sequential Dependency Chain:**
  Used for critical "Data Integrity" logic. We implement a strict sequential flow using multiple `await` (suspend) calls:
  1. Await Image Upload → Get URL.
  2. Await Firestore Creation (using the URL from step 1).
  3. Await Room Database Update (move from pending to synced).
  This chaining guarantees that a transaction is never confirmed locally until we have successfully received the confirmation and the image URL from the cloud.

### Caching strategies

- **Reports Caching:**
  Ensures that when the user is offline or accesses the section again, they can consult their categorical transaction history instantly. This strategy significantly improves user experience by reducing load times and network dependency.

---

## 1. Multi-threading & Concurrency

The app uses **Kotlin Coroutines** as its modern concurrency strategy.

* **How:** Operations that take time (network calls to Firebase, database queries) are launched inside a `viewModelScope.launch { ... }` block in your ViewModels (like `LoginViewModel` and `HomeViewModel`).
* **Why:** This runs the code on a **background thread**, preventing the UI from freezing. It uses `suspend` functions (like in your Repositories) and `try/catch` blocks to manage async success or failure.

---

## 2. Local Storage (Caching)

The app uses the **Room Database** (`AppDatabase.kt`) as its local storage, or "cache."

* **How:** The app have Data Access Objects (DAOs) like `PendingExpenseDao`, `PendingIncomeDao`, and `SyncedTransactionDao` that define how to read/write data.
* **Why:** This makes the app **offline-first**. It can read and write data even with no internet, making the app feel fast and reliable.

---

## 3. Caching & Connectivity Strategy

The app uses a smart **"Offline-First"** model combined with background synchronization.

### Login
* **Connectivity:** `LoginViewModel` uses `ConnectivityObserver` to check the network. It disables the login/signup buttons and shows an "Offline" banner if there is no connection.
* **Storage:** `TokenManager` locally saves the user's auth token to keep them logged in between app launches.

### Transactions (Add Expense/Income)
* **Connectivity:** The UI checks for a connection to enable/disable the "Save" button.
* **Caching (Offline-First):** When you save a new transaction, it is **saved locally** to the `PendingExpenseDao` or `PendingIncomeDao` immediately. This is very fast.
* **Concurrency:** A `SyncWorker` (background job) is likely responsible for observing the network and uploading these "pending" transactions to Firebase automatically when the phone is online.

### Home
* **Connectivity:** The `HomeViewModel` calls remote Firebase functions (`getProfileName`, `getMonthlySummary`) to get the latest summary.
* **Caching:** The `HomeRepository` then **combines** this remote data with *all* local data (from `SyncedTransactionDao`, `PendingExpenseDao`, etc.) to build the complete list of weekly transactions. This ensures the user sees both their old and new (pending) items.



### Business questions 
- When was the last time the user registered income or expenses?
Rationale: 

Tracking the last recorded transaction helps measure user engagement and usage frequency.
It improves user experience by showing recent activity and giving temporal context for financial decisions.
From a business perspective, it supports activity analytics and inactive user detection.
Technically, it demonstrates real-time tracking and enables efficient debugging and auditing.

Implementation:

The data comes from TransactionService.userMovementsStream(), which streams all user transactions from Firestore, ordered by createdAt.
A background isolate computes the most recent timestamp without blocking the UI.
The result is displayed in the Smart Insights section as a relative time (“3 hours ago”, “2 days ago”, etc.).
It updates automatically when new transactions arrive or when offline data is synchronized.
If no transactions exist, the element remains hidden.

### Eventual connectivity strategies
- Strategy: Offline-first with write-behind queue and connectivity monitoring.
Implemented with connectivity_plus and a custom ConnectivityService.
Provides a real-time Stream<bool> to all views to detect online/offline changes.
- When offline: data is stored locally in SQLite queues.
- When back online: all pending transactions and notes sync automatically.
- Temporary banner appears when offline (auto-dismisses after 10s). Ensures full usability without internet and automatic data consistency restoration.

### Local storage strategies 

1. SQLite (Relational DB):
Used for offline transaction and note queues (sqflite).
Data persists locally and syncs sequentially once online.
Manages offline queues for transactions and photos. Stores pending data while offline and syncs automatically when online.
2. Hive (Key-Value DB):
Stores user-specific preferences like currency, display name, and notifications.
3. SharedPreferences:
Stores global settings like dark mode and theme choice.
4. Local Files:
Images are saved in the gallery and cached locally using flutter_cache_manager.

### Multi-threading strategies 
- Future + async/await: Used for Firebase and DB operations. In the app, used for saving transactions, uploading photos, and reading user preferences. The interface stays responsive while waiting for operations to finish.
- Future with Handlers (.then()): Used to trigger callbacks after saving data, display confirmations, and handle errors.
- Future + Handlers + async/await:Used for multi-step processes (e.g., read goal → update → record expense) with improved readability and sequence control.
- Streams: Keeps balances, transactions, and savings goals updated automatically when Firebase data changes, without refreshing manually.
- Isolates: Used in Smart Insights to calculate analytics in background threads. It calculates the last 5 transactions. 

### Caching strategies 

- Image Caching:
Implemented with flutter_cache_manager for offline access to photos.
Cached images expire after 30 days and are reused to minimize bandwidth. Note photos are downloaded once, then displayed instantly even offline, improving speed and user experience.
- Data Caching:
Offline queues for transactions and notes act as temporal data caches.
Ensures UI availability and reduces network dependency.

## **2. Design Solutions with Eventual Connectivity Strategies (Ali)**
Connectivity Strategy Selected:
 We implemented an Offline-First architecture. The app does not depend on network availability for core functionality, using a local database (Room) as the Single Source of Truth (SSoT). UI components always read from the local database, providing instant access to data. Network synchronization with Firebase happens in the background and is treated as a secondary operation to update local data.
Justification:
User Experience: The app is fully usable even without internet, showing the last synced data without errors or infinite loading screens.


Perceived Performance: Reading from local storage ensures instant screen rendering.


Resource Optimization: Network calls are minimized and only performed when necessary, reducing battery and data usage.


Eventual Connectivity Scenarios and App Behavior:
User with Internet Connection:


UI loads instantly from Room.


Background coroutine calls refreshGoals() to fetch fresh data from Firebase.


If new data is available, Room is updated, and the UI refreshes automatically.


User without Internet Connection:


UI loads instantly from cached local data.


Background network call fails but is caught in a try-catch block.


No error is shown to the user; the app remains fully functional.


User Regains Internet Connection:


Next time a refresh is triggered, data syncs automatically in the background.


UI updates seamlessly with the latest information from Firebase.



9. Functionalities and Design Details Implemented in Sprint
a. Features Delivered (including previous sprint):
User Authentication: Login, Sign-Up, and session management using Firebase Authentication.


Home Screen: Central hub providing access to all main functionalities.


Savings/Goals Management: View and track savings goals; fully functional offline.


Transaction Recording: Add Income and Add Expenses screens, compatible with Android 8+ and backward-compatible handling.


Reports: View detailed reports of finances.


b. Key Questions (BQs) Addressed in This Sprint:
Average App Loading Time: The app’s main screens (Home, Savings, Reports) load in under 200 milliseconds, measured from navigation to full data display.
Performance Goal Compliance: Yes, this meets our performance goal. By using an Offline-First architecture with Room as the local single source of truth and disk caching, the UI loads data instantly while background synchronization updates the cache silently. Users experience fast, seamless, and uninterrupted performance even without internet



c. Eventual Connectivity Strategy:
Offline-First: The UI always loads from Room. Background sync with Firebase updates local cache silently. Failures are caught and ignored to maintain uninterrupted user experience.


d. Local Storage Strategy:
Single Source of Truth (SSoT) using Room. The database acts as the authoritative source for the app. UI observes a Flow from Room, completely decoupled from network logic.


e. Multi-threading Strategy:
Kotlin Coroutines for all I/O operations (network and database).


viewModelScope used to launch background tasks, automatically cancelling work if the user leaves the screen.


f. Caching Strategy:
Disk Cache with Cache-Aside pattern:


UI reads instantly from Room.


Background network refresh retrieves updated data.


Room cache is updated if new data is found.


UI automatically reflects the latest data.


## Ethics Video 
https://youtu.be/U7fE--noPSU

Flutter ipa 
desarrollamos la aplicación en flutter pero fue probada únicamente en iPhone entonces se sube este archivo. 
[ipa](https://github.com/MovilesG13/Wiki/blob/main/archivoFlutter/Runner_unsigned.ipa)
