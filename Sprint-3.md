## Sprint 3 Wiki

### Sprint Implementation Summary

This sprint focused on the following key requirements:

- *Multithreading Strategy*: Applied multithreading within repository and cart functionalities, enhancing response times and making interactions smoother, especially when handling cart items.
- *Local Storage Strategy*: Implemented local storage for cart and sale form data, ensuring any changes made offline are saved locally and synchronized once connectivity is restored.
- *Connectivity Strategy*: Integrated checks to maintain app reliability; users are prevented from making transactions or catalog updates without an internet connection, but offline entries are stored locally and updated automatically upon reconnection.
- *Business Question (BQ) Implementation*: Simplified the item listing process in response to user needs. A streamlined form minimizes the effort required to add items, aiming to increase the number of listings and improve user satisfaction.

---

### Team Contributions

#### Felipe Rueda’s Contributions

1. *Favorite Feature*: Users can now mark products as "Favorite," enhancing user engagement and ease of access to preferred items.
2. *Product Popularity Insights*: Implemented a feature that answers the question, "Which products have the most likes?" This provides users with a view of popular items.
3. *Local Storage Implementation*:
   - Stored product IDs for favorites locally, ensuring continuity between sessions.
   - Saved user session data (registration token and email), improving session reliability.
4. *Offline Detection for Authentication*:
   - Enabled the app to recognize lack of internet connectivity in registration and login views.
   - Users are notified about connection issues, preventing attempts to register or log in offline.

#### Lina Ojeda’s Contributions

1. *Item Catalog Optimization*:
   - Addressed the question, "Are there pain points in adding items to the catalog, and would a streamlined form help users list their items more easily?"
   - Focused on simplifying the item listing process, enhancing user experience by reducing friction and enabling a more accessible form for uploading items.

#### Andrés Galvis’s Contributions

1. *Caching Strategy Implementation*:
   - Answered the question, "Are there pain points in adding items to the catalog, and would a streamlined form help users list their items more easily?" by optimizing data retrieval and reducing loading times.
   - Implemented a caching solution to reduce the time needed for item data to load, thereby enhancing user engagement and increasing efficiency.

---

### Key Functionalities

#### Multithreading Strategy

A multithreading approach was implemented within the repository and cart functionalities. This optimization allows for faster responses and smoother handling of user interactions, notably in the cart module.

#### Local Storage Strategy

Data persistence has been established through local storage, allowing users to keep modifications in the cart or sale form, even without an internet connection. Once connectivity is restored, the saved data synchronizes, ensuring that no information is lost.

#### Connectivity Strategy

Connectivity checks have been incorporated into the app’s critical functions. If the user lacks an internet connection, they are prevented from:
- Modifying items in the cart,
- Proceeding with payments,
- Publishing new listings.

However, all data entered locally will sync once the connection is restored.

#### Business Question (BQ) – Catalog Listing

*Question*: "How can we make it easier for users to add items to the catalog?"

*Type*: Type 2 (Direct User Experience Improvement)

*Implementation*:
To improve the catalog listing experience, a streamlined and user-friendly form was created. This solution allows users to add items effortlessly, promoting a diverse and growing catalog while enhancing user satisfaction.

---

### Image & Video Documentation

Place images or videos demonstrating each feature, labeled as follows for easy reference:

- *Favorite Feature*: [Insert Image/Video]
- *Product Popularity Insights*: [Insert Image/Video]
- *Local Storage Implementation*: [Insert Image/Video]
- *Offline Detection for Authentication*: [Insert Image/Video]
- *Item Catalog Optimization*: [Insert Image/Video]
- *Caching Strategy*: [Insert Image/Video]
- *Multithreading Execution*: [Insert Image/Video]
- *Connectivity Checks in Key Areas*: [Insert Image/Video]
- *Business Question Impact on Catalog*: [Insert Image/Video]
