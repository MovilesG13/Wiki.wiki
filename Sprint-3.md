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
