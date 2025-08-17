**App Architecture:** We are following a simplified **Model-View-ViewModel (MVVM)** pattern.
* **Model:** The data layer, consisting of our `JeepneyRoute` and `JeepneyStop` classes and the `JeepneyRoutesRepository`.
* **View:** The UI layer, comprised of our `routes_list_page.dart` and` routes_map_page.dart` widgets.
* **ViewModel (State):** The logic that manages the UI state and interacts with the repository. This is handled by a state management approach (e.g., `setState` or a provider).

**File Structure:** We adopted a **feature-based file organization** to improve maintainability and scalability. This approach groups all related files for a specific feature into a single directory. The main folders are `lib/core` for shared services and `lib/features` for distinct application features.

**Dependencies:**
* `flutter_map:` _For displaying interactive maps._
* `latlong2:` _For handling geographic coordinates and distance calculations._
* `shared_preferences:` _For storing route data persistently on the device._