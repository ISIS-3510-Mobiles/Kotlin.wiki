
# 1. Design solutions with eventual connectivity strategies and argue your choices. You must describe which eventual connectivity scenarios are you going to manage. Moreover, you should describe your eventual connectivity scenarios and show how the app behaves on them. 

## **Home Page Products**

### **Choice:**

### **Choice:** 
We integrated Room, an SQLite object mapping library, for local data persistence to cache product data.

### **Justification:** 
Room provides a robust and efficient way to store structured data locally. By caching products locally, the app can retrieve and display product information even when the device is offline or experiencing connectivity issues. This choice enhances app performance, reduces network calls, and provides a better user experience.

### **Choice:**  
We utilized Kotlin coroutines to handle asynchronous operations, such as network requests and database access.

### **Justification:** 
Coroutines simplify asynchronous programming by allowing us to write code in a sequential manner while performing non-blocking operations. This ensures that network and database operations do not block the main thread, keeping the app responsive. Coroutines also integrate well with Room and Firebase, providing a clean and maintainable codebase.

### **Choice:**  
The app attempts to fetch data from the local cache first before reaching out to Firebase.

### **Justification:** 
Fetching from the cache first minimizes network usage and speeds up data retrieval. If the cache is empty (e.g., on first app launch) or outdated, the app fetches data from Firebase and updates the cache. This strategy ensures that users have access to data even without connectivity and that they receive the most recent data when possible.

### **Choice:** 
Implemented robust error handling in repository methods to catch exceptions during network requests and database operations.

### **Justification:** 
Proper error handling prevents crashes and ensures that the app can gracefully handle connectivity issues. By catching exceptions and providing fallback mechanisms (like using cached data), the app maintains functionality and provides feedback to the user when necessary.

### **Eventual Connectivity Scenarios Managed:** 
* First-Time Use Without Connectivity

* Offline Access After Data Has Been Cached

* Intermittent Connectivity

* Connectivity Restoration After Being Offline

* Network Errors During Data Fetching

### **Argumentation of Choices:** 

#### **Prioritizing User Experience:** 

By caching data locally and handling connectivity issues gracefully, we ensure that users have a positive experience regardless of network conditions.

#### **Performance Optimization:** 

Fetching data from the local database is faster than network requests, improving app responsiveness.

#### **Reliability and Robustness:** 

Implementing error handling and fallback mechanisms makes the app more reliable and less prone to crashes.

#### **Scalability:** 

Using Room and coroutines allows for efficient data management and can handle larger datasets as the app grows.

#### **Maintainability:** 

The use of modern development practices (e.g., MVVM architecture, coroutines) makes the codebase easier to maintain and extend.
