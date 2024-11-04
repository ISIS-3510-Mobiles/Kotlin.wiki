# Sprint 3 Wiki

## 1. Sprint Implementation Summary

This sprint focused on enhancing the app's performance and user experience by addressing key requirements and implementing Business Questions (BQs) aimed at improving user engagement. The main areas of improvement were:

- **Multithreading Strategy**: Applied within the repository and cart functionalities to optimize response times, enabling faster and more efficient interactions, especially when managing items in the cart.
- **Local Storage Strategy**: Implemented to support both cart and sale form data. This ensures that if users lose internet connectivity, their cart updates or information entered in the sale form are saved locally and synced once connectivity is restored, avoiding data loss and ensuring continuity.
- **Connectivity Strategy**: Integrated connectivity checks to enhance app reliability. Users are prevented from modifying the cart, proceeding with payments, or publishing items for sale when there is no internet connection. However, any information entered into the cart or sale form is stored locally, allowing users to continue working seamlessly until the connection is restored.
- **Implementation of Business Questions (BQs)**: Focused on simplifying the process for users to add items to the catalog and assessing the importance of profile customization. Streamlined forms and profile customization features were implemented to enhance user experience and engagement.

These implementations fulfill the sprint requirements for multithreading, local storage, and connectivity strategies, enhancing the overall usability and resilience of the app in both online and offline scenarios.

---

## 2. Implementation of Feedback and Feature Enhancements

In Sprint 3, our team concentrated on enhancing the features from Sprint 2, particularly addressing the feedback received during the oral exam regarding input validation for user registration, login, and product listing functionalities. This section outlines the feedback and the improvements made to elevate user experience and ensure data integrity.

### Feedback Received

During the oral exam, we received crucial feedback emphasizing the need for robust validation on user inputs in the text fields within the login, register, profile views, and product listing forms. The main points were:

- **Implement input limitations** to prevent invalid data entries, such as names containing only spaces or other inappropriate formats.
- **Enhance validation in forms** like the product listing form to ensure data integrity.

### Features Implemented

To address this feedback, we strengthened the validation logic for user inputs in the following areas:

#### 1. Email Validation

- **Enhancement**: Implemented regex patterns to ensure the email format is valid and does not contain spaces.
- **Error Message**: "Invalid email format. Please enter a valid email address."

```kotlin
fun validateEmail(email: String): Boolean {
    val emailRegex = "^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$".toRegex()
    return if (!emailRegex.matches(email) || email.contains(' ')) {
        showError("Invalid email format. Please enter a valid email address.")
        false
    } else {
        true
    }
}
```

![Email Validation Screenshot](images/email_validation.png)

#### 2. Password Validation

- **Enhancement**: Ensured that the password meets specific criteria: minimum length, inclusion of uppercase and lowercase letters, digits, special characters, and no spaces.
- **Error Message**: "Password must be at least 8 characters long and include uppercase, lowercase, a digit, and a special character without spaces."

```kotlin
fun validatePassword(password: String): Boolean {
    val passwordRegex = "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[!@#\$%^&*()_+\\-=\\[\\]{};':\"\\\\|,.<>\\/?]).{8,}$".toRegex()
    return if (!passwordRegex.matches(password) || password.contains(' ')) {
        showError("Password must be at least 8 characters long and include uppercase, lowercase, a digit, and a special character without spaces.")
        false
    } else {
        true
    }
}
```

![Password Validation Screenshot](images/password_validation.png)

#### 3. Name Validation

- **Enhancement**: Implemented regex to ensure names consist only of letters and spaces, and are between 2 and 50 characters long.
- **Error Message**: "Name should only contain letters and spaces, and be between 2 and 50 characters."

```kotlin
fun validateName(name: String): Boolean {
    val nameRegex = "^[A-Za-z\\s]{2,50}$".toRegex()
    return if (!nameRegex.matches(name.trim())) {
        showError("Name should only contain letters and spaces, and be between 2 and 50 characters.")
        false
    } else {
        true
    }
}
```

![Name Validation Screenshot](images/name_validation.png)

#### 4. Address Validation

- **Enhancement**: Ensured that addresses are between 5 and 100 characters and do not consist solely of numbers.
- **Error Message**: "Address must be between 5 and 100 characters and not contain only numbers."

