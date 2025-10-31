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

## 4 Functionalities 
Amalia Carbonell 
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



### Business questions 
- When was the last time the user registered income or expenses?

### Eventual connectivity strategies
### Local storage strategies 
### Multi-threading strategies 
### Caching strategies 
