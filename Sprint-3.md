## Questions Week 10

**3. Storage limitations in the device**
- Monify App is not a heavy application and does not store large amounts of information locally. This is because our core functionalities do not require utilizing the device's storage, as all reports, notes, and camera functions are managed and secured entirely on the backend (servers). Consequently, there will be no user-generated images or comprehensive reports stored on the device, which significantly minimizes the app's footprint on local memory. The small amount of storage used locally is strictly dedicated to essential configurations, session tokens, and temporary data for synchronization purposes.

**4. The offline/fallback resources to be used(i.g., images)**

- The primary offline resources are focused on ensuring the integrity and persistence of data entered by the user while disconnected, such as incomes and expenses. When the app detects that the connection is lost, a fallback mechanism is activated: all new entries (including setting new goals) are stored in a local, temporary queue instead of failing. When the user regains connectivity, this queue automatically processes the pending operations, securely syncing the data with the backend services. For resources like reports and charts that require real-time server data, the fallback displays the last known cached information along with a clear warning that the data is outdated and will be refreshed automatically upon restoration of the network connection.