```kotlin
fun validateAddress(address: String): Boolean {
    val addressRegex = "^[A-Za-z0-9\\s,.-]{5,100}$".toRegex()
    val numbersOnlyRegex = "^\\d+$".toRegex()
    return if (!addressRegex.matches(address) || numbersOnlyRegex.matches(address)) {
        showError("Address must be between 5 and 100 characters and not contain only numbers.")
        false
    } else {
        true
    }
}
```

![Address Validation Screenshot](images/address_validation.png)

#### 5. Phone Number Validation

- **Enhancement**: Ensured phone numbers are 10 digits long and do not start with zero.
- **Error Message**: "Phone number should be 10 digits long and cannot start with 0."

```kotlin
fun validatePhoneNumber(phoneNumber: String): Boolean {
    val phoneRegex = "^[1-9][0-9]{9}$".toRegex()
    return if (!phoneRegex.matches(phoneNumber)) {
        showError("Phone number should be 10 digits long and cannot start with 0.")
        false
    } else {
        true
    }
}
```

![Phone Number Validation Screenshot](images/phone_validation.png)

#### 6. Product Listing Form Validations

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
fun checkConnectivity(): Boolean {
    val connectivityManager = getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
    val activeNetwork = connectivityManager.activeNetworkInfo
    return activeNetwork?.isConnectedOrConnecting == true
}

// Usage before network operations
if (!checkConnectivity()) {
    showError("No internet connection. Please check your network and try again.")
    return
}
```

#### Network Timeout and Interrupted Connection

- **Implementation**: The app handles network timeouts and interruptions by displaying appropriate error messages, minimizing user frustration and informing them of the issue.

### Implementation in the Update Info View

Added connectivity checks before updating user information to prevent errors during network disruptions.

```kotlin
fun updateUserInfo() {
    if (!checkConnectivity()) {
        showError("No internet connection. Please check your network and try again.")
        return
    }
    // Proceed with updating user info
}
```

### Implementation in the Change Password View

Integrated connectivity checks to ensure password changes occur only with a stable internet connection.

```kotlin
fun changePassword() {
    if (!checkConnectivity()) {
        showError("No internet connection. Please try again later.")
        return
    }
    // Proceed with password change
}
```

**Note**: The app prompts users to re-login if their session has expired, adding a layer of security while maintaining usability.

### Implementation in the Cart and Checkout Features

Connectivity checks were integrated into the cart and checkout functionalities to prevent errors during network disruptions.

#### Connectivity Checks in Cart Modifications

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

### User Feedback

Appropriate messages are displayed to inform users about connectivity issues, enhancing transparency and user experience.

---

## 4. Business Questions

### Business Question 1: "How important is it for users to customize the profile?"

- **Type**: Type 2 (Direct User Experience Improvement)
- **Context**: Personalizing profiles with features like profile photos enhances user engagement and fosters a sense of community and trust within the app.

#### Implementation

Users can upload a profile photo via camera or gallery. This feature encourages personalization and aligns with our goal to create a connected community.

```kotlin
fun changeProfileImage() {
    // Option to select image from camera or gallery
    val intent = Intent(Intent.ACTION_PICK, MediaStore.Images.Media.EXTERNAL_CONTENT_URI)
    startActivityForResult(intent, IMAGE_PICK_CODE)
}

// Handling the selected image
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    if (requestCode == IMAGE_PICK_CODE && resultCode == Activity.RESULT_OK) {
        val imageUri = data?.data
        // Upload image to Firebase Storage and update Firestore
        uploadProfileImage(imageUri)
    }
}
```

![Profile Image Upload Screenshot](images/profile_image_upload.png)

#### Analysis

By tracking the adoption rate of profile customization and its correlation with user engagement metrics, we aim to assess the feature's impact on enhancing user experience.

---

### Business Question 2: "Are there pain points in adding items to the catalog, and would a streamlined form help users list their items more easily?"

- **Type**: Type 2 (Direct User Experience Improvement)
- **Context**: This question seeks to enhance the user experience on EcoStyle by making the listing process intuitive and quick, encouraging more user engagement and a richer catalog.

#### Implementation

To address this, we implemented a streamlined form in the `PublishItemFragment`, making item listings smooth and accessible. The form includes:

- **Field Validation**: Ensures that all required fields are filled correctly, preventing errors and improving data quality.
- **Local Storage**: Utilizes `SharedPreferences` to save form data locally, allowing users to continue where they left off in case of connectivity issues.
- **User-Friendly Interface**: Simplified layout with clear instructions and error messages enhances usability.

```kotlin
// Save form data locally
private fun saveDataLocally() {
    val sharedPreferences = requireContext().getSharedPreferences("PublishData", Context.MODE_PRIVATE)
    val editor = sharedPreferences.edit()
    editor.putString("name", nameEditText.text.toString())
    // Save other form fields similarly
    editor.apply()
}

