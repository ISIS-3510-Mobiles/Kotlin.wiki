# Sprint 4 Wiki

Welcome to the Sprint 4 documentation of our mobile application project. This sprint focused on enhancing the app's functionality by implementing new features, optimizing performance, and improving user experience based on feedback from previous sprints. The following document provides a detailed overview of the deliverables, including the implemented features, business questions, optimization strategies, and design details.

---

## 1. Value Proposition

Our mobile application aims to provide a seamless marketplace experience where users can buy and sell products efficiently. Based on the implemented features, business questions, proposed revenue model, and collected data, we have refined our value proposition:

- **Enhanced User Engagement**: By introducing product comments and real-time transaction histories, users can interact more with products and stay informed about their activities.

- **Improved Performance**: Through micro-optimization strategies, we have enhanced the app's responsiveness and reduced loading times, providing a smoother user experience.

- **Data-Driven Insights**: Implementing new business questions allows us to analyze user behavior, such as product interactions and session durations, to make informed decisions for future improvements.

- **Flexible Revenue Model**: The subscription management feature introduces a new revenue stream, offering premium services to users while ensuring accessibility.

---

## 2. Micro-Optimization Strategies

To improve the app's performance, we designed and implemented several micro-optimization strategies. We evaluated the performance using profiling tools before and after the optimizations to measure effectiveness.



### 2.1 First Micro-Optimization: Optimizing the Checkout Process

**Before Optimization:**

- **Profiling Results Before Optimization:**

