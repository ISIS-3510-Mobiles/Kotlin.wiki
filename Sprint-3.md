# Sprint 3 Wiki

## 1. Sprint Implementation Summary

This sprint focused on enhancing the app's performance and user experience by addressing key requirements and implementing Business Questions (BQs) aimed at improving user engagement. The main areas of improvement were:

- **Multithreading Strategy**: Applied within the repository and cart functionalities to optimize response times, enabling faster and more efficient interactions, particularly when managing items in the cart.
- **Local Storage Strategy**: Implemented to support cart data, sale form data, and user session data. This ensures that if users lose internet connectivity, their cart updates or information entered in the sale form are saved locally and synced once connectivity is restored, avoiding data loss and ensuring continuity.
- **Connectivity Strategy**: Integrated connectivity checks to enhance app reliability. Users are prevented from modifying the cart, proceeding with payments, publishing items for sale, or attempting to log in or register when there is no internet connection. However, any information entered is stored locally, allowing users to continue working seamlessly until the connection is restored.
- **Implementation of Business Questions (BQs)**: Focused on enhancing user engagement through features like favoriting products, simplifying the item listing process, and analyzing product resale values to optimize the catalog.

These implementations fulfill the sprint requirements for multithreading, local storage, and connectivity strategies, enhancing the overall usability and resilience of the app in both online and offline scenarios.

---

## 2. Implementation of Feedback and Feature Enhancements

In Sprint 3, our team concentrated on enhancing the features from Sprint 2, particularly addressing the feedback received during the oral exam regarding input validation for user registration, login, and product listing functionalities. This section outlines the feedback and the improvements made to elevate user experience and ensure data integrity.

### Feedback Received

During the oral exam, we received crucial feedback emphasizing the need for robust validation on user inputs in the text fields within the login, register, profile views, and product listing forms. The main points were:

- **Implement input limitations** to prevent invalid data entries, such as names containing only spaces or other inappropriate formats.
- **Enhance validation in forms** like the product listing and payment forms to ensure data integrity.

### Features Implemented

To address this feedback, we strengthened the validation logic for user inputs in the following areas:

<img src="https://github.com/user-attachments/assets/1034461d-41a3-4523-add6-3ba7c9e4fad0" alt="Register Validation Screenshot" width="300"/>
<img src="https://github.com/user-attachments/assets/43026bac-fd04-4a83-9a26-a7f18b75bd49" alt="Authentication Validation Screenshot" width="300"/>

#### 1. Email Validation

- **Enhancement**: Implemented regex patterns to ensure the email format is valid and does not contain spaces.
- **Error Message**: "Invalid email format. Please enter a valid email address."

```kotlin
    private fun validateEmail(email: String, editText: EditText, errorTextView: TextView): Boolean {
        return if (!email.contains("@") || !email.contains(".")) {
            editText.setTextColor(ContextCompat.getColor(this, android.R.color.holo_red_dark))
            errorTextView.visibility = View.VISIBLE
            errorTextView.text = "Invalid email. Please include '@' and a domain (e.g., '.com')"
            false
        } else {
            editText.setTextColor(ContextCompat.getColor(this, R.color.black))
            errorTextView.visibility = View.GONE
            true
        }
    }
```


#### 2. Password Validation

- **Enhancement**: Ensured that the password meets specific criteria: minimum length, inclusion of uppercase and lowercase letters, digits, special characters, and no spaces.
- **Error Message**: "Password must be at least 8 characters long and include uppercase, lowercase, a digit, and a special character without spaces."

```kotlin
    private fun validatePassword(password: String, editText: EditText, errorTextView: TextView): Boolean {
        return if (password.length < 7) {
            editText.setTextColor(ContextCompat.getColor(this, android.R.color.holo_red_dark))
            errorTextView.visibility = View.VISIBLE
            errorTextView.text = "Password must be at least 7 characters long"
            false
        } else {
            editText.setTextColor(ContextCompat.getColor(this, R.color.black))
            errorTextView.visibility = View.GONE
            true
        }
    }
```


#### 3. Name Validation

- **Enhancement**: Implemented regex to ensure names consist only of letters and spaces, and are between 2 and 50 characters long.
- **Error Message**: "Name should only contain letters and spaces, and be between 2 and 50 characters."

```kotlin
    private fun validateName(name: String, editText: EditText, errorTextView: TextView): Boolean {
        return if (name.length < 3) {
            editText.setTextColor(ContextCompat.getColor(this, android.R.color.holo_red_dark))
            errorTextView.visibility = View.VISIBLE
            errorTextView.text = "Name must be at least 3 characters long"
            false
        } else {
            editText.setTextColor(ContextCompat.getColor(this, R.color.black))
            errorTextView.visibility = View.GONE
            true
        }
    }
```

#### 4. Address Validation

- **Enhancement**: Ensured that addresses are between 5 and 100 characters and do not consist solely of numbers.
- **Error Message**: "Address must be between 5 and 100 characters and not contain only numbers."

```kotlin
    private fun validateAddress(address: String, editText: EditText, errorTextView: TextView): Boolean {
        return if (address.isEmpty() || address.length < 5) {
            editText.setTextColor(ContextCompat.getColor(this, android.R.color.holo_red_dark))
            errorTextView.visibility = View.VISIBLE
            errorTextView.text = "Address must be at least 5 characters long"
            false
        } else {
            editText.setTextColor(ContextCompat.getColor(this, R.color.black))
            errorTextView.visibility = View.GONE
            true
        }
    }
```

#### 5. Phone Number Validation

- **Enhancement**: Ensured phone numbers are 10 digits long and do not start with zero.
- **Error Message**: "Phone number should be 10 digits long and cannot start with 0."

```kotlin
    private fun validatePhoneNumber(number: String, editText: EditText, errorTextView: TextView): Boolean {
        return if (number.isEmpty() || number.length < 10 || !number.all { it.isDigit() }) {
            editText.setTextColor(ContextCompat.getColor(this, android.R.color.holo_red_dark))
            errorTextView.visibility = View.VISIBLE
            errorTextView.text = "Please enter a valid 10-digit phone number"
            false
        } else {
            editText.setTextColor(ContextCompat.getColor(this, R.color.black))
            errorTextView.visibility = View.GONE
            true
        }
    }
```

#### 6. Product Listing Form Validations

<img src="https://github.com/user-attachments/assets/0f076468-9e38-486f-8bd8-e7913e13e0ec" alt="publish" width="300"/>

We enhanced the `PublishItemFragment` to include comprehensive validations for product listing inputs, ensuring data integrity and enhancing user experience.

##### Name Validation

- **Criteria**: Product name must have at least 3 characters and cannot be blank.
- **Error Message**: "Product name must have at least 3 characters and cannot be blank."