// Load form data when the fragment is opened
private fun loadFormData() {
    val sharedPreferences = requireContext().getSharedPreferences("PublishData", Context.MODE_PRIVATE)
    nameEditText.setText(sharedPreferences.getString("name", ""))
    // Load other form fields similarly
}
```

#### Analysis

By simplifying the listing process and ensuring data integrity through validations, we aim to encourage more users to add items to the catalog, enriching the marketplace and enhancing overall user satisfaction.

---

## 5. Multithreading

To optimize performance and improve response times, we implemented multithreading using Kotlin Coroutines in the repository and cart functionalities.

### Implementation in the Cart Functionality

In the `CheckoutFragment`, multithreading is used to handle database operations asynchronously, preventing the UI from freezing during network requests.

```kotlin
// Load cart items in the background
private fun loadCartItems() {
    GlobalScope.launch(Dispatchers.IO) {
        try {
            val documents = db.collection("carts").document(userId).collection("items").get().await()
            val cartItems = documents.toObjects(CartItem::class.java)
            withContext(Dispatchers.Main) {
                cartAdapter.setCartItems(cartItems)
                updateTotalPrice()
            }
        } catch (e: Exception) {
            withContext(Dispatchers.Main) {
                Toast.makeText(context, "Error loading cart.", Toast.LENGTH_SHORT).show()
            }
        }
    }
}
```

### Implementation in the Repository

In the `ProductRepository`, multithreading ensures that network operations, such as fetching products, do not block the main thread.

```kotlin
suspend fun getProducts(): List<Product> {
    return withContext(Dispatchers.IO) {
        try {
            val result = db.collection("Products").get().await()
            result.toObjects(Product::class.java)
        } catch (e: Exception) {
            emptyList()
        }
    }
}
```

### Benefits

- **Improved Performance**: By offloading intensive tasks to background threads, the app remains responsive.
- **Enhanced User Experience**: Users can interact with the app without delays caused by long-running operations.
- **Scalability**: Multithreading prepares the app to handle more significant amounts of data and users in the future.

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
    editor.putString("price", price)
    editor.putString("description", description)
    editor.putBoolean("ecoFriendly", ecoFriendly)
    editor.putString("quantity", quantity)
    editor.putString("brand", brand)
    editor.putString("initialPrice", initialPrice)

    // Save image URI if available
    if (this::productImageUri.isInitialized) {
        val file = File(requireContext().getExternalFilesDir(Environment.DIRECTORY_PICTURES), "saved_image.jpg")
        val fos = FileOutputStream(file)
        val bitmap = MediaStore.Images.Media.getBitmap(requireContext().contentResolver, productImageUri)
        bitmap.compress(Bitmap.CompressFormat.JPEG, 100, fos)
        fos.flush()
        fos.close()
        editor.putString("imageUri", Uri.fromFile(file).toString())
    }

    editor.apply()
}

// Load form data
private fun loadFormData() {
    val sharedPreferences = requireContext().getSharedPreferences("PublishData", Context.MODE_PRIVATE)
    nameEditText.setText(sharedPreferences.getString("name", ""))
    // Load other fields similarly
}
```

### Benefits

- **Data Integrity**: Prevents loss of user-entered data during network disruptions.
- **User Convenience**: Users can continue their tasks offline and sync when connectivity is restored.
- **Seamless Experience**: Enhances the app's resilience, providing uninterrupted service.

---

## 7. Caching Strategy

Caching was implemented in the login and profile activities to enhance data retrieval speed and improve user experience.

### Caching in Login Activity

- **SharedPreferences**: Used to securely cache user credentials, enabling automatic login and quick email retrieval.

