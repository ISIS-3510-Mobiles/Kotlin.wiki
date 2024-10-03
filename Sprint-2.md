# Sprint 2 Documentation - Ecostyle App

Welcome to the Ecostyle app repository wiki. This document outlines the progress made during Sprint 2, detailing the implemented business questions, functionalities, analytics pipeline, architectural design, and the rationale behind our choices.

---

## Table of Contents

1. [List of Business Questions](#1-list-of-business-questions)
   - [Type and Rationale](#type-and-rationale)
2. [Implemented Functionalities](#2-implemented-functionalities)
   - [Functionality Using a Phone Sensor](#functionality-using-a-phone-sensor)
   - [Functionality Answering Type 2 Questions](#functionality-answering-type-2-questions)
   - [Context-Aware Functionality](#context-aware-functionality)
   - [Smart Feature Functionality](#smart-feature-functionality)
   - [User Authentication and External Services](#user-authentication-and-external-services)
3. [Analytics Stack/Pipeline](#3-analytics-stackpipeline)
4. [Architecture Description](#4-architecture-description)
   - [Architectural Diagrams, Patterns, and Tactics](#architectural-diagrams-patterns-and-tactics)
5. [Rationale for Architectural Design Choices](#5-rationale-for-architectural-design-choices)
6. [Implementation of the Proposed Architectural Design](#6-implementation-of-the-proposed-architectural-design)
7. [Implementation of Business Questions](#7-implementation-of-business-questions)
8. [Placeholders for Images and Diagrams](#placeholders-for-images-and-diagrams)
9. [Conclusion](#conclusion)

---

## 1. List of Business Questions

### Type and Rationale

We have selected the following business questions to implement in this sprint:

#### **Type 1 Business Question (App's Telemetry):**

1. **Question:** "Which day of the week do users log the most hours on the app?"

   - **Type:** Type 1 (Descriptive Analytics)
   - **Context:** Knowing when users are most active can help tailor content delivery, feature updates, and promotional activities to times when they are most likely to be seen and interacted with. This simple metric can significantly impact user engagement strategies.

#### **Type 2 Business Questions (Direct User Experience Improvement):**

2. **Question:** "How often do notifications directly lead to a purchase, and what factors influence whether users act on them?"

   - **Type:** Type 2 (Diagnostic Analytics)
   - **Context:** Analyzing the effectiveness of notifications allows us to refine marketing strategies, improve conversion rates, and tailor notifications to user preferences.

3. **Question:** "What specific points in the checkout process contribute most to cart abandonment, and how can they be addressed to improve conversion rates?"

   - **Type:** Type 2 (Diagnostic Analytics)
   - **Context:** This question focuses on identifying the key pain points within the checkout process that lead to cart abandonment. By understanding which steps are causing users to abandon their purchases, targeted improvements can be made to enhance the overall user experience and increase conversion rates.

4. **Question:** "How important is adding a profile picture for users?"

   - **Type:** Type 2 (Descriptive Analytics)
   - **Context:** Understanding the importance of profile customization, such as adding a profile picture, can help enhance user engagement and personalization features. This insight allows us to prioritize features that contribute to user satisfaction and retention.

---

## 2. Implemented Functionalities

### Functionality Using a Phone Sensor

**Profile Customization Using Camera Sensor**

- **Description:** Users can personalize their profiles by updating their profile pictures using the camera sensor.
- **Features:**
  - Capture or select a profile picture using the camera.
  - Update and save the profile picture.
- **Technology Used:** Device's camera sensor.

![Profile View](https://github.com/user-attachments/assets/5cb406f2-0c83-4229-836b-38d0f50773c7)

### Functionality Answering Type 2 Questions

**Cart-Checkout Functionality**

- **Description:** Implements telemetry data tracking to analyze user behavior in the checkout process, aiming to reduce cart abandonment rates.
- **Features:**
  - Tracks user interactions during checkout.
  - Identifies points where users abandon the cart.
- **Purpose:** Provides data to answer the business question about cart abandonment and improve conversion rates.

![Cart View](https://github.com/user-attachments/assets/38f78911-2a02-4ff5-84e1-29787a3c03b2)

**Profile Picture Importance**

- **Description:** Tracks how often users add or update their profile pictures to understand its impact on user engagement.
- **Features:**
  - Monitors profile picture updates.
  - Analyzes correlation with user activity.
- **Purpose:** Provides data to answer the business question about the importance of profile customization.

### Context-Aware Functionality

**Location-Based Product Listing**

- **Description:** The app utilizes the user's location and browsing data to provide context-aware product recommendations.
- **Features:**
  - Organizes products based on proximity to the user's location.
  - Prioritizes items based on recent browsing history.
- **Technology Used:** Device's location sensor.

![Products List View](https://github.com/user-attachments/assets/b75c444f-ba8d-44a4-af65-090694310e23)

### Smart Feature Functionality

**Smart Recommendations**

- **Description:** Generates a list of similar products based on the item the user is currently viewing.
- **Features:**
  - Recommends products with similar keywords.
  - Prioritizes affordable options if similar items are limited.
- **Purpose:** Enhances the shopping experience by providing tailored recommendations.

### User Authentication and External Services

**User Authentication Using Firebase**

- **Description:** Users can register and log in to the app securely.
- **Features:**
  - User registration with email and password.
  - Secure login functionality.
- **Technology Used:** Firebase Authentication and Firestore.

**External Services Integration**

- **Description:** The app uses Firebase services for authentication, database, and analytics.
- **Features:**
  - Stores user data, product listings, and analytics events.
  - Utilizes Firebase Cloud Storage for storing images.
- **External Services:** Firebase Authentication, Firestore, Cloud Storage, and Analytics.

---

## 3. Analytics Stack/Pipeline

To answer our business questions, we have designed an analytics pipeline using Firebase events.

### Overview

The Ecostyle analytics stack primarily leverages Firebase Analytics to gather, analyze, and report user interactions within the app.

### Pipeline Steps

1. **Event Tracking:**

   - **Session Events:** Track when users log in and log out to calculate session durations.
   - **Notification Events:** Track when notifications are sent, received, and interacted with.
   - **Checkout Events:** Track user interactions during the checkout process.
   - **Profile Picture Updates:** Track how often users add or update their profile pictures.

2. **Data Storage:**

   - Events are stored in **Firebase Firestore** and **Firebase Analytics**.

3. **Data Processing:**

   - Use Firebase's analytics tools to aggregate and process data.
   - Analyze session durations to determine peak activity days.
   - Evaluate notification effectiveness by correlating interactions with purchase events.
   - Identify steps in the checkout process where users abandon their carts.
   - Assess the importance of profile picture addition by analyzing user engagement metrics.

4. **Reporting:**

   - Generate reports and dashboards within Firebase Analytics.
   - Visualize data to extract actionable insights.

### Analytics Pipeline Diagram

![Analytics Pipeline Diagram](path_to_pipeline_diagram.png)

---

## 4. Architecture Description

### Architectural Diagrams, Patterns, and Tactics

Our application is built using the **Model-View-ViewModel (MVVM)** architectural pattern, along with the **Repository** design pattern for data management.

#### MVVM Architectural Pattern

1. **Model:**

   - Manages the data and business logic.
   - Represents data structures and interacts with data sources like Firebase Firestore.

2. **View:**

   - Represents the UI components that display data and capture user input.
   - Includes screens such as Login, Register, Profile, Products List, etc.

3. **ViewModel:**

   - Acts as an intermediary between the Model and the View.
   - Handles data presentation and UI logic without holding references to the View.

#### Patterns and Tactics

1. **MVVM Pattern:**

   - **Separation of Concerns:** Decouples UI from business logic.
   - **Maintainability and Scalability:** Easier to manage and extend the application.
   - **Testability:** ViewModels can be tested independently.

2. **Repository Pattern:**

   - Provides a centralized API for data access.
   - Abstracts the data layer, making it easier to swap data sources.

3. **Observer Pattern:**

   - Enables UI components to react to data changes via LiveData or similar mechanisms.

4. **Dependency Injection:**

   - Promotes decoupling by providing dependencies from external sources.

#### Architectural Diagrams

##### High-Level Architecture Diagram

![High-Level Architecture Diagram](path_to_high_level_architecture_diagram.png)

##### MVVM Structure Diagram

![image](https://github.com/user-attachments/assets/c083d6ad-6eee-4c55-9f9c-5f48e5674c29)

---

## 5. Rationale for Architectural Design Choices

### MVVM Pattern

We chose the **MVVM** architectural pattern due to its numerous advantages:

1. **Separation of Concerns:**

   - **Decoupling Components:** Allows independent development of UI and business logic.
   - **Maintainability:** Facilitates easier updates and maintenance.

2. **Enhanced Testability:**

   - **Unit Testing:** Enables testing of ViewModels without UI dependencies.
   - **Mocking Dependencies:** Simplifies testing by allowing easy mocking.

3. **Data Binding Support:**

   - **Reactive UI Updates:** Automatically updates the UI when data changes.
   - **Reduced Boilerplate Code:** Minimizes repetitive code for UI updates.

4. **Scalability:**

   - **Modular Development:** Supports adding new features with minimal impact.
   - **Team Collaboration:** Allows different team members to work simultaneously on Models, Views, and ViewModels.

5. **Community and Framework Support:**

   - Aligns with Android Architecture Components and has strong community backing.

### Repository Pattern

- **Data Abstraction and Flexibility:**

  - Centralizes data access and allows easy swapping of data sources.
  - Simplifies data management and promotes code reusability.

### Firebase Services

- **Real-Time Data and Scalability:**

  - Provides real-time synchronization of data.
  - Automatically scales with the application's needs.

- **Comprehensive Suite:**

  - Offers authentication, database, storage, and analytics services.
  - Reduces development time by handling backend services.

### Use of Sensors

- **Camera Sensor:**

  - Enhances user engagement through personalized profiles.

- **Location Sensor:**

  - Enables context-aware features for a tailored user experience.

### Smart Features and Notifications

- **User Engagement:**

  - Personalized recommendations and notifications increase user interaction.
  - Provides data for analyzing user behavior and improving features.

### User Authentication and Security

- **Secure Access:**

  - Protects user data and ensures that only authenticated users can access certain features.

- **Personalized Experience:**

  - Allows users to have customized profiles and preferences.

---

## 6. Implementation of the Proposed Architectural Design

This section outlines the components of the MVVM design pattern used in the application, highlighting their roles and responsibilities.

### Views

- **[Profile View](https://github.com/ISIS-3510-Mobiles/Flutter/blob/Checkpoint-Sprint-2/ecostyle/lib/views/profile_view.dart):**

  - Manages the user interface for the user's profile.
  - Allows users to update their profile picture using the camera sensor.

- **[Products List View](https://github.com/ISIS-3510-Mobiles/Flutter/blob/Checkpoint-Sprint-2/ecostyle/lib/views/products_list_view.dart):**

  - Displays a list of available products.
  - Allows users to add products to the cart.

- **[Shopping Cart View](https://github.com/ISIS-3510-Mobiles/Flutter/blob/type2-cart/ecostyle/lib/views/cart_view.dart):**

  - Shows the contents of the user's shopping cart.
  - Allows users to proceed to checkout.

- **[Product Detail View](https://github.com/ISIS-3510-Mobiles/Flutter/blob/context_aware-smart_feature/ecostyle/lib/views/detail_view.dart):**

  - Displays detailed information about a selected product.
  - Provides smart recommendations for similar products.

### ViewModels

- **[Profile ViewModel](https://github.com/ISIS-3510-Mobiles/Flutter/blob/Checkpoint-Sprint-2/ecostyle/lib/view_models/profile_view_model.dart):**

  - Handles data presentation and logic for the Profile View.
  - Interacts with the Model to update user information.

- **[Products List ViewModel](https://github.com/ISIS-3510-Mobiles/Flutter/blob/Checkpoint-Sprint-2/ecostyle/lib/view_models/products_list_view_model.dart):**

  - Manages the data for the Products List View.
  - Retrieves product data from the Repository.

- **[Shopping Cart ViewModel](https://github.com/ISIS-3510-Mobiles/Flutter/blob/type2-cart/ecostyle/lib/view_models/cart_view_model.dart):**

  - Manages the data and logic for the Shopping Cart View.
  - Handles adding and removing items from the cart.

- **[Product Detail ViewModel](https://github.com/ISIS-3510-Mobiles/Flutter/blob/context_aware-smart_feature/ecostyle/lib/view_models/detail_view_model.dart):**

  - Manages data for the Product Detail View.
  - Fetches recommendations for similar products.

### Models

- **[Product Model](https://github.com/ISIS-3510-Mobiles/Flutter/blob/context_aware-smart_feature/ecostyle/lib/models/product_model.dart):**

  - Represents the data structure for products.
  - Contains product properties like name, price, description, etc.

- **[User Model](https://github.com/ISIS-3510-Mobiles/Flutter/blob/Checkpoint-Sprint-2/ecostyle/lib/models/user_model.dart):**

  - Represents user data.
  - Contains user properties like name, email, profile picture, etc.

### Repository

- **[Product Repository](https://github.com/ISIS-3510-Mobiles/Flutter/blob/context_aware-smart_feature/ecostyle/lib/repositories/product_repository.dart):**

  - Provides data access methods for products.
  - Abstracts data retrieval from Firebase Firestore.

- **[User Repository](https://github.com/ISIS-3510-Mobiles/Flutter/blob/Checkpoint-Sprint-2/ecostyle/lib/repositories/user_repository.dart):**

  - Manages data access for user information.
  - Handles interactions with Firebase Authentication and Firestore.

---

## 7. Implementation of Business Questions

### Business Question 1: Which day of the week do users log the most hours on the app?

- **Implementation:**

  - **Event Tracking:** Implemented in the [Login View](https://github.com/ISIS-3510-Mobiles/Flutter/blob/Checkpoint-Sprint-2/ecostyle/lib/views/login_view.dart).
  - **Data Collection:** Records login and logout events with timestamps.
  - **Analysis:** Uses Firebase Analytics to aggregate session durations by day.

### Business Question 2: How often do notifications directly lead to a purchase, and what factors influence whether users act on them?

- **Implementation:**

  - **Notification Tracking:** Implemented in the [Notification Service](https://github.com/ISIS-3510-Mobiles/Flutter/blob/notifications-feature/ecostyle/lib/services/notification_service.dart).
  - **Event Tracking:** Records when notifications are sent and when users interact with them.
  - **Purchase Tracking:** Correlates notification interactions with subsequent purchase events.

### Business Question 3: What specific points in the checkout process contribute most to cart abandonment, and how can they be addressed to improve conversion rates?

- **Implementation:**

  - **Checkout Process Tracking:** Implemented in the [Cart View](https://github.com/ISIS-3510-Mobiles/Flutter/blob/type2-cart/ecostyle/lib/views/cart_view.dart).
  - **Data Collection:** Tracks user interactions during the checkout process.
  - **Analysis:** Identifies steps where users abandon the cart, enabling targeted improvements.

### Business Question 4: How important is adding a profile picture for users?

- **Implementation:**

  - **Profile Picture Tracking:** Implemented in the [Profile View](https://github.com/ISIS-3510-Mobiles/Flutter/blob/Checkpoint-Sprint-2/ecostyle/lib/views/profile_view.dart).
  - **Data Collection:** Records the frequency of profile picture additions or updates.
  - **Analysis:** Correlates profile picture updates with user engagement metrics such as session duration and activity frequency.

---

## 8. Placeholders for Images and Diagrams

Please replace the placeholders below with actual images and diagrams.

### Profile View Screenshot

![Profile View](https://github.com/user-attachments/assets/5cb406f2-0c83-4229-836b-38d0f50773c7)

### Products List View Screenshot

![Products List View](https://github.com/user-attachments/assets/b75c444f-ba8d-44a4-af65-090694310e23)

### Shopping Cart View Screenshot

![Shopping Cart View](https://github.com/user-attachments/assets/38f78911-2a02-4ff5-84e1-29787a3c03b2)

### Payment process

<img width="339" alt="Captura de pantalla 2024-10-02 a la(s) 11 47 42 p m" src="https://github.com/user-attachments/assets/d60666d1-1160-4089-8f99-8eae79d1a1aa">

### Product Detail View Screenshot

![Product Detail View](https://github.com/user-attachments/assets/d146a867-2610-4a0c-99c6-8319ec3f1168)


### Navigation Bar Screenshot

![Navigation Bar](https://github.com/user-attachments/assets/4d7e8c78-b72e-4246-8bf6-f1351c79d633)

### Notification of Cart Abandonment

<img width="366" alt="Cart Abandonment Notification" src="https://github.com/user-attachments/assets/875c0e5b-76d4-4456-8a80-60086441a0e3">

### Notification of marketing

<img width="352" alt="Captura de pantalla 2024-10-02 a la(s) 11 45 23 p m" src="https://github.com/user-attachments/assets/d7103b93-4264-4617-938c-9a640ed58228">

### High-Level Architecture Diagram

![High-Level Architecture Diagram](path_to_high_level_architecture_diagram.png)

### MVVM Structure Diagram

![image](https://github.com/user-attachments/assets/a45b7ea3-4d3b-440a-90be-5ec111312b35)

### Analytics Pipeline Diagram

![Analytics Pipeline Diagram](https://github.com/user-attachments/assets/a8d7bb6c-8a87-44e6-a8a6-acdccf085549)


### Analytics Report Screenshot

![Analytics Report](https://github.com/user-attachments/assets/eddcfe7c-c872-4896-bf78-c4ae77b2a1de)
![Analytics Report](https://github.com/user-attachments/assets/05f55fb2-dc0b-41ca-9f7e-2b53a99ee333)




---

## 9. Conclusion

This documentation provides a comprehensive overview of the features and architectural decisions made during Sprint 2 for the Ecostyle app. By implementing these functionalities and using robust architectural patterns like MVVM, we aim to deliver a high-quality, maintainable, and scalable application that meets user needs and business goals.

---

*Note: Ensure that all placeholders for images and diagrams are replaced with the actual files when adding this documentation to the repository wiki.*