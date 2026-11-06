## MVC Design

The table below maps the app's Kotlin classes to the Model, View, and Controller layers for the [30 stories marked Yes for the halfway checkpoint](Part-3:-Product-Backlog). The same names are used in [Part 3: CRC Cards](Part-3:-CRC-Cards), which has separate cards for the three user roles.

| MVC layer | Kotlin components |
|---|---|
| **Model** | `UserProfile`, `TrustedDevice`, `Campsite`, `Lottery`, `WaitlistEntry`, `Reservation`, and `AppNotification` hold application data. `CampsiteSearch`, `CampsiteValidator`, `ProfileValidator`, `LotteryValidator`, `LotteryEditPolicy`, `WaitlistPolicy`, and `LotteryDrawer` implement rules and calculations. The repository interfaces and stores handle persistence and publish changes. |
| **View** | Compose functions display current state and forward user actions. Examples include `SearchScreen`, `CampsiteDetailsScreen`, `ScanScreen`, `EditProfileScreen`, `CampsiteFormScreen`, `CreateLotteryScreen`, `WaitlistScreen`, `OwnerBookingsScreen`, `NotificationsScreen`, `AdminCampsitesScreen`, and `AdminProfilesScreen`. |
| **Controller** | Android `ViewModel` classes such as `SearchViewModel`, `CampsiteDetailsViewModel`, `ProfileViewModel`, `CreateLotteryViewModel`, and `AdminCampsiteViewModel` handle screen events and call Model operations. Navigation callbacks handle screen changes. `DrawScheduler` and `BackgroundSyncWorker` handle scheduled events. |

A screen forwards an action to its controller. The controller calls the appropriate Model operation. Compose redraws when it receives updated state from the controller or an observed repository. `AppContainer` wires the components together, and `LocalNotifier` handles Android alert delivery.

