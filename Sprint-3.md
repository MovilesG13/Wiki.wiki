## Questions Week 10
**1. Single Points of Failure (SPOF)**
- Firebase connection:
If Firebase services (Firestore, Auth, or Storage) go down or the user loses internet connection, the app cannot read or write data.
- Firebase Authentication:
If authentication fails or tokens expire, users will be unable to log in or access their personal data.
- Single backend dependency:
All data depends on one Firebase project — if it’s misconfigured or deleted, the entire app loses access to stored information.
- Client-side logic (Flutter app):
Bugs or crashes in key widgets (e.g., transaction saving or chart display) can block users from managing finances even if Firebase is up.
- Local storage/session data:
If local preferences or cached data get corrupted, users may experience logout loops or data display errors.

**2. Features Requiring Offline Experience**
- View recent transactions:
Allow users to see their most recent income, expenses, and goals from locally cached data.
- Add new income or expense offline:
Let users record new incomes or expenses offline, storing them temporarily in local storage .
- Update savings goals:
Users can modify goal progress locally; changes sync automatically when the connection is restored.
- Offline read mode:
Core parts of the dashboard (summary, charts, or last balance) should display from cached values when no internet is available.
- Sync on reconnect:
Once the device reconnects, all pending offline actions are sent to Firebase and the data refreshes.

**3. Storage limitations in the device**
- Monify App is not a heavy application and does not store large amounts of information locally. This is because our core functionalities do not require utilizing the device's storage, as all reports, notes, and camera functions are managed and secured entirely on the backend (servers). Consequently, there will be no user-generated images or comprehensive reports stored on the device, which significantly minimizes the app's footprint on local memory. The small amount of storage used locally is strictly dedicated to essential configurations, session tokens, and temporary data for synchronization purposes.

**4. The offline/fallback resources to be used(i.g., images)**

- The primary offline resources are focused on ensuring the integrity and persistence of data entered by the user while disconnected, such as incomes and expenses. When the app detects that the connection is lost, a fallback mechanism is activated: all new entries (including setting new goals) are stored in a local, temporary queue instead of failing. When the user regains connectivity, this queue automatically processes the pending operations, securely syncing the data with the backend services. For resources like reports and charts that require real-time server data, the fallback displays the last known cached information along with a clear warning that the data is outdated and will be refreshed automatically upon restoration of the network connection.

**5. What happens the first time a user opens the app?**

1.User Signs Up: The user creates an account for the first time using Firebase Authentication (e.g., with email and password).

2.authOnCreate is Triggered: As soon as the account is created, your backend automatically executes the authOnCreate function.

3.User Profile Creation: The function creates a new profile document for the user in the Firestore database. This document is pre-filled with default settings:

•displayName: null

•currency: "USD"

•locale: "en-US"

4.Default Categories are Created: To provide a good out-of-the-box experience, the function creates a default set of spending categories for the user, such as "Food", "Transport", "Bills", and "Shopping". This means the user doesn't have to start from a completely blank slate.

5.Metrics Document is Initialized: A metrics document is also created to store summary data, with initial values set to zero or null.

6.App Loads: The user is then taken to the main screen of the app. Because they have no transactions yet, their balance will be $0, and the "Financial Overview" chart will be empty, waiting for them to log their first income or expense.

**6. What is the data expiration policy?**

 Data persists in the database as long as the user's account exists. The only way data is removed is if a user is manually deleted from the Firebase Authentication console, which would trigger the deletion of all their associated data in Firestore.

**7 How are you going to detect eventual connectivity events? On demand? With a background service?

### 7. How are you going to detect eventual connectivity events?

We will use a **hybrid detection strategy** combining **on-demand checks** and a **foreground listener**, avoiding the need for complex background services.

- **Foreground detection (listener):**  
  While the app is running, it will continuously monitor connectivity changes (e.g., switching between Wi-Fi, mobile data, or offline mode). This allows the interface to react instantly — for example, displaying an “Offline” banner or triggering a data sync once the connection is restored.

- **On-demand verification:**  
  Before executing any operation that depends on the backend (Firebase read/write), the app performs a quick connectivity check.  
  - If **online**, the action proceeds normally.  
  - If **offline**, the action is stored locally in a temporary queue until the connection returns.

- **App resume re-sync:**  
  When the user reopens the app or it returns to the foreground, the system re-checks connectivity. If the device is back online, any pending offline actions (such as unsynced transactions or goal updates) are automatically sent to Firebase.

This approach is reliable for end users, and efficient in terms of performance and battery usage — ensuring smooth synchronization without relying on continuous background processes.

