### Phase 1: Foundation (August 18, 2025 - August 21, 2025)
* **Goal:** Establish the core project structure, dependencies, and data management.
* **Milestones:**
     1. **GitHub Repository & Initial Setup:** Project repository created, members added, and initial Flutter project is pushed.
     2. **Data Models & Repository:** The `JeepneyRoute` and `JeepneyStop` data models are created. The `JeepneyRoutesRepository` is implemented to retrieve data from a local mock data source, ensuring offline functionality.


### Phase 2: Core Features (Start Date - End Date)
* **Goal:** Implement the primary UI features and connect them to the local data.
* **Milestones:**
     1. **Routes List Page Implementation:** A list view (`ListView.builder`) is implemented to display all available routes in a searchable list.
     2. **Jeepney Map Page & Highlighting Logic:** The `flutter_map` widget is integrated. The map is configured to display all routes and to visually highlight a specific route when it is selected from the list.
     3. **Navigation & State Management:** The `Provider` package is set up to handle the app's state. Tapping a route in the list passes the data back to the map page, which then updates automatically.


### Phase 3: Optional Challenge & Finalization (Start Date - End Date)
* **Goal:** Complete the optional challenge and polish the application for presentation.
* **Milestones:**
     1. **Route Recommendation Algorithm:** An algorithm is developed to suggest routes based on destination proximity.
     2. **UI/UX Enhancements & Bug Fixes:** The app is reviewed for visual consistency and usability. Final design improvements and bug fixes are implemented.
     3. **Final Documentation:** The project is prepared for the final presentation, including clear code comments and a final code review.
