# Sprint 2 Documentation - Ecostyle App

Welcome to the Ecostyle app repository wiki. This document outlines the progress made during Sprint 2, detailing the implemented business questions, functionalities, analytics pipeline, architectural design, and the rationale behind our choices.

---

## Table of Contents

1. [Business Questions](#business-questions)
   - [Type and Rationale](#type-and-rationale)
2. [Implemented Functionalities](#implemented-functionalities)
3. [Analytics Stack/Pipeline](#analytics-stackpipeline)
4. [Architecture Description](#architecture-description)
   - [Architectural Diagrams](#architectural-diagrams)
   - [Patterns and Tactics](#patterns-and-tactics)
5. [Rationale for Architectural Design Choices](#rationale-for-architectural-design-choices)
6. [Placeholders for Images and Diagrams](#placeholders-for-images-and-diagrams)

---

## Business Questions

### Type and Rationale

We have selected the following Type 2 business questions to implement in this sprint:

1. **Which day of the week do users log the most hours on the app?**

   - **Type:** Type 2 (Descriptive Analytics)
   - **Rationale:** Understanding user engagement patterns helps optimize content delivery and app performance during peak times, enhancing user satisfaction and retention.

2. **How often do notifications directly lead to a purchase, and what factors influence whether users act on them?**

   - **Type:** Type 2 (Diagnostic Analytics)
   - **Rationale:** Analyzing the effectiveness of notifications allows us to refine marketing strategies, improve conversion rates, and tailor notifications to user preferences.

---

## Implemented Functionalities

In this sprint, we have implemented the following functionalities:

1. **User Authentication:**

   - Users can **register** and **log in** to the app, ensuring secure access to personalized features.
   - **Technology Used:** Firebase Authentication.

2. **Profile Customization:**

   - Users can personalize their profiles.
   - Utilizes the **camera sensor** to set and update profile pictures.
   - **Features:**
     - Update personal information (name, bio, etc.).
     - Capture or select a profile picture using the camera.

3. **Session Duration Tracking:**

   - Users can view their **session durations**, including the days of the week they are most active.
   - **Purpose:** Helps users monitor their app usage and promotes responsible engagement.

4. **Location Awareness:**

   - The app detects the **location** where users exit the app using the **location sensor**.
   - **Context-Aware Feature:** Enhances user experience by providing location-based content and recommendations.

5. **Implemented Views:**

   - **Profile View**
   - **Products List**
   - **Register**
   - **Login**
   - **Shopping Cart**
   - **Product Detail**

6. **Navigation Bar:**

   - A **navigation bar** has been implemented to facilitate seamless navigation between different views.

7. **Shopping Cart Functionality:**

   - Users can **add products to a cart**, view cart contents, and proceed to checkout.
   - **Features:**
     - Add to cart from product listings or product detail pages.
     - Update quantities or remove items in the cart.

8. **Notifications:**

   - The app can **send notifications** after a product is posted or when there are updates.
   - **Purpose:** Keeps users informed and engaged with new content and offers.

---

## Analytics Stack/Pipeline

To answer our business questions, we have designed an analytics pipeline using Firebase events.

### Overview

- **Data Collection:** User interaction events are collected using **Firebase Analytics**.
- **Data Storage:** Events are stored in **Firebase Firestore**.
- **Data Processing:** Events are processed to extract insights related to session durations and notification interactions.
- **Data Visualization:** Insights are visualized using Firebase's dashboard and custom reports.

### Pipeline Steps

1. **Event Tracking:**

   - **Session Events:** Track when users log in and log out to calculate session durations.
   - **Notification Events:** Track when notifications are sent, received, and interacted with.

2. **Data Storage:**

   - Store event data in **Firebase Firestore** for persistence and query capabilities.

3. **Data Processing:**

   - Use Firebase's analytics tools to aggregate data.
   - Analyze session durations to determine peak activity days.
   - Evaluate notification effectiveness by correlating notification interactions with purchase events.

4. **Reporting:**

   - Generate reports and dashboards within Firebase Analytics.
   - Create custom queries for deeper insights as needed.

### Placeholder for Pipeline Diagram

![Analytics Pipeline Diagram](path_to_pipeline_diagram.png)

---

## Architecture Description

Our solution is built using the **Model-View-ViewModel (MVVM)** architectural pattern, along with the **Repository** design pattern for data management.

### Architectural Diagrams

#### High-Level Architecture

![High-Level Architecture Diagram](path_to_high_level_architecture_diagram.png)

#### MVVM Structure

![MVVM Structure Diagram](path_to_mvvm_structure_diagram.png)

### Patterns and Tactics

1. **MVVM Architectural Pattern:**

   - **Model:** Manages the data and business logic.
   - **View:** Represents the UI components that display data and capture user input.
   - **ViewModel:** Acts as an intermediary between the Model and the View, handling data presentation and UI logic.

2. **Repository Design Pattern:**

   - Provides a consistent API for data access.
   - Abstracts the underlying data sources (e.g., Firebase Firestore), making it easier to manage data operations and swap data sources if necessary.

3. **Singleton Pattern:**

   - Ensures a class has only one instance and provides a global point of access.
   - Used for classes that manage shared resources, such as network clients or database connections.

4. **Observer Pattern:**

   - Enables objects (Observers) to be notified when the state of another object (Subject) changes.
   - Used for updating the UI in response to data changes.

5. **Dependency Injection:**

   - Allows a class to receive its dependencies from external sources rather than creating them internally.
   - Promotes decoupling and makes unit testing more manageable.

---

## Rationale for Architectural Design Choices

### MVVM Pattern

- **Maintainability:** Separating concerns reduces code complexity and makes the app easier to maintain.
- **Testability:** ViewModels can be unit tested without UI dependencies.
- **Scalability:** Facilitates adding new features and views with minimal impact on existing code.

### Repository Pattern

- **Data Abstraction:** Hides the details of data access, providing a clean API for data operations.
- **Flexibility:** Allows for easy integration of additional data sources or swapping out existing ones.

### Firebase Services

- **Real-Time Updates:** Firebase Firestore provides real-time data synchronization, essential for dynamic content like product listings.
- **Authentication and Security:** Firebase Authentication simplifies user management and secures access to data.
- **Scalability:** Firebase scales automatically to handle growing user bases and data loads.

### Use of Sensors

- **Camera Sensor:**

  - Enhances user engagement by allowing users to personalize their profiles with custom photos.
  - Encourages users to interact more deeply with the app.

- **Location Sensor:**

  - Provides context-aware features that can tailor content based on the user's location.
  - Enables future enhancements like location-based promotions or events.

### Smart Features

- **Notifications:**

  - Keep users informed about new products, promotions, or updates.
  - Analyzed to improve engagement strategies and increase conversion rates.

### User Authentication

- **Security:** Protects user data and ensures that only authorized users can access certain features.
- **Personalization:** Allows users to have personalized experiences and saves their preferences.

### External Services

- **Backend Integration:**

  - Using Firebase services offloads backend maintenance, allowing us to focus on app development.
  - Provides robust and reliable backend infrastructure.

---

## Placeholders for Images and Diagrams

Please replace the placeholders below with actual images and diagrams.

### Profile View Screenshot

![Profile View](https://github.com/user-attachments/assets/5cb406f2-0c83-4229-836b-38d0f50773c7)

### Products List View Screenshot

![image](https://github.com/user-attachments/assets/b75c444f-ba8d-44a4-af65-090694310e23)

### Shopping Cart View Screenshot

![image](https://github.com/user-attachments/assets/38f78911-2a02-4ff5-84e1-29787a3c03b2)

### Product Detail View Screenshot

![Product Detail View](path_to_product_detail_view_screenshot.png)

### Navigation Bar Screenshot

![image](https://github.com/user-attachments/assets/4d7e8c78-b72e-4246-8bf6-f1351c79d633)

### High-Level Architecture Diagram

![High-Level Architecture Diagram](path_to_high_level_architecture_diagram.png)

### MVVM Structure Diagram

![MVVM Structure Diagram](path_to_mvvm_structure_diagram.png)

### Analytics Pipeline Diagram

![Analytics Pipeline Diagram](path_to_pipeline_diagram.png)

### Analytics Report Screenshot

![Analytics Report](path_to_analytics_report_screenshot.png)

---

## Conclusion

This documentation provides a comprehensive overview of the features and architectural decisions made during Sprint 2 for the Ecostyle app. By implementing these functionalities and using robust architectural patterns, we aim to deliver a high-quality, maintainable, and scalable application that meets user needs and business goals.

---

*Note: Ensure that all placeholders for images and diagrams are replaced with the actual files when adding this documentation to the repository wiki.*