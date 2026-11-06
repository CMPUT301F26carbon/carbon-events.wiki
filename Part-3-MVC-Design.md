## MVC Design

The CRC cards in the table below cover the [30 stories marked Yes for the halfway checkpoint](Part-3:-Product-Backlog). The cards use the app's Kotlin names and include separate cards for the three user roles. [Reviewed Kotlin source at `15f29a5`](https://github.com/CMPUT301F26carbon/carbon-events/tree/15f29a5cbf97053eb236f845d8dda1d37ab9bc4b/app/src/main/java/com/carbon/events)

| MVC layer | Kotlin components |
|---|---|
| **Model** | `UserProfile`, `TrustedDevice`, `Campsite`, `Lottery`, `WaitlistEntry`, `Reservation`, and `AppNotification` hold application data. `CampsiteSearch`, `CampsiteValidator`, `ProfileValidator`, `LotteryValidator`, `LotteryEditPolicy`, `WaitlistPolicy`, and `LotteryDrawer` implement rules and calculations. The repository interfaces and stores handle persistence and publish changes. |
| **View** | Compose functions display current state and forward user actions. Examples include `SearchScreen`, `CampsiteDetailsScreen`, `ScanScreen`, `EditProfileScreen`, `CampsiteFormScreen`, `CreateLotteryScreen`, `WaitlistScreen`, `OwnerBookingsScreen`, `NotificationsScreen`, `AdminCampsitesScreen`, and `AdminProfilesScreen`. |
| **Controller** | Android `ViewModel` classes such as `SearchViewModel`, `CampsiteDetailsViewModel`, `ProfileViewModel`, `CreateLotteryViewModel`, and `AdminCampsiteViewModel` handle screen events and call Model operations. Navigation callbacks handle screen changes. `DrawScheduler` and `BackgroundSyncWorker` handle scheduled events. |

A screen forwards an action to its controller. The controller calls the appropriate Model operation. Compose redraws when it receives updated state from the controller or an observed repository. `AppContainer` wires the components together, and `LocalNotifier` handles Android alert delivery.