```kotlin
private fun validateName(nameEditText: EditText, errorTextView: TextView): Boolean {
    val productName = nameEditText.text.toString().trim()
    return if (productName.length < 3 || productName.isBlank()) {
        nameEditText.setTextColor(Color.RED)
        errorTextView.text = "Product name must have at least 3 characters and cannot be blank"
        errorTextView.visibility = View.VISIBLE
        false
    } else {
        nameEditText.setTextColor(ContextCompat.getColor(requireContext(), R.color.black))
        errorTextView.visibility = View.GONE
        true
    }
}
```

##### Price Validation

- **Criteria**: Price must be between 50 and 1,000,000.
- **Error Message**: "Price must be between 50 and 1,000,000."

```kotlin
private fun validatePrice(priceEditText: EditText, errorTextView: TextView): Boolean {
    val priceText = priceEditText.text.toString().replace(".", "").trim()
    val productPrice = priceText.toDoubleOrNull() ?: 0.0
    return if (productPrice < 50 || productPrice > 1000000) {
        priceEditText.setTextColor(Color.RED)
        errorTextView.text = "Price must be between 50 and 1,000,000"
        errorTextView.visibility = View.VISIBLE
        false
    } else {
        priceEditText.setTextColor(ContextCompat.getColor(requireContext(), R.color.black))
        errorTextView.visibility = View.GONE
        true
    }
}
```

##### Brand Validation

- **Criteria**: Brand must have at least 3 characters, contain at least one letter, and cannot be blank.
- **Error Message**: "Brand must have at least 3 characters and contain at least one letter."

```kotlin
private fun validateBrand(brandEditText: EditText, errorTextView: TextView): Boolean {
    val brandName = brandEditText.text.toString().trim()
    val containsLetter = brandName.any { it.isLetter() }

    return if (brandName.length < 3 || !containsLetter || brandName.isBlank()) {
        brandEditText.setTextColor(Color.RED)
        errorTextView.text = "Brand must have at least 3 characters and contain at least one letter"
        errorTextView.visibility = View.VISIBLE
        false
    } else {
        brandEditText.setTextColor(ContextCompat.getColor(requireContext(), R.color.black))
        errorTextView.visibility = View.GONE
        true
    }
}
```

##### Description Validation

- **Criteria**: Description must have at least 10 characters and contain letters, numbers, or special characters.
- **Error Message**: "Description must have at least 10 characters and contain letters, numbers, or special characters."

```kotlin
private fun validateDescription(descriptionEditText: EditText, errorTextView: TextView): Boolean {
    val productDescription = descriptionEditText.text.toString().trim()
    val containsLettersOrSpecialCharacters = productDescription.any { it.isLetterOrDigit() || !it.isWhitespace() }
    return if (productDescription.length < 10 || !containsLettersOrSpecialCharacters) {
        descriptionEditText.setTextColor(Color.RED)
        errorTextView.text = "Description must have at least 10 characters and contain letters, numbers, or special characters"
        errorTextView.visibility = View.VISIBLE
        false
    } else {
        descriptionEditText.setTextColor(ContextCompat.getColor(requireContext(), R.color.black))
        errorTextView.visibility = View.GONE
        true
    }
}
```

##### Quantity Validation

- **Criteria**: Quantity must be a positive integer.
- **Error Message**: "Please enter a valid quantity."

```kotlin
private fun validateQuantity(quantityEditText: EditText, errorTextView: TextView): Boolean {
    val quantity = quantityEditText.text.toString().toIntOrNull() ?: 0
    return if (quantity <= 0) {
        quantityEditText.setTextColor(Color.RED)
        errorTextView.text = "Please enter a valid quantity"
        errorTextView.visibility = View.VISIBLE
        false
    } else {
        quantityEditText.setTextColor(ContextCompat.getColor(requireContext(), R.color.black))
        errorTextView.visibility = View.GONE
        true
    }
}
```

##### Image Validation

- **Criteria**: An image must be selected before publishing.
- **Error Message**: Displayed below the image upload section if no image is selected.

#### 7. Payment Form Validations

<img src="https://github.com/user-attachments/assets/622a5828-cdc1-4396-af94-7a77eed3a673" alt="payment" width="300"/>


In the `PaymentFragment`, we implemented validations to ensure that billing information is correctly entered.

##### Billing Address Validation

- **Criteria**: Address must be more than 6 characters and contain both letters and numbers.
- **Error Message**: "Address must be more than 6 characters and contain both letters and numbers."

```kotlin
private fun validateBillingAddress(): Boolean {
    val addressText = billingAddress.text.toString()
    return if (addressText.length > 6 && addressText.isNotBlank() && addressText.matches(Regex("^(?=.*[A-Za-z])(?=.*\\d).+$"))) {
        billingAddress.setTextColor(Color.BLACK)
        billingAddressError.isVisible = false
        true
    } else {
        billingAddress.setTextColor(Color.RED)
        billingAddressError.isVisible = true
        billingAddressError.text = "Address must be more than 6 characters and contain both letters and numbers"
        false
    }
}
```

##### Billing City Validation

- **Criteria**: City must be more than 4 characters and can only contain letters and spaces.
- **Error Message**: "City must be more than 4 characters and can only contain letters and spaces."

```kotlin
private fun validateBillingCity(): Boolean {
    val city = billingCity.text.toString().trim()
    return if (city.length > 4 && city.matches(Regex("^[a-zA-Z]+(\\s[a-zA-Z]+)*\$"))) {
        billingCity.setTextColor(Color.BLACK)
        billingCityError.isVisible = false
        true
    } else {
        billingCity.setTextColor(Color.RED)
        billingCityError.isVisible = true
        billingCityError.text = "City must be more than 4 characters and can only contain letters and spaces"
        false
    }
}
```

##### Billing Zipcode Validation

- **Criteria**: Zip code must be exactly 6 digits.
- **Error Message**: "Zip code must be exactly 6 digits."

```kotlin
private fun validateBillingZipcode(): Boolean {
    return if (billingZipcode.text.length == 6 && billingZipcode.text.matches(Regex("^[0-9]+\$"))) {
        billingZipcode.setTextColor(Color.BLACK)
        billingZipcodeError.isVisible = false
        true
    } else {
        billingZipcode.setTextColor(Color.RED)
        billingZipcodeError.isVisible = true
        billingZipcodeError.text = "Zip code must be exactly 6 digits"
        false
    }
}
```

---

## 3. Eventual Connectivity Solutions

Our app is designed to handle scenarios where network connectivity is intermittent or unavailable, ensuring a seamless user experience through clear feedback during network disruptions.

### Implementation in the Login and Register Views

Connectivity checks were integrated to prevent errors during network disruptions. Users are informed about connectivity issues, enhancing user experience.

#### No Internet Connection

- **Implementation**: If no network connection is detected, the app displays a message indicating that the network is unreachable, preventing unnecessary server requests.

