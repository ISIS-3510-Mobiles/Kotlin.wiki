# Sprint 4 Wiki

Welcome to the Sprint 4 documentation of our mobile application project. This sprint focused on enhancing the app's functionality by implementing new features, optimizing performance, and improving user experience based on feedback from previous sprints. The following document provides a detailed overview of the deliverables, including the implemented features, business questions, optimization strategies, and design details.

---

## Table of Contents

1. [[Value Proposition](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#1-value-proposition)](1-value-proposition)
2. [[Micro-Optimization Strategies](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#2-micro-optimization-strategies)](2-micro-optimization-strategies)
   - [[2.1 First Micro-Optimization](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#21-first-micro-optimization-optimizing-the-checkout-process)](#21-first-micro-optimization-optimizing-the-checkout-process)
   - [[2.2 Second Micro-Optimization](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#22-second-micro-optimization)](#22-second-micro-optimization)
   - [[2.3 Third Micro-Optimization](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#23-third-micro-optimization)](#23-third-micro-optimization)
3. [[New Features Implemented](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#3-new-features-implemented)](#3-new-features-implemented)
   - [[3.1 Comments on Products (Felipe Rueda)](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#31-comments-on-products-felipe-rueda)](#31-comments-on-products-felipe-rueda)
   - [[3.2 Purchase and Sale History (Lina Ojeda)](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#32-purchase-and-sale-history-lina-ojeda)](#32-purchase-and-sale-history-lina-ojeda)
   - [[3.3 Subscription Management (Andrés Galvis)](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#33-subscription-management-andr%C3%A9s-galvis)](#33-subscription-management-andrés-galvis)
4. [[Views Implemented](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#4-views-implemented)](#4-views-implemented)
5. [[Business Questions](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#5-business-questions)](#5-business-questions)
6. [[Functionalities and Design Details](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#6-functionalities-and-design-details)](#6-functionalities-and-design-details)
   - [[6.1 Features Delivered](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#61-features-delivered)](#61-features-delivered)
   - [[6.2 Business Questions](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#62-business-questions)](#62-business-questions)
   - [[6.3 Eventual Connectivity Strategies](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#63-eventual-connectivity-strategies)](#63-eventual-connectivity-strategies)
   - [[6.4 Local Storage Strategies](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#64-local-storage-strategies)](#64-local-storage-strategies)
   - [[6.5 Multi-Threading Strategies](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#65-multi-threading-strategies)](#65-multi-threading-strategies)
   - [[6.6 Caching Strategies](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#66-caching-strategies)](#66-caching-strategies)
7. [[Conclusion](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#7-conclusion)](#7-conclusion)
8. [[Appendix](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#8-appendix)](#8-appendix)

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

![image](https://github.com/user-attachments/assets/cda34e92-9e9e-4878-8455-10f3f04e93f6)

![image](https://github.com/user-attachments/assets/c19f601e-8406-48cf-aec1-fbb0ef1fcb90)

![image](https://github.com/user-attachments/assets/8293290c-ac7e-4adb-a796-d53fe0fa9a4b)

### 2.1 First Micro-Optimization: Optimizing the Checkout Process

**Before Optimization:**

- The checkout process involved multiple network requests and heavy computations on the main thread, causing delays and unresponsiveness.

- **Profiling Results Before Optimization:**

  *[Placeholder for profiling tool screenshots and performance metrics]*

**Optimization Implementation:**

- **Code Snippet Before:**

  ```swift
  // Pseudocode for the initial checkout process
  func checkout() {
      let cartItems = getCartItems()
      for item in cartItems {
          processPayment(for: item)
          updateInventory(item)
      }
      showConfirmation()
  }
  ```

- We implemented multi-threading to offload network requests and computations to background threads.

- **Code Snippet After:**

  ```swift
  // Optimized checkout process using DispatchQueue
  func checkout() {
      let cartItems = getCartItems()
      DispatchQueue.global(qos: .userInitiated).async {
          for item in cartItems {
              self.processPayment(for: item)
              self.updateInventory(item)
          }
          DispatchQueue.main.async {
              self.showConfirmation()
          }
      }
  }
  ```

**After Optimization:**

- The app remains responsive during the checkout process, and users receive confirmation promptly.

- **Profiling Results After Optimization:**

  *[Placeholder for profiling tool screenshots and performance metrics]*

### 2.2 Second Micro-Optimization

*[Placeholder for future implementation]*

### 2.3 Third Micro-Optimization

*[Placeholder for future implementation]*

---

## 3. New Features Implemented

This sprint, we focused on implementing new features to enhance functionality and meet user needs.

### 3.1 Comments on Products (Felipe Rueda)

- **Description**: Users can now read and add comments on products within the app, fostering community engagement and providing valuable feedback to sellers.

- **Implementation Details**:

  - Added a comments section on the product detail page.
  - Implemented local storage and eventual connectivity strategies to handle offline scenarios.

### 3.2 Purchase and Sale History (Lina Ojeda)

- **Description**: Users have access to a real-time view of their purchased and sold items, improving their ability to track transactions and manage their activity within the app.

- **Implementation Details**:

  - Created separate views for purchase history and sale history.
  - Integrated with the backend to fetch transaction data and display updates in real-time.

### 3.3 Subscription Management (Andrés Galvis)

- **Description**: Introduced a subscription feature allowing users to manage their subscriptions, unlocking premium features and services.

- **Implementation Details**:

  - Developed a subscription management view.
  - Implemented caching and eventual connectivity strategies to ensure subscription data is accessible even when offline.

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

  - *[List features from Sprint 2]*

- **Sprint 3**:

  - *[List features from Sprint 3]*

- **Sprint 4**:

  - **Comments on Products** (Felipe Rueda)
  - **Purchase and Sale History** (Lina Ojeda)
  - **Subscription Management** (Andrés Galvis)

### 6.2 Business Questions

- **Sprint 2**:

  - *[List business questions from Sprint 2]*

- **Sprint 3**:

  - *[List business questions from Sprint 3]*

- **Sprint 4**:

  - See [[Section 5](https://chatgpt.com/c/674e5bb2-b8bc-8013-9e18-75cb63b47f90#5-business-questions)](#5-business-questions).

### 6.3 Eventual Connectivity Strategies

- **Comments Feature**:

  - When offline, user comments are stored locally and synchronized with Firebase when connectivity is restored.

- **Subscription Feature**:

  - Uses an online-first approach, checking Firebase for subscription status; falls back to cached data if offline.

### 6.4 Local Storage Strategies

- Implemented local storage for:

  - **Comments**: Stores unsent comments locally until they can be uploaded.
  - **Subscription Data**: Caches subscription information for offline access.

### 6.5 Multi-Threading Strategies

- Applied in the **Checkout Process** during micro-optimization to enhance performance and responsiveness.
- Background threads handle network requests and computations, keeping the main thread free for UI interactions.

### 6.6 Caching Strategies

- **Subscription Management**:

  - Caches subscription levels to allow access to subscription features when offline.

- **Product Data**:

  - Frequently accessed product information is cached to reduce load times.

---

## 7. Conclusion

In Sprint 4, we have successfully enhanced our mobile application by implementing new features, optimizing performance, and improving user experience. The introduction of comments, transaction histories, and subscription management adds significant value to our users. Our micro-optimization efforts have led to a more responsive and efficient app. We have also gathered valuable data through our new business questions, which will guide future development.

---

## 8. Appendix

*Additional resources, references, or supporting documents can be added here.*

---

**Notes:**

- Placeholders have been left in sections where future content (such as additional micro-optimizations and details from previous sprints) will be added.
- Screenshots, code snippets, and profiling results should be inserted where indicated to provide visual support and evidence of our implementations and optimizations.

---


