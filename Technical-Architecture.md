**App Architecture:** We are following a simplified **Model-View-ViewModel (MVVM)** pattern keep our code organized and easy to maintain.
* **Model:** The data layer, consisting of our `JeepneyRoute` and `JeepneyStop` classes and the `JeepneyRoutesRepository`.
* **View:** The UI layer, comprised of our `routes_list_page.dart` and` routes_map_page.dart` widgets.
* **ViewModel (State):** The logic that manages the UI state and interacts with the repository. This is handled by a state management approach using the `Provider` package.

**File Structure:** We adopted a **feature-based file organization** to improve maintainability and scalability. This approach groups all related files for a specific feature into a single directory. The main folders are `lib/data` for all data-related classes and `lib/features` for distinct application features.

**Dependencies:**
* `flutter_map:` _For displaying interactive maps._
* `latlong2:` _For handling geographic coordinates and distance calculations._
* `shared_preferences:` _For storing route data persistently on the device._
* `provider`: For managing the app's state and passing data between screens.