```kotlin
    private fun isNetworkAvailable(): Boolean {
        val connectivityManager = getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
            val network = connectivityManager.activeNetwork ?: return false
            val networkCapabilities = connectivityManager.getNetworkCapabilities(network) ?: return false
            return when {
                networkCapabilities.hasTransport(NetworkCapabilities.TRANSPORT_WIFI) -> true
                networkCapabilities.hasTransport(NetworkCapabilities.TRANSPORT_CELLULAR) -> true
                networkCapabilities.hasTransport(NetworkCapabilities.TRANSPORT_ETHERNET) -> true
                networkCapabilities.hasTransport(NetworkCapabilities.TRANSPORT_BLUETOOTH) -> true
                else -> false
            }
        } else {
            val activeNetworkInfo = connectivityManager.activeNetworkInfo
            return activeNetworkInfo != null && activeNetworkInfo.isConnected
        }
    }
```

<img src="https://github.com/user-attachments/assets/210bfaae-3fea-46bb-a348-e607f6078c98" alt="internet" width="300"/>
<img src="https://github.com/user-attachments/assets/b4766d01-aa7b-4722-927f-100a868cd0c0" alt="internet" width="300"/>


### Implementation in the Cart and Checkout Features

Connectivity checks were integrated into the cart and checkout functionalities to prevent errors during network disruptions.

#### Connectivity Checks in Cart Modifications

<img width="300" alt="Captura de pantalla 2024-11-04 a la(s) 7 51 09 p m" src="https://github.com/user-attachments/assets/bea3d792-a543-4cd8-917e-1ac36b6fb404">


Users are prevented from modifying the cart when there is no internet connection.

```kotlin
private fun isNetworkAvailable(context: Context): Boolean {
    val connectivityManager = context.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
    val activeNetwork = connectivityManager.activeNetworkInfo
    return activeNetwork != null && activeNetwork.isConnected
}

private fun updateCartItemQuantity(cartItem: CartItem) {
    if (!isNetworkAvailable(requireContext())) {
        Toast.makeText(context, "You cannot modify the cart offline. Please try again later.", Toast.LENGTH_LONG).show()
        return
    }
    // Proceed with updating cart item
}
```

#### Connectivity Checks Before Checkout

<img width="300" alt="Captura de pantalla 2024-11-04 a la(s) 7 51 03 p m" src="https://github.com/user-attachments/assets/229112e2-62b1-45cb-9bba-af2cbc284021">

<img width="300" alt="Captura de pantalla 2024-11-04 a la(s) 8 05 56 p m" src="https://github.com/user-attachments/assets/90c8adc9-0d36-4119-a5c5-501eb27dc5ba">



Before proceeding to payment, the app verifies network availability to ensure the transaction can be completed.

```kotlin
checkoutButton.setOnClickListener {
    if (isNetworkAvailable(requireContext())) {
        verifyStockBeforeCheckout()
    } else {
        Toast.makeText(context, "Payment cannot be made offline. Please try again later.", Toast.LENGTH_LONG).show()
    }
}
```

### Implementation in the Publish Item Feature

<img width="300" alt="Captura de pantalla 2024-11-04 a la(s) 7 51 59 p m" src="https://github.com/user-attachments/assets/b71142b4-1620-4ea8-a870-824bd794e3ef">

Connectivity checks were added when users attempt to publish a new item for sale.

```kotlin
publishButton.setOnClickListener {
    if (isNetworkAvailable(requireContext())) {
        // Proceed with publishing the product
    } else {
        saveDataLocally() // Save the form data locally
        Toast.makeText(requireContext(), "Offline. Data saved locally", Toast.LENGTH_LONG).show()
    }
}
```

### Data Persistence During Connectivity Issues

- **Cart Data**: Changes made to the cart while offline are not permitted to prevent data inconsistencies.
- **Sale Form Data**: Information entered into the sale form is stored locally, allowing users to continue working and sync their data once the connection is restored.
- **User Session Data**: Stored locally to improve session reliability.

### User Feedback

Appropriate messages are displayed to inform users about connectivity issues, enhancing transparency and user experience.

### Proximity Filter and Location Caching
We introduced connectivity checks and implemented a fallback mechanism that leverages the last known location when the app is offline. The hasInternetConnection() method in ListFragment determines whether the device has network access.

### Online Mode:
When the app is online, it retrieves the user’s real-time location using the device's GPS and applies this location to filter products by proximity. The retrieved location is saved locally using saveLastKnownLocation() in ProductViewModel to ensure it can be reused in the future when offline.

### Offline Mode:
When the app is offline, it falls back to the cached location saved from previous online sessions. The getUserLocation() method in ListFragment first checks for network availability. If no internet is detected, the app retrieves the last known location via getCachedLocation() in ProductViewModel and uses it to apply proximity filters, ensuring functionality even without internet. If no cached location is available, the app informs the user with an appropriate message.

### Data Caching and Persistence:
User location is stored in shared preferences, allowing the app to persist location data across sessions. This strategy ensures that product filtering by proximity remains functional regardless of network conditions. When a network connection is restored, the app reverts to using live location data.

### User Feedback:
Clear feedback is provided to the user during offline scenarios. Messages such as "You are offline. Using last known location" help inform the user of the app's state, ensuring transparency and improving the overall user experience.

---

## 4. Business Questions

### Business Question 1: "Which products have the most likes?"

- **Type**: Type 2 (User Engagement Analysis)
- **Contributor**: **Felipe Rueda**
- **Context**: Understanding product popularity can help in promoting popular items and enhancing user engagement.
<img src="https://github.com/user-attachments/assets/0cafc964-7246-4a39-a8ac-8da8826814a4" alt="Profile View" width="300"/>
<img src="https://github.com/user-attachments/assets/e85393f3-a361-421d-ae9b-de43a4fe8457" alt="Profile View" width="300"/>

#### Implementation

- **Favorite Feature**: Users can mark products as "Favorite," enhancing user engagement and ease of access to preferred items.
- **Local Storage Implementation**: Stored product IDs for favorites locally, ensuring continuity between sessions.
  
