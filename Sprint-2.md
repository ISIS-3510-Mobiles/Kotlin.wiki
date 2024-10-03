# Sprint 2 Documentation - Ecostyle Application

Welcome to the wiki of the Ecostyle application repository. This document outlines the progress made during Sprint 2, detailing the implemented business questions, functionalities, analysis pipeline, architectural design, and the justification behind our choices.

---

## Table of Contents

1. [List of Business Questions](#1-list-of-business-questions)
   - [Type and Justification](#type-and-justification)
2. [Implemented Functionalities](#2-implemented-functionalities)
   - [Functionality Using a Phone Sensor](#functionality-using-a-phone-sensor)
   - [Functionality Addressing Type 2 Questions](#functionality-addressing-type-2-questions)
   - [Context-Aware Functionality](#context-aware-functionality)
   - [Intelligent Feature Functionality](#intelligent-feature-functionality)
   - [User Authentication and External Services](#user-authentication-and-external-services)
3. [Analysis Stack/Pipeline](#3-analysis-stackpipeline)
4. [Architecture Description](#4-architecture-description)
   - [Architectural Diagrams, Patterns, and Tactics](#architectural-diagrams-patterns-and-tactics)
5. [Justification of Architectural Design Decisions](#5-justification-of-architectural-design-decisions)
6. [Implementation of the Proposed Architectural Design](#6-implementation-of-the-proposed-architectural-design)
7. [Implementation of Business Questions](#7-implementation-of-business-questions)
8. [Placeholders for Images and Diagrams](#8-placeholders-for-images-and-diagrams)
9. [Conclusion](#9-conclusion)

---

## 1. List of Business Questions

### Type and Justification

We have selected the following business questions to implement in this sprint:

#### **Type 1 Business Question (App Telemetry):**

1. **Question:** "On which day of the week do users log the most hours in the application?"

   - **Type:** Type 1 (Descriptive Analysis)
   - **Context:** Knowing when users are most active can help tailor content delivery, feature updates, and promotional activities to times when they are more likely to be seen and engaged with. This simple metric can significantly impact user engagement strategies.

#### **Type 2 Business Questions (Direct Improvement of User Experience):**

2. **Question:** "How often do notifications lead directly to a purchase, and what factors influence whether users act on them?"

   - **Type:** Type 2 (Diagnostic Analysis)
   - **Context:** Analyzing the effectiveness of notifications allows us to refine marketing strategies, improve conversion rates, and tailor notifications to user preferences.

3. **Question:** "What specific points in the checkout process contribute most to cart abandonment, and how can they be addressed to improve conversion rates?"

   - **Type:** Type 2 (Diagnostic Analysis)
   - **Context:** This question focuses on identifying the main pain points within the checkout process that lead to cart abandonment. Understanding which steps cause users to abandon their purchases allows for targeted improvements to enhance the overall user experience and increase conversion rates.

4. **Question:** "How important is it for users to add a profile photo?"

   - **Type:** Type 2 (Descriptive Analysis)
   - **Context:** Understanding the importance of profile customization, such as adding a profile photo, can help enhance user engagement and personalization features. This knowledge allows us to prioritize features that contribute to user satisfaction and retention.

---

## 2. Implemented Functionalities

### Functionality Using a Phone Sensor

**Profile Customization Using the Camera Sensor**

- **Description:** Users can personalize their profiles by updating their profile pictures using the camera sensor.
- **Features:**
  - Capture or select a profile picture using the camera.
  - Update and save the profile picture.
- **Technology Used:** Device camera sensor.

<img src="https://github.com/user-attachments/assets/5cb406f2-0c83-4229-836b-38d0f50773c7" alt="Profile View" width="250"/>

### Functionality Addressing Type 2 Questions

**Cart and Checkout Functionality**

- **Description:** Implements telemetry data tracking to analyze user behavior during the checkout process, aiming to reduce cart abandonment rates.
- **Features:**
  - Tracks user interactions during checkout.
  - Identifies points where users abandon the cart.
- **Purpose:** Provides data to answer the business question about cart abandonment and improve conversion rates.

<img src="https://github.com/user-attachments/assets/38f78911-2a02-4ff5-84e1-29787a3c03b2" alt="Cart View" width="250"/>

**Importance of Profile Photo**

- **Description:** Tracks how often users add or update their profile pictures to understand its impact on user engagement.
- **Features:**
  - Monitors profile photo updates.
  - Analyzes correlation with user activity.
- **Purpose:** Provides data to answer the business question about the importance of profile customization.

### Context-Aware Functionality

**Product Listing Based on Location**

- **Description:** The app uses the user's location and browsing data to provide context-aware product recommendations.
- **Features:**
  - Organizes products based on proximity to the user's location.
  - Prioritizes items based on recent browsing history.
- **Technology Used:** Device location sensor.

<img src="https://github.com/user-attachments/assets/b75c444f-ba8d-44a4-af65-090694310e23" alt="Product List View" width="250"/>

### Intelligent Feature Functionality

**Smart Recommendations**

- **Description:** Generates a list of similar products based on the item the user is currently viewing.
- **Features:**
  - Recommends products with similar keywords.
  - Prioritizes affordable options if similar items are limited.
- **Purpose:** Enhances the shopping experience by providing personalized recommendations.

### User Authentication and External Services

**User Authentication Using Firebase**

- **Description:** Users can sign up and log in to the app securely.
- **Features:**
  - User registration with email and password.
  - Secure login functionality.
- **Technology Used:** Firebase Authentication and Firestore.

**Integration of External Services**

- **Description:** The app uses Firebase services for authentication, database, and analytics.
- **Features:**
  - Stores user data, product listings, and analytical events.
  - Uses Firebase Cloud Storage to store images.
- **External Services:** Firebase Authentication, Firestore, Cloud Storage, and Analytics.

---

## 3. Analysis Stack/Pipeline

To answer our business questions, we have designed an analysis pipeline using Firebase events.

### Overview

The Ecostyle analysis stack primarily leverages Firebase Analytics to collect, analyze, and report user interactions within the app.

### Pipeline Steps

1. **Event Tracking:**

   - **Session Events:** Tracks when users log in and out to calculate session durations.
   - **Notification Events:** Tracks when notifications are sent, received, and interacted with.
   - **Checkout Events:** Tracks user interactions during the checkout process.
   - **Profile Photo Updates:** Tracks how often users add or update their profile pictures.

2. **Data Storage:**

   - Events are stored in **Firebase Firestore** and **Firebase Analytics**.

3. **Data Processing:**

   - Uses Firebase's analytical tools to aggregate and process data.
   - Analyzes session durations to determine peak activity days.
   - Evaluates notification effectiveness by correlating interactions with purchase events.
   - Identifies steps in the checkout process where users abandon their carts.
   - Assesses the importance of adding a profile photo by analyzing user engagement metrics.

4. **Reporting:**

   - Generates reports and dashboards within Firebase Analytics.
   - Visualizes data to extract actionable insights.

### Analysis Pipeline Diagram

<img src="https://github.com/user-attachments/assets/a8d7bb6c-8a87-44e6-a8a6-acdccf085549" alt="Analysis Pipeline Diagram" width="500"/>

---

## 4. Architecture Description

### Architectural Diagrams, Patterns, and Tactics

Our application is built using the **Model-View-ViewModel (MVVM)** architectural pattern, along with the **Repository** design pattern for data management.

#### MVVM Architectural Pattern

1. **Model:**

   - Manages data and business logic.
   - Represents data structures and interacts with data sources like Firebase Firestore.

2. **View:**

   - Represents the UI components that display data and capture user input.
   - Includes screens such as Login, Registration, Profile, Product List, etc.

3. **ViewModel:**

   - Acts as an intermediary between the Model and the View.
   - Handles data presentation and UI logic without maintaining references to the View.

#### Patterns and Tactics

1. **MVVM Pattern:**

   - **Separation of Concerns:** Decouples the UI from business logic.
   - **Maintainability and Scalability:** Facilitates managing and extending the application.
   - **Testability:** ViewModels can be tested independently.

2. **Repository Pattern:**

   - Provides a centralized API for data access.
   - Abstracts the data layer, making it easy to swap data sources.

3. **Observer Pattern:**

   - Allows UI components to react to data changes using LiveData or similar mechanisms.

4. **Dependency Injection:**

   - Promotes decoupling by providing dependencies from external sources.

#### Architectural Diagrams

##### High-Level Architecture Diagram

<img src="path_to_high_level_architecture_diagram.png" alt="High-Level Architecture Diagram" width="500"/>

##### MVVM Structure Diagram

<img src="https://github.com/user-attachments/assets/a45b7ea3-4d3b-440a-90be-5ec111312b35" alt="MVVM Structure Diagram" width="500"/>

---

## 5. Justification of Architectural Design Decisions

### MVVM Pattern

We chose the **MVVM** architectural pattern due to its numerous advantages:

1. **Separation of Concerns:**

   - **Component Decoupling:** Allows independent development of the UI and business logic.
   - **Maintainability:** Facilitates easier updates and maintenance.

2. **Improved Testability:**

   - **Unit Testing:** Enables testing ViewModels without UI dependencies.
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
  - Simplifies data management and promotes code reuse.

### Firebase Services

- **Real-Time Data and Scalability:**

  - Provides real-time data synchronization.
  - Automatically scales with the app's needs.

- **Comprehensive Suite:**

  - Offers authentication, database, storage, and analytics services.
  - Reduces development time by handling backend services.

### Use of Sensors

- **Camera Sensor:**

  - Enhances user engagement through personalized profiles.

- **Location Sensor:**

  - Enables context-aware features for a personalized user experience.

### Intelligent Features and Notifications

- **User Engagement:**

  - Personalized recommendations and notifications increase user interaction.
  - Provides data to analyze user behavior and improve features.

### User Authentication and Security

- **Secure Access:**

  - Protects user data and ensures that only authenticated users can access certain features.

- **Personalized Experience:**

  - Allows users to have customized profiles and preferences.

---

## 6. Implementation of the Proposed Architectural Design

This section describes the components of the MVVM design pattern used in the application, highlighting their roles and responsibilities.

### Views

- **Profile View:**

  - Manages the UI for the user's profile.
  - Allows users to update their profile picture using the camera sensor.

- **Product List View:**

  - Displays a list of available products.
  - Allows users to add products to the cart.

- **Shopping Cart View:**

  - Shows the contents of the user's shopping cart.
  - Allows users to proceed to checkout.

- **Product Detail View:**

  - Displays detailed information about a selected product.
  - Provides smart recommendations for similar products.

### ViewModels

- **Profile ViewModel:**

  - Handles data presentation and logic for the Profile View.
  - Interacts with the Model to update user information.

- **Product List ViewModel:**

  - Manages data for the Product List View.
  - Retrieves product data from the Repository.

- **Shopping Cart ViewModel:**

  - Manages data and logic for the Shopping Cart View.
  - Handles adding and removing items from the cart.

- **Product Detail ViewModel:**

  - Manages data for the Product Detail View.
  - Obtains recommendations for similar products.

### Models

- **Product Model:**

  - Represents the data structure for products.
  - Contains product properties like name, price, description, etc.

- **User Model:**

  - Represents user data.
  - Contains user properties like name, email, profile photo, etc.

### Repository

- **Product Repository:**

  - Provides data access methods for products.
  - Abstracts data retrieval from Firebase Firestore.

- **User Repository:**

  - Manages data access for user information.
  - Handles interactions with Firebase Authentication and Firestore.

---

## 7. Implementation of Business Questions

### Business Question 1: On which day of the week do users log the most hours in the application?

- **Implementation:**

  - **Event Tracking:** Implemented in the Login View.
  - **Data Collection:** Records login and logout events with timestamps.
  - **Analysis:** Uses Firebase Analytics to aggregate session durations by day.

### Business Question 2: How often do notifications lead directly to a purchase, and what factors influence whether users act on them?

- **Implementation:**

  - **Notification Tracking:** Implemented in the Notification Service.
  - **Event Tracking:** Records when notifications are sent and when users interact with them.
  - **Purchase Tracking:** Correlates notification interactions with subsequent purchase events.

### Business Question 3: What specific points in the checkout process contribute most to cart abandonment, and how can they be addressed to improve conversion rates?

- **Implementation:**

  - **Checkout Process Tracking:** Implemented in the Cart View.
  - **Data Collection:** Tracks user interactions during the checkout process.
  - **Analysis:** Identifies steps where users abandon the cart, allowing for targeted improvements.

### Business Question 4: How important is it for users to add a profile photo?

- **Implementation:**

  - **Profile Photo Tracking:** Implemented in the Profile View.
  - **Data Collection:** Records the frequency of profile photo additions or updates.
  - **Analysis:** Correlates profile photo updates with user engagement metrics such as session duration and activity frequency.

---

## 8. Placeholders for Images and Diagrams

Please replace the placeholders below with the actual images and diagrams.

### Screenshot of the Profile View

<img src="https://github.com/user-attachments/assets/5cb406f2-0c83-4229-836b-38d0f50773c7" alt="Profile View" width="250"/>

### Screenshot of the Product List View

<img src="https://github.com/user-attachments/assets/b75c444f-ba8d-44a4-af65-090694310e23" alt="Product List View" width="250"/>

### Screenshot of the Shopping Cart View

<img src="https://github.com/user-attachments/assets/38f78911-2a02-4ff5-84e1-29787a3c03b2" alt="Cart View" width="250"/>

### Checkout Process

<img src="https://github.com/user-attachments/assets/d60666d1-1160-4089-8f99-8eae79d1a1aa" alt="Checkout Process" width="250"/>

### Screenshot of the Product Detail View

<img src="https://github.com/user-attachments/assets/d146a867-2610-4a0c-99c6-8319ec3f1168" alt="Product Detail View" width="250"/>

### Screenshot of the Navigation Bar

<img src="https://github.com/user-attachments/assets/4d7e8c78-b72e-4246-8bf6-f1351c79d633" alt="Navigation Bar" width="250"/>

### Cart Abandonment Notification

<img src="https://github.com/user-attachments/assets/875c0e5b-76d4-4456-8a80-60086441a0e3" alt="Cart Abandonment Notification" width="250"/>

### Marketing Notification

<img src="https://github.com/user-attachments/assets/d7103b93-4264-4617-938c-9a640ed58228" alt="Marketing Notification" width="250"/>

### MVVM Structure Diagram

<img src="https://github.com/user-attachments/assets/a45b7ea3-4d3b-440a-90be-5ec111312b35" alt="MVVM Structure Diagram" width="500"/>

### Analysis Pipeline Diagram

<img src="https://github.com/user-attachments/assets/a8d7bb6c-8a87-44e6-a8a6-acdccf085549" alt="Analysis Pipeline Diagram" width="500"/>

### Screenshot of the Analytical Report

<img src="https://github.com/user-attachments/assets/eddcfe7c-c872-4896-bf78-c4ae77b2a1de" alt="Analytical Report 1" width="500"/>
<img src="https://github.com/user-attachments/assets/05f55fb2-dc0b-41ca-9f7e-2b53a99ee333" alt="Analytical Report 2" width="500"/>

---

## 9. Conclusion

This documentation provides a comprehensive overview of the features and architectural decisions made during Sprint 2 for the Ecostyle application. By implementing these functionalities and utilizing robust architectural patterns like MVVM, we aim to deliver a high-quality, maintainable, and scalable application that meets both user needs and business objectives.