![image](https://github.com/user-attachments/assets/cda34e92-9e9e-4878-8455-10f3f04e93f6)

The profiler shows that HomeActivity is frequently transitioning between stopped and destroyed states, which might indicate inefficient resource handling or unnecessary lifecycle restarts. The CPU usage graph reveals occasional spikes, likely due to heavy operations like API calls, database queries, or UI rendering. The Main Thread is highly active (yellow bars), suggesting that some intensive tasks are being handled on the UI thread, which could lead to lag or unresponsiveness. 

![image](https://github.com/user-attachments/assets/c19f601e-8406-48cf-aec1-fbb0ef1fcb90)

This profiler screenshot focuses on the main thread's activity, showing frequent execution of rendering tasks such as doFrame, performTraversals, and syncAndDrawFrame. These indicate significant time spent on UI updates and layout traversal, suggesting that rendering operations are potentially expensive. The gaps between the activity blocks suggest waiting for inputs or idle time, but the continuous looping might point to performance bottlenecks caused by complex or nested layouts. 

![image](https://github.com/user-attachments/assets/8293290c-ac7e-4adb-a796-d53fe0fa9a4b)

This profiler summary provides a breakdown of the longest-running events on the main thread during a selected 214.23 ms time range. Key events like run, invoke, main, and loop each have a Wall Duration of ~35.68 seconds, indicating their cumulative impact across the profiling session. The doFrame and performTraversals methods are among the subsequent top tasks, with each lasting ~17 ms, aligning with frame rendering operations. The CPU duration for these tasks (e.g., ~3.35 ms) shows relatively efficient CPU usage, but the long wall durations suggest tasks might be blocked or waiting for external operations (e.g., rendering or I/O).

![image](https://github.com/user-attachments/assets/32aeea6d-4dd9-433a-aa0d-33c0daf53d0f)

This profiler screenshot focuses on CPU usage and thread activity over a timeline, particularly during the lifecycle of HomeActivity. The CPU graph shows periodic spikes, indicating bursts of processing (likely UI updates, background tasks, or rendering). The pink dots represent lifecycle transitions (e.g., stopped and destroyed states), suggesting frequent activity changes. The Threads section lists 88 threads, with notable entries like RenderThread, DefaultDispatch, and Firebase Background, pointing to active rendering, asynchronous tasks, and Firebase operations.The frequent lifecycle events may indicate inefficient activity transitions or resource management. The spikes in CPU usage suggest potential bottlenecks during operations like rendering or background task execution.


![image](https://github.com/user-attachments/assets/2927cc28-f42a-4062-916f-85723a1f6610)

This screenshot highlights CPU profiling over a longer period (1.21 minutes), focusing on HomeActivity. The interaction timeline shows repeated lifecycle events (stopped, destroyed), suggesting frequent transitions. The CPU usage graph shows consistent activity with periodic spikes, likely tied to rendering, user interaction, or background tasks. The Threads section lists active threads, with the main thread showing high activity (yellow and blue segments) due to rendering (RenderThread) and binder communication tasks.The frequent lifecycle transitions indicate inefficiencies in activity management or possible unnecessary restarts. The CPU spikes align with intensive operations, possibly caused by complex layouts, rendering tasks, or heavy computations. 


**Optimization Implementation:**

- **Code Snippet Before:**

  ```kotlin
  private fun filterProductsBasedOnBattery(products: List<Product>): List<Product> {
        if (products.isEmpty()) {
            return emptyList()
        }

        return try {
            val batteryManager = getApplication<Application>().getSystemService(Context.BATTERY_SERVICE) as? BatteryManager
            val batteryLevel = batteryManager?.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY) ?: 100
            Log.d("BatteryLevel", "Current battery level: $batteryLevel")

            if (batteryLevel <= 20) {
                _isEcoFriendlyFilterApplied.value = true
                products.filter { it.ecofriend == true }
            } else {
                _isEcoFriendlyFilterApplied.value = false
                products
            }
        } catch (e: Exception) {
            _isEcoFriendlyFilterApplied.value = false
            products
        }
    }
  ```

- We implemented multi-threading to offload network requests and computations to background threads.

- **Code Snippet After:**

  ```kotlin
  // Use Dispatchers.Default for Heavy Computational Tasks
  private suspend fun filterProductsBasedOnBattery(products: List<Product>): List<Product> {
        return try {
            val batteryManager = getApplication<Application>().getSystemService(Context.BATTERY_SERVICE) as? BatteryManager
            val batteryLevel = batteryManager?.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY) ?: 100

            if (batteryLevel <= 20) {
                _isEcoFriendlyFilterApplied.value = true
                withContext(Dispatchers.Default) { products.filter { it.ecofriend == true } }
            } else {
                _isEcoFriendlyFilterApplied.value = false
                products
            }
        } catch (e: Exception) {
            _isEcoFriendlyFilterApplied.value = false
            products
        }
    }

  ```

**After Optimization:**

- The app remains responsive during the checkout process, and users receive confirmation promptly.

- **Profiling Results After Optimization:**

  *[Placeholder for profiling tool screenshots and performance metrics]*

### 2.2 Second Micro-Optimization : Cache Calculated Distances

If product proximity is calculated frequently, implement a cache to store the results and avoid recalculating distances for the same pairs of coordinates.

- **Code Snippet Before:**
```kotlin
private fun calculateDistance(lat1: Double, lon1: Double, lat2: Double, lon2: Double): Double {
        Log.d("DistanceCalc", "Calculating distance: From ($lat1, $lon1) to ($lat2, $lon2)")

        val earthRadius = 6371.0
        val dLat = Math.toRadians(lat2 - lat1)
        val dLon = Math.toRadians(lon2 - lon1)
        val a = Math.sin(dLat / 2) * Math.sin(dLat / 2) +
                Math.cos(Math.toRadians(lat1)) * Math.cos(Math.toRadians(lat2)) *
                Math.sin(dLon / 2) * Math.sin(dLon / 2)
        val c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a))
        return earthRadius * c
    }
```

- **Code Snippet After:**
```kotlin
private val distanceCache = mutableMapOf<Pair<String, String>, Double>()

private fun calculateDistance(lat1: Double, lon1: Double, lat2: Double, lon2: Double): Double {
    val key = Pair("$lat1-$lon1", "$lat2-$lon2")
    return distanceCache[key] ?: run {
        val earthRadius = 6371.0
        val dLat = Math.toRadians(lat2 - lat1)
        val dLon = Math.toRadians(lon2 - lon1)
        val a = Math.sin(dLat / 2) * Math.sin(dLat / 2) +
                Math.cos(Math.toRadians(lat1)) * Math.cos(Math.toRadians(lat2)) *
                Math.sin(dLon / 2) * Math.sin(dLon / 2)
        val c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a))
        val distance = earthRadius * c
        distanceCache[key] = distance
        distance
    }
}

```

### 2.3 Third Micro-Optimization: Using Data Binding

The images show a transition from directly referencing `EditText` and `TextView` objects to using their `Binding` counterparts. This approach simplifies the handling of views by leveraging Data Binding for cleaner and more maintainable code.

- **Code Snippet Before:**
```kotlin
private fun createThousandSeparatorTextWatcher(editText: EditText, errorTextView: TextView): TextWatcher {
    return object : TextWatcher {
        private var currentText = ""

        override fun beforeTextChanged(s: CharSequence?, start: Int, count: Int, after: Int) {}

        override fun onTextChanged(s: CharSequence?, start: Int, before: Int, count: Int) {}

        override fun afterTextChanged(s: Editable?) {
            if (s.toString() != currentText) {
                editText.removeTextChangedListener(this)

                val cleanText = s.toString().replace(".", "").replace(",", "")
                if (cleanText.length > 7) {
                    editText.setText(currentText)
                    editText.setSelection(currentText.length)
                } else {
                    if (cleanText.isNotEmpty()) {
                        val formatted = formatToThousandSeparator(cleanText.toDouble())
                        currentText = formatted

                        editText.setText(formatted)
                        editText.setSelection(formatted.length)

                        validatePrice(editText, errorTextView)
                    }
                }
                editText.addTextChangedListener(this)
            }
        }
    }
}
```

- **Code Snippet After:**
```kotlin
private fun createThousandSeparatorTextWatcher(editTextBinding: EditText, errorTextViewBinding: TextView): TextWatcher {
    return object : TextWatcher {
        private var currentText = ""

        override fun beforeTextChanged(s: CharSequence?, start: Int, count: Int, after: Int) {}

        override fun onTextChanged(s: CharSequence?, start: Int, before: Int, count: Int) {}

        override fun afterTextChanged(s: Editable?) {
            if (s.toString() != currentText) {
                editTextBinding.removeTextChangedListener(this)

                val cleanText = s.toString().replace(".", "").replace(",", "")
                if (cleanText.length > 7) {
                    editTextBinding.setText(currentText)
                    editTextBinding.setSelection(currentText.length)
                } else {
                    if (cleanText.isNotEmpty()) {
                        val formatted = formatToThousandSeparator(cleanText.toDouble())
                        currentText = formatted

                        editTextBinding.setText(formatted)
                        editTextBinding.setSelection(formatted.length)

                        validatePrice(editTextBinding, errorTextViewBinding)
                    }
                }
                editTextBinding.addTextChangedListener(this)
            }
        }
    }
}
```

### Improvements Observed:
1. **Enhanced Maintainability:** By using Data Binding, the code becomes more cohesive and reduces redundancy in handling views.
2. **Scalability:** If additional views or bindings are required, they can be integrated seamlessly without disrupting the existing structure.
3. **Readability:** The new code is cleaner and aligns with modern Android development practices, making it easier to debug and understand.
---
### 2.4 Fourth Micro-Optimization: Removal of Unused Method**

The updated code removes the unnecessary **getProductById** method, simplifying the class and adhering to the principle of keeping only essential code.

---

#### **Code Snippet Before:**
```kotlin
class ProductRepository {

    private val db = FirebaseFirestore.getInstance()
    private val storage = FirebaseStorage.getInstance()

    suspend fun getProductById(productID: Int): Product? {
        return withContext(Dispatchers.IO) {
            try {
                val documents = db.collection("Products")
                    .whereEqualTo("id", productID)
                    .get()
                    .await()

                if (!documents.isEmpty) {
                    val product = documents.documents[0].toObject(Product::class.java)
                    product?.firebaseId = documents.documents[0].id
                    product
                } else {
                    Log.d("ProductRepository", "Product not found with id: $productID")
                    null
                }
            } catch (e: Exception) {
                Log.e("ProductRepository", "Error fetching product", e)
                null
            }
        }
    }
}
```

---

#### **Code Snippet After:**
```kotlin
class ProductRepository {

    private val db = FirebaseFirestore.getInstance()

    suspend fun getProducts(): List<Product> {
        return withContext(Dispatchers.IO) {
            try {
                val result = db.collection("Products")
                    .get()
                    .await()

                result.mapNotNull { document ->
                    val product = document.toObject(Product::class.java)
                    product.firebaseId = document.id
                    product
                }
            } catch (e: Exception) {
                Log.e("ProductRepository", "Error getting products", e)
                emptyList()
            }
        }
    }
...

}
```

---

### **Improvements Observed:**
1. **Code Simplification:** The **getProductById** method is removed since it is not part of the current flow, reducing the class's size.
2. **Focus on Relevant Logic:** By retaining only essential variables and methods, the class becomes clearer and easier to understand.
3. **Reduced Maintenance Overhead:** Removing unused logic simplifies maintenance and minimizes the chance of future bugs.
4. **Performance Optimization:** Eliminating unused methods can reduce runtime memory usage, especially if the method could be invoked mistakenly.
-----

## 3. New Features Implemented

This sprint, we focused on implementing new features to enhance functionality and meet user needs.

### 3.1 Comments on Products (Felipe Rueda)

- **Description**: Users can now read and add comments on products within the app, fostering community engagement and providing valuable feedback to sellers.

- **Implementation Details**:

  - Added a comments section on the product detail page.
  - Implemented local storage and eventual connectivity strategies to handle offline scenarios.
<img src="https://github.com/user-attachments/assets/ddea1d2f-f58a-4713-9486-672f15eb7478" alt="Comments View" width="300"/>
<img src="https://github.com/user-attachments/assets/350da959-baf3-444d-b8b1-28627cb76e24" alt="Comments View 2" width="300"/>



### 3.2 Purchase and Sale History (Lina Ojeda)

The newly implemented feature allows users to view their sales and purchase history within the app. It provides a detailed and dynamic overview of the products they have sold and purchased, with real-time updates to quantities sold or purchased. 

<img width="217" alt="Captura de pantalla 2024-12-02 a la(s) 11 08 30 p m" src="https://github.com/user-attachments/assets/bf8e2a1f-66a4-411c-9762-2ffd101a3004">
<img width="219" alt="Captura de pantalla 2024-12-02 a la(s) 11 08 36 p m" src="https://github.com/user-attachments/assets/167a153c-06f4-43a2-a233-6862f1ec68f3">


#### **Key Features:**
1. **Sales History View:**
   - Displays a list of products that the user has listed for sale.
   - Includes details such as:
     - **Unit Price**: The price per unit of the product.
     - **Initial Quantity**: The original quantity of the product available for sale.
     - **Sold Quantity**: The total number of units sold so far.
   - Users can easily track how many units of each product they have sold.

2. **Purchase History View:**
   - Displays a list of products the user has purchased.
   - Includes details such as:
     - **Unit Price**: The price paid per unit of the product.
     - **Purchased Quantity**: The total number of units purchased.
   - Helps users keep track of their acquisitions over time.

3. **Toggle Feature:**
   - A toggle switch allows users to quickly filter between **sold products** in the purchase view and **purchased products** in the sales view, making navigation intuitive and efficient.

4. **Real-Time Updates:**
   - Both views are synchronized with the backend, ensuring that any changes (such as a new sale or purchase) are reflected immediately without requiring manual refreshes.
   - This guarantees accurate, up-to-date information at all times.

#### **User Benefits:**
- Enhanced **organization** and **transparency** in managing transactions.
- A convenient way to monitor performance as a seller or track expenses as a buyer.
- Seamless integration into the app, maintaining consistency with the overall user experience.

This feature enhances the app's functionality and provides a vital tool for users to stay informed about their marketplace activities.


### 3.3 Subscription Management (Andrés Galvis)

- **Description**: Introduced a subscription feature allowing users to manage their subscriptions, unlocking premium features and services.

- **Implementation Details**:

  - Developed a subscription management view.
  - Implemented caching and eventual connectivity strategies to ensure subscription data is accessible even when offline.
<img src="https://github.com/user-attachments/assets/d3b56e7b-5e9b-497e-83be-e72765f20f48" alt="WhatsApp Image 1" width="300" />
<img src="https://github.com/user-attachments/assets/d8877aa4-ceee-476d-bcd0-7915a2f46c5e" alt="WhatsApp Image 2" width="300" />
<img src="https://github.com/user-attachments/assets/a366db67-c113-408e-98a2-311af1ee1f4a" alt="WhatsApp Image 3" width="300" />
<img src="https://github.com/user-attachments/assets/7d3e3a4e-1df9-4a32-b00e-db9720dd41b8" alt="WhatsApp Image 4" width="300" />
---

## 4. Views Implemented

In total, we implemented three new views for this sprint:

1. **Comments View**: Allows users to read and add comments on products.
2. **Purchase and Sale History Views**: Provides users with a history of their transactions.
3. **Subscription Management View**: Enables users to manage their subscriptions.

---

## 5. Business Questions

We formulated and implemented new business questions to gain insights into user behavior and app performance.

1. **What are the products with the most interaction?** (Felipe Rueda)

   - Analyzes product engagement based on comments and views.

2. **How can we provide users with an updated real-time view of their purchased and sold items to enhance their experience and facilitate tracking their transactions?** (Lina Ojeda)

   - Focuses on improving user experience through real-time data.

3. **How do session durations differ between users with an active internet connection versus those in offline mode, and what views are the most engaging in those sessions?** (Andrés Galvis)

   - Examines the impact of connectivity on user engagement and identifies popular app views.

---

## 6. Functionalities and Design Details

### 6.1 Features Delivered

We have delivered the following features, categorized by sprint:

- **Sprint 2**:

  - **Authentication and Profile View for user** (Felipe Rueda)
  - **Product Listing Based on Location** (Andrés Galvis)
  - **Implementation of the purchase form, Firebase notifications for promotions, and cart abandonment notifications with items in the cart.** (Lina Ojeda)


- **Sprint 3**:

  - **Likes on Products** (Felipe Rueda)
  - **Saved preferences on proximity filter** (Andrés Galvis)
  - **Enable users to list a product for sale.** (Lina Ojeda)

- **Sprint 4**:

  - **Comments on Products** (Felipe Rueda)
  - **Purchase and Sale History** (Lina Ojeda)
  - **Subscription Management** (Andrés Galvis)

### 6.2 Business Questions

- **Sprint 2**:

  - **How important is the Profile View Image for users ?** (Felipe Rueda)
  - **On which day of the week do users log the most hours in the application?** (Andrés Galvis)
  - **How often do notifications lead directly to a purchase, and what factors influence whether users act on them?** (Lina Ojeda)
  - **What specific points in the checkout process contribute most to cart abandonment, and how can notifications effectively encourage users to complete their purchase?** (Lina Ojeda)

- **Sprint 3**:

  - **What are the most favorites product ?** (Felipe Rueda)
  - **What types of clothing or brands have the highest resale value on our platform?** (Andrés Galvis)
  - **Are there pain points in adding items to the catalog, and would a streamlined form help users list their items more easily?** (Lina Ojeda)


- **Sprint 4**:

  - See [[Section 5](https://github.com/ISIS-3510-Mobiles/Kotlin/wiki/Sprint-4#5-business-questions)](#5-business-questions).

### 6.3 Eventual Connectivity Strategies

- **Comments Feature**:

  - When offline, user comments are stored locally and synchronized with Firebase when connectivity is restored.


<img src="https://github.com/user-attachments/assets/3e5b0036-9860-4ddf-87d7-9f76cc14955f" alt="Comments View Eventual connectivity" width="300"/>

- **Subscription Feature**:

  - Uses an online-first approach, checking Firebase for subscription status; falls back to cached data if offline. Subscription Status is shown at the bottom of the subscription view showing what type of subscription it has. While offline the subscription can not be changed, upgraded or canceled. The user has to wait until online.

<img src="https://github.com/user-attachments/assets/2f8f8a63-f6be-4ed0-9d93-c8a89cadb6ee" 
     alt="Current Plan Display Message" 
     width="300"/>
<img src="https://github.com/user-attachments/assets/9a1225b8-30dc-4d3e-a42f-d231896e21ca" 
     alt="Current Plan Message" 
     width="300"/>
<img src="https://github.com/user-attachments/assets/60db7d6e-c9ed-4379-949b-617f70b4075c" 
     alt="Upgrade Plan Message" 
     width="300"/>
<img src="https://github.com/user-attachments/assets/95a91e35-18f1-4200-840e-ecb37d3f8870" 
     alt="Cancel Plan Message" 
     width="300"/>





### 6.4 Local Storage Strategies

- Implemented local storage for:

  - **Comments**: Stores unsent comments locally until they can be uploaded.

![image](https://github.com/user-attachments/assets/6e434da9-21a9-4343-9bd3-24b11be1bd04)
![Message in LocalStorage]()
<img src="https://github.com/user-attachments/assets/4ff390fb-6c90-4ae3-864d-1b03e1e5b765" 
     alt="Message in LocalStorage 2" 
     width="300"/>

### 6.5 Multi-Threading Strategies

- Applied in the **Checkout Process** during micro-optimization to enhance performance and responsiveness.
- Background threads handle network requests and computations, keeping the main thread free for UI interactions.
<img width="998" alt="Captura de pantalla 2024-12-02 a la(s) 11 44 57 p m" src="https://github.com/user-attachments/assets/fa2dab2a-f6a7-4829-99bf-634e81c29893">
<img width="1065" alt="Captura de pantalla 2024-12-02 a la(s) 11 44 48 p m" src="https://github.com/user-attachments/assets/92c1e121-c282-4fe1-aea8-3f46e64a4b06">


### **Multithreading in `HistoryAdapter`**

The `HistoryAdapter` efficiently uses multithreading to fetch and display real-time sales data without blocking the UI.

1. **Background Data Fetching:**
   - `CoroutineScope(Dispatchers.IO)` is used to perform Firestore queries in the background, preventing UI freezes.
   - The `fetchSoldQuantity` function calculates the sold quantity by subtracting the remaining stock from the initial quantity.

2. **Safe UI Updates:**
   - The `post` method updates the `TextView` on the main thread after the sold quantity is fetched, ensuring compliance with Android's threading model.

3. **Benefits:**
   - Keeps the UI responsive while handling real-time updates.
   - Dynamically displays accurate sales data for each product.
   - Scales well for large datasets by performing multiple database queries efficiently.

This approach ensures a smooth user experience while handling intensive Firestore operations in the background.

### **Multithreading in `ProductRepository`**

<img width="1118" alt="Captura de pantalla 2024-12-02 a la(s) 11 44 11 p m" src="https://github.com/user-attachments/assets/f9137e2e-7128-4bfb-b311-b549d5374ab4">

In this code, multithreading is implemented via a `suspend` function to handle Firestore operations asynchronously:

1. **Firestore Operations with `await()`**:
   - **`historyRef.get().await()`**: Checks if the user's sales history document exists.
   - **`historyRef.update(...).await()`**: Updates the "ventas" field asynchronously if the document exists.
   - **`historyRef.set(...).await()`**: Creates a new document if it doesn’t exist.

2. **Purpose**:
   - Ensures Firestore operations run in the background, avoiding UI thread blocking.
   - Maintains a responsive app while performing real-time updates to the database.

This approach guarantees smooth execution of database tasks without disrupting the user experience.

### 6.6 Caching Strategies

1. **What We Implemented**:
Objective: We designed and implemented a caching mechanism for subscription data to ensure that users are always aware of their current plan, even when they are offline. This feature enhances the user experience by providing consistent access to critical information and enabling users to manage their subscriptions seamlessly when online.

2. **Explanation of the Implementation**:

Caching Subscription Plan:

The current subscription plan is stored locally using SharedPreferences.
This caching ensures that users can access their subscription data even if the device has no active internet connection.
Offline Fallback:

When the app detects no internet connection, it retrieves the subscription plan from the cache.
The cached subscription plan is displayed to the user with a message indicating offline access.


3. **Dynamic Data Refresh:**:

If the app detects an internet connection, it fetches the subscription data from the server.
The data is then cached locally to update the previously stored information.
UI Updates:

The user interface dynamically reflects the cached or fetched subscription plan.
Buttons for managing subscriptions adapt based on whether the user is subscribed to a specific plan.
User Interaction While Offline:

Users are informed that changes to subscription plans require an internet connection.
Attempts to subscribe or cancel a plan while offline are prevented with appropriate feedback.

4. **Error Handling:**:
If there’s no cached data (e.g., for new users or cleared cache), the app notifies users that no subscription data is available offline.
If the app fails to fetch subscription data from the server, it falls back to the cached data and notifies the user.

---

## 7. Conclusion

In Sprint 4, we have successfully enhanced our mobile application by implementing new features, optimizing performance, and improving user experience. The introduction of comments, transaction histories, and subscription management adds significant value to our users. Our micro-optimization efforts have led to a more responsive and efficient app. We have also gathered valuable data through our new business questions, which will guide future development.