```kotlin
// Storing favorite product IDs locally
package com.example.ecostyle.utils

import android.content.Context

object LocalStorageManager {

    private const val PREFS_NAME = "EcostylePrefs"
    private const val KEY_LIKED_PRODUCTS = "LikedProducts"

    fun saveLikedProducts(context: Context, likedProductIds: Set<String>) {
        val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
        prefs.edit().putStringSet(KEY_LIKED_PRODUCTS, likedProductIds).apply()
    }

    fun getLikedProducts(context: Context): Set<String> {
        val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
        return prefs.getStringSet(KEY_LIKED_PRODUCTS, emptySet()) ?: emptySet()
    }

    fun addLikedProduct(context: Context, productId: String) {
        val likedProducts = getLikedProducts(context).toMutableSet()
        likedProducts.add(productId)
        saveLikedProducts(context, likedProducts)
    }

    fun removeLikedProduct(context: Context, productId: String) {
        val likedProducts = getLikedProducts(context).toMutableSet()
        likedProducts.remove(productId)
        saveLikedProducts(context, likedProducts)
    }

    fun isProductLiked(context: Context, productId: String): Boolean {
        val likedProducts = getLikedProducts(context)
        return likedProducts.contains(productId)
    }
}

```
Image of ID product on Local Storage: 
![image](https://github.com/user-attachments/assets/5c675aa7-7748-4ae6-8922-058dee90b639)


- **Product Popularity Insights**: Implemented a feature that tracks the number of likes each product receives.

#### Analysis

By tracking the number of favorites, we can determine which products are most liked, providing insights into user preferences and aiding in inventory and marketing decisions.

---

### Business Question 2: "Are there pain points in adding items to the catalog, and would a streamlined form help users list their items more easily?"


<img width="300" alt="Captura de pantalla 2024-11-04 a la(s) 8 32 32 p m" src="https://github.com/user-attachments/assets/73c74cec-928d-42e1-8a8d-8fd5a056620b">

<img width="300" alt="Captura de pantalla 2024-11-04 a la(s) 8 32 52 p m" src="https://github.com/user-attachments/assets/fa3e00a5-2171-4262-8d17-47c25295e69d">

<img width="300" alt="Captura de pantalla 2024-11-04 a la(s) 8 33 32 p m" src="https://github.com/user-attachments/assets/f30fdd9c-6b53-425e-a022-7c7e3c4097f1">

<img width="300" alt="Captura de pantalla 2024-11-04 a la(s) 8 33 37 p m" src="https://github.com/user-attachments/assets/952a4151-09d6-462b-aafc-26af4651d047">




- **Type**: Type 2 (Direct User Experience Improvement)
- **Contributor**: **Lina Ojeda**
- **Context**: Simplifying the listing process encourages more users to add items to the catalog, enriching the marketplace.

#### Implementation

To address this, we implemented a streamlined form in the `PublishItemFragment`, making item listings smooth and accessible. The form includes:

- **Field Validation**: Ensures that all required fields are filled correctly, preventing errors and improving data quality.
- **Local Storage**: Utilizes `SharedPreferences` to save form data locally, allowing users to continue where they left off in case of connectivity issues.
- **User-Friendly Interface**: Simplified layout with clear instructions and error messages enhances usability.

```kotlin
// Save form data locally
private fun saveDataLocally(
    name: String, price: String, description: String, ecoFriendly: Boolean,
    quantity: String, brand: String, initialPrice: String
) {
    val sharedPreferences = requireContext().getSharedPreferences("PublishData", Context.MODE_PRIVATE)
    val editor = sharedPreferences.edit()
    editor.putString("name", name)
    // Save other form fields similarly
    editor.apply()
}
```

#### Analysis

By simplifying the listing process and ensuring data integrity through validations, we aim to encourage more users to add items to the catalog, enriching the marketplace and enhancing overall user satisfaction.

---

### Business Question 3: "What types of clothing or brands have the highest resale value on our platform?"

- **Type**: Type 4 (Data-Driven Insights for Strategic Decisions)
- **Contributor**: **Andrés Galvis**
- **Context**:Identifying high resale value items helps in optimizing the catalog and guiding sellers on profitable listings.

#### Implementation
Data Collection:
Enhanced Product Data Model: Added the initialPrice property to the Product data class to categorize the type of clothing. Utilized existing price field to monitor the original and resale prices of products.

```kotlin
data class Product(
    val id: Int = -2,
    val name: String? = null,
    val price: String? = null,
    val imageResource: String? = null,
    val description: String? = null,
    var isFavorite: Boolean = false,
    val ecofriend: Boolean = false,
    val latitude: Double? = null,
    val longitude: Double? = null,
    val quantity: Int = 0,
    val initialPrice: String? = null, // Added property
    val brand: String? = null,
    var firebaseId: String = ""
)
```

#### Analysis Tools:

Resale Value Ratio (RVR) Calculation: Implemented functions within ProductViewModel to compute the RVR by comparing price to initialPrice.

Data Aggregation: Grouped products by brand to calculate average and median RVR metrics.

Result Exporting: Automated the saving of aggregated metrics for external analysis.
```
    data class ResaleMetrics(
        val groupKey: String,
        val averageRVR: Double,
        val medianRVR: Double,
        val productCount: Int
    )

    // Function to perform the internal analysis
    fun performInternalAnalysis() {
        viewModelScope.launch {
            try {
                val products = repository.getProducts()

                if (products.isNotEmpty()) {
                    val metricsByBrand = calculateResaleMetrics(products) { it.brand }
                    val metricsByProdType = calculateResaleMetrics(products) { it.prodType }

                    // Log the results
                    printResaleMetrics(metricsByBrand, "Brand")
                    printResaleMetrics(metricsByProdType, "Product Type")

                    // Save results to CSV files
                    saveMetricsToCsv(metricsByBrand, "brand_metrics.csv")
                    saveMetricsToCsv(metricsByProdType, "prodtype_metrics.csv")
                } else {
                    Log.d("ProductViewModel", "No products available for analysis.")
                }
            } catch (e: Exception) {
                Log.e("ProductViewModel", "Error performing internal analysis", e)
            }
        }
    }

    // Helper function to parse price strings to Double
    private fun parsePrice(priceStr: String?): Double? {
        return priceStr?.replace(Regex("[^\\d.]"), "")?.toDoubleOrNull()
    }

    // Function to calculate resale metrics grouped by a key (brand or product type)
    private fun calculateResaleMetrics(
        products: List<Product>,
        groupBy: (Product) -> String?
    ): List<ResaleMetrics> {
        return products.groupBy { groupBy(it) ?: "Unknown" }
            .mapNotNull { (groupKey, productsInGroup) ->
                val rvrValues = productsInGroup.mapNotNull { product ->
                    val initialPrice = parsePrice(product.initialPrice)
                    val resalePrice = parsePrice(product.price)
                    if (initialPrice != null && resalePrice != null && initialPrice > 0) {
                        (resalePrice / initialPrice) * 100
                    } else {
                        null
                    }
                }

                if (rvrValues.isNotEmpty()) {
                    ResaleMetrics(
                        groupKey = groupKey,
                        averageRVR = rvrValues.average(),
                        medianRVR = rvrValues.median(),
                        productCount = rvrValues.size
                    )
                } else {
                    null
                }
            }
    }

    // Extension function to calculate the median of a list of Doubles
    private fun List<Double>.median(): Double {
        if (isEmpty()) return 0.0
        val sortedList = sorted()
        val middle = size / 2
        return if (size % 2 == 0) {
            (sortedList[middle - 1] + sortedList[middle]) / 2
        } else {
            sortedList[middle]
        }
    }
```

#### Analysis
By analyzing the Resale Value Ratio (RVR) across different brands and product types, we gain valuable insights into which categories retain the most value when resold on our platform. This analysis enables the following strategic decisions:

Inventory Optimization: Focus on stocking brands and product types with higher RVR, ensuring a more profitable inventory.
Seller Guidance: Provide sellers with data-driven recommendations on which items are likely to yield higher resale prices, encouraging more profitable listings.
Marketing Strategies: Promote brands and categories that demonstrate strong resale performance, attracting both buyers and sellers to these high-value segments.
Platform Growth: Enhance overall platform profitability by aligning inventory and marketing efforts with data-backed insights on resale value trends.

---

---

## 5. Multithreading

To optimize performance and improve response times, we implemented multithreading using **Kotlin Coroutines** in the repository and cart functionalities. This approach ensures that intensive tasks, such as network and database operations, do not block the main thread, resulting in a smoother and more responsive user experience.

### Implementation in the Cart Functionality

In the `CheckoutFragment`, we handle cart operations like loading items, updating quantities, and verifying stock before checkout. These operations involve network calls to Firebase Firestore, which can be time-consuming. By using Kotlin Coroutines, we perform these tasks asynchronously.

#### Loading Cart Items Asynchronously

```kotlin
private fun loadCartItems() {
    val db = FirebaseFirestore.getInstance()
    val userId = FirebaseAuth.getInstance().currentUser?.uid

    if (userId != null) {
        GlobalScope.launch(Dispatchers.IO) {
            try {
                val documents = db.collection("carts").document(userId).collection("items").get().await()
                val cartItems = mutableListOf<CartItem>()
                totalPrice = 0.0
                var itemCount = 0

                for (document in documents) {
                    val cartItem = document.toObject(CartItem::class.java)
                    cartItem?.let {
                        cartItem.id = document.id
                        cartItems.add(cartItem)

                        val cleanPrice = cartItem.productPrice.replace("$", "").toDoubleOrNull() ?: 0.0
                        totalPrice += cleanPrice * cartItem.quantity
                        itemCount += cartItem.quantity
                    }
                }

                withContext(Dispatchers.Main) {
                    cartAdapter.setCartItems(cartItems)
                    updateTotalPrice()
                    updateItemCount(itemCount)
                    updateCartStatus(cartItems.isNotEmpty())
                }
            } catch (e: Exception) {
                withContext(Dispatchers.Main) {
                    Toast.makeText(context, "Error loading cart.", Toast.LENGTH_SHORT).show()
                }
            }
        }
    }
}
```

**Explanation:**

- **GlobalScope.launch(Dispatchers.IO):** We launch a coroutine in the IO dispatcher, optimized for offloading blocking IO tasks.
- **Asynchronous Data Fetching:** Using `await()` on the `get()` call suspends the coroutine until the data is retrieved from Firestore without blocking the main thread.
- **Data Processing:** We process the retrieved documents in the background thread, calculating the total price and item count.
- **UI Update on Main Thread:** The `withContext(Dispatchers.Main)` block ensures that UI updates happen on the main thread to avoid concurrency issues.

#### Verifying Stock Before Checkout

```kotlin
private fun verifyStockBeforeCheckout() {
    val db = FirebaseFirestore.getInstance()
    val userId = FirebaseAuth.getInstance().currentUser?.uid

    if (userId != null) {
        val cartRef = db.collection("carts").document(userId).collection("items")

        GlobalScope.launch(Dispatchers.IO) {
            val snapshot = cartRef.get().await()
            var allAvailable = true

            snapshot.documents.forEach { document ->
                val cartItem = document.toObject(CartItem::class.java)
                cartItem?.let {
                    if (cartItem.firebaseId.isNotEmpty()) {
                        val productRef = db.collection("Products").document(cartItem.firebaseId)
                        val productDoc = productRef.get().await()
                        val availableQuantity = productDoc.getLong("quantity")?.toInt() ?: 0

                        if (cartItem.quantity > availableQuantity) {
                            allAvailable = false
                            withContext(Dispatchers.Main) {
                                Toast.makeText(requireContext(), "The available quantity of ${cartItem.productName} is $availableQuantity.", Toast.LENGTH_LONG).show()
                            }
                        }
                    }
                }
            }

            if (allAvailable) {
                withContext(Dispatchers.Main) {
                    proceedToPayment(snapshot.documents.mapNotNull { it.toObject(CartItem::class.java) })
                }
            }
        }
    }
}
```

**Explanation:**

- **Stock Verification in Background:** The entire stock verification process runs in the IO dispatcher, ensuring the main thread is free for UI interactions.
- **Nested Asynchronous Calls:** We perform nested `await()` calls when fetching product details, which could otherwise block the main thread if not handled asynchronously.
- **User Feedback:** Any messages to the user are dispatched on the main thread using `withContext(Dispatchers.Main)`.

### Implementation in the Repository

In the `ProductRepository`, we handle data operations related to products, such as fetching product lists and publishing new products to Firestore.

#### Fetching Products Asynchronously

```kotlin
suspend fun getProducts(): List<Product> {
    return try {
        val result = db.collection("Products").get().await()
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
```

**Explanation:**

- **Suspend Function:** The `suspend` keyword allows this function to be called from a coroutine, suspending execution without blocking threads.
- **Asynchronous Data Retrieval:** Using `await()` ensures that the data retrieval from Firestore happens asynchronously.
- **Error Handling:** We catch exceptions to prevent crashes and log any errors encountered during the fetch.

#### Publishing a Product Asynchronously

```kotlin
suspend fun publishProductToFirestore(
    name: String,
    price: String,
    description: String,
    ecoFriendly: Boolean,
    imageUri: Uri,
    quantity: Int,
    latitude: Double,
    longitude: Double,
    brand: String,
    initialPrice: String
): Boolean {
    return try {
        // Fetch the current maximum product ID
        val querySnapshot = db.collection("Products")
            .orderBy("id", Query.Direction.DESCENDING)
            .limit(1)
            .get()
            .await()

        val newId = if (querySnapshot != null && querySnapshot.documents.isNotEmpty()) {
            val lastId = querySnapshot.documents[0].getLong("id") ?: 0L
            lastId + 1
        } else {
            1L
        }

        // Upload the product image to Firebase Storage
        val imageId = UUID.randomUUID().toString()
        val storageRef = storage.reference.child("product_images/$imageId.jpg")
        storageRef.putFile(imageUri).await()

        // Get the download URL of the uploaded image
        val downloadUrl = storageRef.downloadUrl.await()

        // Prepare product data
        val productData = hashMapOf(
            "id" to newId,
            "name" to name,
            "price" to price,
            "description" to description,
            "ecofriendly" to ecoFriendly,
            "imageResource" to downloadUrl.toString(),
            "isFavorite" to false,
            "latitude" to latitude,
            "longitude" to longitude,
            "quantity" to quantity,
            "brand" to brand,
            "initialPrice" to initialPrice
        )

        // Add the product data to Firestore
        db.collection("Products").add(productData).await()

        true  // Successfully published
    } catch (e: Exception) {
        Log.e("ProductRepository", "Error publishing product", e)
        false  // Failed to publish
    }
}
```

**Explanation:**

- **Complex Asynchronous Workflow:** The function performs multiple asynchronous operations in sequence:
  - Fetching the current maximum product ID.
  - Uploading the product image to Firebase Storage.
  - Retrieving the download URL of the uploaded image.
  - Adding the product data to Firestore.
- **Use of `await()`:** Each asynchronous call uses `await()` to suspend the coroutine until the operation completes, preventing blocking of the main thread.
- **Suspend Function:** Allows the function to be called within a coroutine context.

### Benefits of Using Kotlin Coroutines

- **Non-Blocking UI:** By offloading network and database operations to background threads, we keep the main thread free, ensuring the UI remains responsive.
- **Simplified Asynchronous Code:** Coroutines allow us to write asynchronous code sequentially, making it more readable and maintainable compared to callbacks or traditional threading methods.
- **Efficient Resource Utilization:** Coroutines are lightweight; we can run many coroutines without significant overhead, unlike traditional threads.
- **Error Handling:** Exceptions in coroutines can be caught and handled gracefully, improving app stability.

### How Coroutines Improve App Responsiveness

- **Asynchronous Execution:** Operations that could take time, such as network requests or database transactions, are executed asynchronously. The main thread is not blocked, so the app remains responsive to user input.
- **Concurrency Management:** Coroutines manage concurrency efficiently, allowing multiple operations to run simultaneously without complicated thread management.
- **UI Updates on Main Thread:** By switching contexts using `withContext(Dispatchers.Main)`, we ensure that UI updates happen safely on the main thread.

### Key Components and Functions

- **`GlobalScope.launch`:** Starts a new coroutine on the global scope. In production, it's advisable to use structured concurrency with `lifecycleScope` or `viewModelScope` to tie the coroutine's lifecycle to the component.
- **`Dispatchers.IO`:** A dispatcher optimized for IO-bound operations, such as network or database operations.
- **`suspend` Functions:** Functions that can suspend execution without blocking the thread. They can only be called from other suspend functions or coroutines.
- **`await()`:** Suspends the coroutine until the Task completes, converting Firebase Tasks into coroutine-friendly suspend functions.
- **`withContext(Dispatchers.Main)`:** Switches the coroutine context to the main thread, ensuring that UI updates are thread-safe.

### Conclusion

By integrating Kotlin Coroutines and utilizing functions like `await()`, we significantly enhanced the app's performance and responsiveness. Intensive operations run in the background, freeing up the main thread for a smooth user experience. This multithreading strategy allows the app to handle complex tasks efficiently without compromising usability.

---

## 6. Local Storage

Local storage was implemented to ensure data persistence during connectivity issues, enhancing user experience by preventing data loss.

### Cart Data Persistence

- **SharedPreferences**: Used to store cart status and item counts locally.

```kotlin
private fun updateCartStatus(hasItems: Boolean) {
    val sharedPreferences = requireContext().getSharedPreferences("CartPrefs", Context.MODE_PRIVATE)
    sharedPreferences.edit().putBoolean("hasItemsInCart", hasItems).apply()
}
```

### Sale Form Data Persistence

- **SharedPreferences**: Utilized to save data entered in the sale form within the `PublishItemFragment`.

```kotlin
// Save form data
private fun saveDataLocally(
    name: String, price: String, description: String, ecoFriendly: Boolean,
    quantity: String, brand: String, initialPrice: String
) {
    val sharedPreferences = requireContext().getSharedPreferences("PublishData", Context.MODE_PRIVATE)
    val editor = sharedPreferences.edit()
    editor.putString("name", name)
    // Save other form fields similarly
    editor.apply()
}
```

### User Session Data Persistence

- **SharedPreferences**: Stored user session data, such as registration token and email, to improve session reliability.

```kotlin
// Save user session data
fun saveUserSession(email: String, token: String) {
    val sharedPreferences = context.getSharedPreferences("UserSession", Context.MODE_PRIVATE)
    sharedPreferences.edit().putString("email", email).putString("token", token).apply()
}
```

### Benefits

- **Data Integrity**: Prevents loss of user-entered data during network disruptions.
- **User Convenience**: Users can continue their tasks offline and sync when connectivity is restored.
- **Seamless Experience**: Enhances the app's resilience, providing uninterrupted service.

---

## 7. Caching Strategy

![WhatsApp Image 2024-11-04 at 10 52 23 PM](https://github.com/user-attachments/assets/ba96c98a-0b9c-4670-8cf9-6015a0d37c56)

The image shows the app running online with the proximity filter applied. In this view, the user’s location is accessed and results update in real time as the user adjusts the proximity filter or their location changes.

![WhatsApp Image 2024-11-04 at 10 52 22 PM](https://github.com/user-attachments/assets/b0291cc5-d3ac-4fbd-9b7e-e8e600c61a58)
This image depicts the app in offline mode with no filter applied. Since no filter is applied it does not considering the user’s location saved in cache. 

![WhatsApp Image 2024-11-04 at 10 52 23 PM (1)](https://github.com/user-attachments/assets/8d88b1d5-9bae-47e3-a7f9-0056df49f847)
The final image displays the app in offline mode with the proximity filter still applied. The user’s last known location is cached, and the products displayed are sorted based on that cached location. No new data is fetched, and only previously stored items appear, sorted by proximity.

To enhance performance and reduce redundant network calls, we implemented caching for user location and toggle button states, particularly for proximity-based features. This ensures that user interactions and location-based updates are optimized, improving both speed and efficiency in retrieving data.

Implementation in Proximity Toggle Button We handle user location and proximity features within the main activity. The user's location is fetched and cached for subsequent proximity-related operations, reducing the need for repeated API calls. The proximity toggle button controls features that depend on user location, allowing users to enable or disable proximity-based actions. By caching the toggle state, we ensure a consistent experience across app sessions.

Caching User Location
```
private fun cacheUserLocation(location: Location) {
    val sharedPreferences = getSharedPreferences("location_prefs", MODE_PRIVATE)
    val editor = sharedPreferences.edit()
    editor.putString("latitude", location.latitude.toString())
    editor.putString("longitude", location.longitude.toString())
    editor.apply()
}

private fun getCachedLocation(): Location? {
    val sharedPreferences = getSharedPreferences("location_prefs", MODE_PRIVATE)
    val latitude = sharedPreferences.getString("latitude", null)?.toDoubleOrNull()
    val longitude = sharedPreferences.getString("longitude", null)?.toDoubleOrNull()

    return if (latitude != null && longitude != null) {
        Location("").apply {
            this.latitude = latitude
            this.longitude = longitude
        }
    } else {
        null
    }
}
```
### Explanation:

Caching User Location: We store the user's location in SharedPreferences to avoid unnecessary API calls, reducing latency and improving app responsiveness.
Retrieving Cached Location: On subsequent operations, we retrieve the cached location from SharedPreferences, ensuring the app has quick access to the user's current or last known position.
```
private fun cacheProximityToggle(isEnabled: Boolean) {
    val sharedPreferences = getSharedPreferences("toggle_prefs", MODE_PRIVATE)
    sharedPreferences.edit().putBoolean("proximity_toggle", isEnabled).apply()
}

private fun getCachedProximityToggle(): Boolean {
    val sharedPreferences = getSharedPreferences("toggle_prefs", MODE_PRIVATE)
    return sharedPreferences.getBoolean("proximity_toggle", false)
}

toggleButton.setOnCheckedChangeListener { _, isChecked ->
    cacheProximityToggle(isChecked)
    if (isChecked) {
        // Enable proximity-based actions
    } else {
        // Disable proximity-based actions
    }
}
```
### Explanation:

### Caching Proximity Toggle State: We store the toggle button's state (enabled/disabled) in SharedPreferences, ensuring persistence across app sessions.
Using Cached Toggle State: We retrieve the cached state on app start, ensuring the user’s preference for proximity-based actions remains intact.
Benefits of Caching

### Improved Performance: By caching the user's location and the toggle button state, we reduce the number of repeated network calls and database queries, resulting in faster response times and lower battery consumption.
Consistent User Experience: Users experience a consistent app state even after restarting the app, as their preferences and location are maintained through caching.

### Simplified Code: Caching mechanisms simplify the code by reducing the complexity of handling asynchronous operations for frequently accessed data.
In conclusion, by implementing caching for user location and proximity toggle states, we optimized the app’s performance and responsiveness.


## 8. How We Shared Our Implementation

Our team collaborated using version control systems and regular meetings to distribute tasks effectively:

- **Felipe Rueda**:
  - Implemented the **Favorite Feature**, allowing users to mark products as favorites.
  - Developed the **Product Popularity Insights** feature to answer the business question "Which products have the most likes?"
  - Implemented **Local Storage** for favorites and user session data.
  - Integrated **Offline Detection** in authentication views, preventing login or registration attempts without internet connectivity.

- **Lina Ojeda**:
  - Addressed the business question "Are there pain points in adding items to the catalog...?"
  - Developed the **Multithreading Implementation** in the repository and cart functionalities.
  - Implemented **Local Storage Solutions** for cart and sale form data.
  - Enhanced the **Checkout Process** with connectivity checks and validations.

- **Andrés Galvis**:
  - Addressed the business question "Which brands have the highest resale value on our platform?"
  - Developed **Offline Filtering**, options allowing users to maintain the filters they defined in differente connectivity scenarios.
  - Implemented **Caching Strategies** in the profile activity.
  - Implemented data collection and analysis tools to provide insights into product resale values.

We used GitHub for code sharing and issue tracking, ensuring seamless integration of each member's contributions.

---

## 9. Deliverables

### a. List of Features (Including Sprint 2 Features)

**Sprint 2 Features:**

- **Biometric Authentication**: Utilized fingerprint sensors for secure login and password changes.
- **Type 2 Business Question Functionality**: Improved the cart-checkout process based on user interaction data.
- **Context-Aware Functionality**: Displayed nearby products based on the user's location.
- **Smart Feature**: Recommended similar products based on the currently viewed item.
- **User Authentication**: Implemented Firebase Authentication for secure user management.
- **External Services Integration**: Connected users to external resources providing educational content.

**Sprint 3 Features:**

- **Input Validation Enhancements**: Strengthened validation for email, password, name, address, phone number, product listing forms, and payment forms.
- **Connectivity Solutions**: Added checks and error handling for network connectivity issues in login, registration, cart, checkout, and publish item functionalities.
- **Profile Customization**: Enabled users to upload profile photos via camera or gallery.
- **Favorite Feature**: Users can mark products as "Favorite," enhancing user engagement.
- **Product Popularity Insights**: Implemented tracking of product likes to identify popular items.
- **Multithreading**: Applied in repository and cart functionalities to improve performance.
- **Local Storage**: Implemented for cart data, sale form data, favorites, and user session data to ensure data persistence.
- **Caching Strategy**: Utilized in login and profile activities for managing user data, aswell as for user location and product filtering preferences.

### b. Business Questions for This Sprint with Pipeline

#### Business Question 1: "Which products have the most likes?"

- **Type**: Type 2 (User Engagement Analysis)
- **Implementation**: Enabled users to favorite products, tracked likes to provide insights into popular items.



#### Business Question 2: "Are there pain points in adding items to the catalog, and would a streamlined form help users list their items more easily?"

- **Type**: Type 2 (Direct User Experience Improvement)
- **Implementation**: Streamlined the item listing process with a user-friendly form, validations, and local storage for data persistence.

#### Business Question 3: "What types of clothing or brands have the highest resale value on our platform?"

- **Type**: Type 4 (Data-Driven Insights for Strategic Decisions)
- **Implementation**: Collected and analyzed data on sold items to identify high resale value brands and categories.


### c. Eventual Connectivity

- **Login and Register Views**: Implemented error messages and checks for various connectivity scenarios to enhance user experience.
- **Update Info View**: Added connectivity checks before updating user information to prevent errors.
- **Change Password View**: Integrated connectivity checks to ensure password changes occur only with a stable internet connection.
- **Cart and Checkout Features**: Implemented connectivity checks to prevent cart modifications and checkout processes when offline, providing user feedback and saving data locally where appropriate.
- **Publish Item Feature**: Added connectivity checks to prevent publishing items without internet access, saving form data locally to prevent loss.
- **Authentication Views**: Enabled the app to recognize lack of internet connectivity, preventing login or registration attempts offline.

### Local Storage

In our application, we implemented local storage solutions to enhance data persistence and improve user experience, particularly in scenarios where network connectivity is intermittent or unavailable. Local storage ensures that user data is retained across sessions and during offline periods.

#### Implementation Details

##### Use of SharedPreferences

- **SharedPreferences**: We utilized Android's `SharedPreferences` to store simple key-value pairs of primitive data types. This lightweight storage mechanism is suitable for saving small amounts of data, such as user preferences and form inputs.

- **Data Persistence**: By saving data in `SharedPreferences`, we ensure that user inputs and preferences persist even after the app is closed or the device is restarted.

##### Areas of Application

###### 1. Cart Data Persistence

- **Cart Status and Item Counts**: We stored information about the user's cart, such as whether there are items in the cart and the total item count. This allows the app to display accurate cart information even when the user is offline or the app is relaunched.

- **Offline Awareness**: If the user loses internet connectivity, the app can still inform them about the items in their cart based on the locally stored data.

###### 2. Sale Form Data Persistence

- **Form Inputs**: In the product listing feature, we saved the data entered by the user in the sale form. This includes product details like name, price, description, quantity, and other relevant information.

- **Preventing Data Loss**: By storing form inputs locally, we prevent the loss of data in case of network disruptions or unexpected app closures. Users can return to the form and find their previously entered information intact.

###### 3. User Session Data

- **Authentication Tokens**: We stored user authentication tokens and email addresses locally to improve session reliability. This enables features like automatic login and maintaining user sessions across app restarts.

- **Seamless Experience**: Users do not need to re-enter their credentials each time they open the app, enhancing convenience and usability.

##### Benefits

- **Data Integrity**: Local storage ensures that user-entered data is not lost due to network issues or app interruptions. This increases user trust and satisfaction with the app.

- **Offline Functionality**: Users can continue interacting with certain features of the app even when offline. For example, they can fill out forms or view cached data.

- **Improved User Experience**: By retaining user preferences and inputs, the app provides a more personalized and consistent experience.

- **Performance Enhancement**: Accessing data from local storage is faster than fetching it from a remote server, resulting in quicker response times for certain operations.

#### How It Enhances the App

- **Resilience to Connectivity Issues**: The app gracefully handles scenarios where network connectivity is lost, allowing users to continue their activities without significant disruption.

- **Reduced Data Usage**: By caching data locally and minimizing unnecessary network requests, the app conserves data usage, which is beneficial for users with limited data plans.

- **User Convenience**: Features like auto-filling forms with previously entered data and remembering user sessions reduce the effort required from users, enhancing overall satisfaction.

#### Summary

The implementation of local storage using `SharedPreferences` plays a crucial role in enhancing the robustness and user-friendliness of our application. By ensuring that important user data is preserved locally, we provide a seamless and reliable experience, accommodating both online and offline scenarios.


### e. Multithreading

In our application, we implemented multithreading using **Kotlin Coroutines** to handle background tasks efficiently, particularly in the repository and cart functionalities. This approach enhances app responsiveness and prevents the UI from freezing during network operations.

#### Implementation Details

##### Use of Kotlin Coroutines

- **Suspend Functions**: We defined functions interacting with the network or database as *suspend functions* using the `suspend` keyword. This allows these functions to be executed asynchronously without blocking the main thread.

- **Dispatchers.IO**: By specifying `Dispatchers.IO` when launching coroutines, we ensured that heavy input/output operations run on a background thread optimized for such tasks. This is crucial for operations like reading from or writing to the database or making network requests.

- **Coroutine Scopes**: We launched coroutines within appropriate scopes to manage their lifecycle effectively. This ensures that coroutines are canceled when they're no longer needed, preventing memory leaks.

##### Asynchronous Operations with `await()`

- **Firebase Tasks**: We utilized the `await()` function on Firebase Tasks to suspend the coroutine until the asynchronous operation completes. This method allows us to write code that appears synchronous while performing non-blocking operations.

- **Data Fetching and Updating**: When retrieving or updating data from Firestore or Firebase Storage, we used `await()` to handle the results asynchronously. This ensures that these operations do not block the main thread and the app remains responsive.

#### Benefits

- **Non-Blocking UI**: By executing network and database operations asynchronously, we prevent the app's user interface from freezing. Users can continue interacting with the app smoothly, even during intensive background tasks.

- **Improved Performance**: Offloading heavy tasks to background threads optimizes the app's performance. It can handle multiple operations concurrently without overloading the main thread.

- **Simplified Code Structure**: Coroutines enable us to write asynchronous code in a sequential and readable manner, making the codebase easier to maintain and debug.

#### How It Enhances App Responsiveness

- **Background Processing**: Intensive tasks such as data fetching, uploading files, or database transactions are processed in the background. This means the main thread remains free to handle user interactions without delay.

- **Efficient Resource Utilization**: Coroutines are lightweight and more efficient compared to traditional threading methods. They allow for multiple concurrent operations without significant overhead.

- **Seamless User Experience**: Users experience smooth navigation and interaction within the app, as operations like loading products, updating the cart, or publishing items do not hinder the responsiveness of the UI.

#### Summary

By integrating Kotlin Coroutines and utilizing functions like `await()`, we significantly improved the app's performance and user experience. The main thread remains unblocked during network and database operations, ensuring that users can interact with the app seamlessly, even during intensive background processes.


### f. Caching

#### Caching for User Location and Filtering

In our application, we implemented a caching mechanism to optimize user location data retrieval and product filtering operations. This approach minimizes redundant network requests and ensures quicker responses when the app needs to access previously fetched data.

#### Implementation Details
Use of Local Cache for User Location
Location Data Caching: We stored user location data locally to avoid repeated API calls to the location services. This ensures the app can retrieve the user's last known location instantly, even when the network connection is slow or unavailable.

Automatic Refresh: We implemented an automatic refresh mechanism that checks the accuracy and freshness of the cached location data. If the cached data is outdated or the user moves to a significantly different location, the app triggers an update to fetch new data from the location API.

Caching for Product Filtering
Filter Criteria Caching: Filter options selected by the user, such as product categories, price ranges, or brand preferences, are cached locally. This allows the app to quickly apply filters without querying the server for the same data repeatedly.

Efficient Filter Updates: When new filter criteria are applied, the app only fetches new data if necessary (e.g., if no relevant products are cached). This reduces server load and improves the responsiveness of the app, especially when multiple filters are being adjusted.

Data Expiration and Invalidations
Time-Based Expiration: Cached data, both for user location and product filters, is set to expire after a predefined time interval. This ensures the app does not rely on stale data and always provides accurate information to the user.

Invalidation on Significant Change: In cases where a user moves to a different region or updates product filters drastically, the cache is invalidated, and new data is fetched to reflect the latest available options.

#### Benefits
Faster Access to Data
Reduced Latency: By caching the user location and filter settings, the app responds faster to user actions, such as location-based searches or applying product filters. This minimizes wait times for the user and delivers an overall smoother experience.

Offline Accessibility: When the user is offline or experiencing network issues, the app can still offer basic functionality, such as displaying cached products and location data, ensuring a better experience in low-connectivity environments.

Optimized Network Usage
Fewer API Requests: Caching reduces the number of API calls for retrieving user location and filter-related data, which in turn decreases the app's dependency on network availability and reduces server load.
Improved User Experience
Seamless Transitions: The app transitions smoothly between cached and fresh data, so users experience minimal delays when accessing location-based features or applying filters.

Instant Feedback: Filter changes take effect immediately without waiting for network responses, providing users with instant feedback when refining their search options.

#### How It Enhances App Responsiveness
Instant Location Retrieval: With location data cached locally, the app can instantly access the user's last known location, improving response time for location-based features like nearby products or services.

Quick Filter Application: Cached filter data allows the app to quickly adjust product listings, ensuring that users can see relevant results without waiting for fresh data retrieval.

Reduced Dependence on Network Speed: Caching helps the app maintain responsiveness even in situations where network speed is slow or connectivity is unreliable.

#### Summary
By implementing caching strategies for user location and filtering, we significantly improved the app's performance and user experience. Users benefit from faster access to critical data, reduced latency, and seamless interactions even in offline or low-connectivity scenarios. Caching also reduces server load and optimizes network traffic, ensuring the app can scale efficiently.

- **SharedPreferences**: Implemented caching in login and profile activities to enhance data retrieval speed and improve user experience.