```kotlin
// Store user email and token
fun saveUserCredentials(email: String, token: String) {
    val editor = sharedPreferences.edit()
    editor.putString("userEmail", email)
    editor.putString("userToken", token)
    editor.apply()
}

// Retrieve cached data
fun loadUserCredentials() {
    val email = sharedPreferences.getString("userEmail", null)
    val token = sharedPreferences.getString("userToken", null)
    // Use the retrieved credentials
}
```

### Caching in Profile Activity

- **SharedPreferences**: Utilized to cache user profile data, allowing quick access without frequent network calls.

```kotlin
// Load cached user data
fun loadUserData() {
    val name = sharedPreferences.getString("name", "")
    val phone = sharedPreferences.getString("phone", "")
    val address = sharedPreferences.getString("address", "")
    val profileImageUrl = sharedPreferences.getString("profileImageUrl", null)
    // Update UI with the cached data
}

// Update cache after data changes
fun updateUserData(name: String, phone: String, address: String, profileImageUrl: String?) {
    val editor = sharedPreferences.edit()
    editor.putString("name", name)
    editor.putString("phone", phone)
    editor.putString("address", address)
    if (profileImageUrl != null) {
        editor.putString("profileImageUrl", profileImageUrl)
    }
    editor.apply()
}
```

### Benefits

- **Performance Improvement**: Reduces the number of network requests, enhancing app responsiveness.
- **Offline Access**: Users can access their profile information even without an internet connection.
- **Resource Optimization**: Minimizes data usage and server load.

---

## 8. How We Shared Our Implementation

Our team collaborated using version control systems and regular meetings to distribute tasks effectively:

- **Felipe Rueda**:
  - Implemented input validation enhancements in login, registration, and payment forms.
  - Integrated connectivity solutions in the login, registration, and cart views.
  - Worked on caching strategies in the login activity.

- **Lina Ojeda**:
  - Developed the multithreading implementation in the repository and cart functionalities.
  - Implemented local storage solutions for cart and sale form data.
  - Enhanced the checkout process with connectivity checks.

- **Andrés Galvis**:
  - Handled profile customization features, allowing users to upload profile photos.
  - Worked on caching strategies in the profile activity.
  - Addressed the Business Question by simplifying the item listing process and implementing validations.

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
- **Multithreading**: Applied in repository and cart functionalities to improve performance.
- **Local Storage**: Implemented for cart and sale form data to ensure data persistence.
- **Caching Strategy**: Utilized in login and profile activities for managing user data.

### b. Business Questions for This Sprint with Pipeline

#### Business Question 1: "How important is it for users to customize the profile?"

- **Type**: Type 2 (Direct User Experience Improvement)
- **Implementation**: Enabled users to personalize their profiles by uploading photos, with engagement metrics tracked to assess the feature's impact.

![Profile Customization Diagram](images/profile_customization_diagram.png)

#### Business Question 2: "Are there pain points in adding items to the catalog, and would a streamlined form help users list their items more easily?"

- **Type**: Type 2 (Direct User Experience Improvement)
- **Implementation**: A streamlined form was implemented in the `PublishItemFragment`, with field validations and local storage for data persistence, enhancing the ease of listing new items.

![Publish Item Form Screenshot](images/publish_item_form.png)

### c. Eventual Connectivity

- **Login and Register Views**: Implemented error messages and checks for various connectivity scenarios to enhance user experience.
- **Update Info View**: Added connectivity checks before updating user information to prevent errors.
- **Change Password View**: Integrated connectivity checks to ensure password changes occur only with a stable internet connection.
- **Cart and Checkout Features**: Implemented connectivity checks to prevent cart modifications and checkout processes when offline, providing user feedback and saving data locally where appropriate.
- **Publish Item Feature**: Added connectivity checks to prevent publishing items without internet access, saving form data locally to prevent loss.

### d. Local Storage

- **SharedPreferences**: Used to store cart status, item counts, and sale form data locally, ensuring data persistence during connectivity issues.

### e. Multithreading

- **Kotlin Coroutines**: Employed to handle background tasks efficiently in the repository and cart functionalities, improving app responsiveness and preventing UI freezing during network operations.

### f. Caching

- **SharedPreferences**: Implemented caching in login and profile activities to enhance data retrieval speed and improve user experience.

