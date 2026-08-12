# Todoey 📝

A modern, colorful, and fully offline task management iOS application featuring relational local databases, dynamic UI coloring, and custom swipe-to-delete gestures.

## 📌 Executive Summary
Todoey is a robust productivity application built to demonstrate advanced on-device data persistence and optimized user experience. It leverages Apple's native Core Data framework for secure, offline relational data management and integrates fluid UI gestures with dynamic color calculation, encapsulated within a strict MVC architectural pattern.

## 🛠 Technical Architecture & Core Competencies

*   **Offline First & Relational Database (Core Data):** Implemented a one-to-many object graph with strict inverse relationships between `Category` and `Item` entities, enabling rapid, zero-latency data fetching and persistent storage without network requirements.
*   **Advanced Querying (NSPredicate):** Engineered real-time, case-insensitive, and diacritic-insensitive search mechanics directly at the SQLite level using `NSPredicate` and `NSCompoundPredicate` within `NSFetchRequest`.
*   **Dynamic UI & Color Theory (ChameleonFramework):** Programmatically generated hierarchical color gradients based on row indexing (`darken(byPercentage:)`) and automatically calculated accessible contrast colors for optimal text readability.
*   **Custom Gestures (SwipeCellKit):** Integrated fluid, interactive, and destructive swipe-to-delete mechanics across table views by conforming to `SwipeTableViewCellDelegate`.
*   **Architectural Reusability (OOP):** Centralized gesture delegation and UI logic through subclassing a custom parent controller (`SwipeViewController`) to enforce the DRY (Don't Repeat Yourself) principle, keeping child controllers clean and focused on data manipulation.
*   **Dependency Management:** Utilized CocoaPods to seamlessly integrate third-party frameworks, with a strictly configured `.gitignore` to keep the repository clean of heavy dependency files.

## 👨‍💻 Developer Insight
Transitioning from cloud-based databases to local persistence required a deep dive into the Core Data stack. The primary challenge was maintaining the integrity of the object graph while executing complex relational queries—such as filtering items by both their parent category and a dynamic search string simultaneously. By leveraging `NSCompoundPredicate` and centralizing the `viewContext` save/fetch operations, along with abstracting UI logic into parent classes, Todoey achieves a highly responsive, memory-safe, and offline-first native experience.
