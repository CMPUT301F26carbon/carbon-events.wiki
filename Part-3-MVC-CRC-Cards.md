## MVC Design

These cards cover the [30 stories marked Yes for the halfway checkpoint](Part-3:-Product-Backlog). The cards use the app's Kotlin names and include separate cards for the three user roles. [Reviewed Kotlin source at `15f29a5`](https://github.com/CMPUT301F26carbon/carbon-events/tree/15f29a5cbf97053eb236f845d8dda1d37ab9bc4b/app/src/main/java/com/carbon/events)

| MVC layer | Kotlin components |
|---|---|
| **Model** | `UserProfile`, `TrustedDevice`, `Campsite`, `Lottery`, `WaitlistEntry`, `Reservation`, and `AppNotification` hold application data. `CampsiteSearch`, `CampsiteValidator`, `ProfileValidator`, `LotteryValidator`, `LotteryEditPolicy`, `WaitlistPolicy`, and `LotteryDrawer` implement rules and calculations. The repository interfaces and stores handle persistence and publish changes. |
| **View** | Compose functions display current state and forward user actions. Examples include `SearchScreen`, `CampsiteDetailsScreen`, `ScanScreen`, `EditProfileScreen`, `CampsiteFormScreen`, `CreateLotteryScreen`, `WaitlistScreen`, `OwnerBookingsScreen`, `NotificationsScreen`, `AdminCampsitesScreen`, and `AdminProfilesScreen`. |
| **Controller** | Android `ViewModel` classes such as `SearchViewModel`, `CampsiteDetailsViewModel`, `ProfileViewModel`, `CreateLotteryViewModel`, and `AdminCampsiteViewModel` handle screen events and call Model operations. Navigation callbacks handle screen changes. `DrawScheduler` and `BackgroundSyncWorker` handle scheduled events. |

A screen forwards an action to its controller. The controller calls the appropriate Model operation. Compose redraws when it receives updated state from the controller or an observed repository. `AppContainer` wires the components together, and `LocalNotifier` handles Android alert delivery.

## User (`UserProfile`)

| Responsibilities | Collaborators |
|---|---|
| Hold the user's name, email, and phone number. Persist contact changes submitted from the profile editor. | `EditProfileScreen`, `ProfileViewModel`, `ProfileValidator`, `ProfileRepository` |
| Associate the signed-in account and trusted phone with its profile. Support the phone-only setup path. | `AccountFlow`, `AccountViewModel`, `AuthRepository`, `TrustedDevice`, `ProfileRepository` |
| Hold the active role, admin privileges, and phone notification preferences. An admin profile can access all three roles. | `Role`, `NotificationPrefs`, Entrant, Campsite Owner, Admin |

The code represents all three roles using `UserProfile.activeRole` and `UserProfile.isAdmin`. The next three cards document their separate responsibilities and the Kotlin components that implement them.

## Entrant (`Role.ENTRANT`)

| Responsibilities | Collaborators |
|---|---|
| Search for campsites, see listing summaries, and open a listing from a result or promotional QR code. | `EntrantShell`, `SearchViewModel`, `CampsiteSearch`, `Campsite`, `ScanScreen`, `QrCodes` |
| Join an active lottery from campsite details or leave its waitlist when allowed. | `UserProfile`, `CampsiteDetailsScreen`, `CampsiteDetailsViewModel`, `Lottery`, `WaitlistEntry`, `LotteryRepository` |
| Receive a win or loss result and see it in the notification inbox. | `AppNotification`, `NotificationsScreen`, `NotificationsViewModel`, `LocalNotifier` |

## Campsite Owner (`Role.OWNER`)

| Responsibilities | Collaborators |
|---|---|
| Register a campsite, supply its listing details, and view or edit owned listings. | `UserProfile`, `OwnerShell`, `CampsiteFormViewModel`, `OwnerCampsitesViewModel`, `ManageCampsiteViewModel`, `CampsiteRepository` |
| View the promotional QR code for a registered campsite. | `Campsite`, `PublishedScreen`, `ManageCampsiteScreen`, `QrCodes` |
| Publish a lottery with registration dates, booking dates, and a winner count. Submit edits to an existing lottery for an owned campsite. | `UserProfile` (owner identity), `Campsite`, `Lottery`, `CreateLotteryViewModel`, `LotteryRepository`, `FirestoreEventsStore` |
| Inspect the waitlist, booked dates, and active and past stays for owned campsites. | `WaitlistViewModel`, `WaitlistEntry`, `OwnerBookingsViewModel`, `Reservation`, `LotteryRepository` |

## Admin (`Role.ADMIN` and `UserProfile.isAdmin`)

| Responsibilities | Collaborators |
|---|---|
| Browse registered campsites and entrant and owner profiles. | `AdminShell`, `AdminCampsitesViewModel`, `AdminProfilesViewModel`, `CampsiteRepository`, `ProfileRepository` |
| Confirm removal of a registered campsite and display the outcome. | `UserProfile` (admin privileges), `AdminCampsiteScreen`, `AdminCampsiteViewModel`, `CampsiteRepository`, `FirestoreEventsStore` |

## Campsite (`Campsite`)

| Responsibilities | Collaborators |
|---|---|
| Hold the owner ID, name, location, amenities, maximum occupancy, map coordinates, optional image, tags, and rating summary. | `UserProfile`, `CampsiteRepository`, `CampsiteFormViewModel` |
| Supply listing data for summaries and detail views, and the ID used in the promotional link. | `CampsiteListCard`, `CampsiteDetailsScreen`, `QrCodes` |
| Associate a listing with the lotteries and reservations used for its waitlist and booked dates. | `Lottery`, `Reservation`, `LotteryRepository` |

## Campsite Search (`CampsiteSearch`)

| Responsibilities | Collaborators |
|---|---|
| Match listings against the entrant's search terms. Supply matching listings for the search screen to display. | `Campsite`, `SearchViewModel`, `SearchScreen` |

## Promotional QR Code (`QrCodes`)

| Responsibilities | Collaborators |
|---|---|
| Build the promotional link using the campsite ID and pass its payload to the QR renderer. | `Campsite`, `QrCodeImage`, `PublishedScreen`, `ManageCampsiteScreen` |
| Extract the campsite ID from a recognized QR payload so the app can open its detail screen. | `ScanScreen`, `EntrantShell`, `CampsiteDetailsScreen` |

## Lottery (`Lottery`)

| Responsibilities | Collaborators |
|---|---|
| Hold the campsite and owner IDs, registration and booking periods, winner count, waitlist cap if set, and draw status. Determine whether registration is open or a draw is due. | `Campsite`, `UserProfile` (owner), `WaitlistEntry`, `LotteryDrawer` |
| Supply the settings for an owner edit (US 02.04.06). The signed-in owner submits changes through `CreateLotteryViewModel`. The database rereads the current lottery, checks the edit, and saves permitted fields under the same ID. Firestore rules authorize the owner or an admin to edit the settings. | `UserProfile` (owner identity), `CreateLotteryViewModel`, `LotteryValidator`, `LotteryEditPolicy`, `LotteryRepository`, `FirestoreEventsStore` |

## Waiting List (`WaitlistEntry` and `WaitlistPolicy`)

| Responsibilities | Collaborators |
|---|---|
| Record each entrant's membership and result. Check the registration window, duplicate membership, and optional capacity when processing joins and leaves. | `UserProfile`, `Lottery`, `CampsiteDetailsViewModel`, `LotteryRepository` |
| Supply the owner with current waitlist entries and the draw helper with eligible entries. | `WaitlistViewModel`, `LotteryRepository`, `LotteryDrawer` |

## Lottery Service (`LotteryDrawer`, `DrawScheduler`, and `BackgroundSync`)

| Responsibilities | Collaborators |
|---|---|
| Have `LotteryDrawer` select winners and prepare updated entries and a win or loss notification for each entrant. | `Lottery`, `WaitlistEntry`, `DrawResult`, `AppNotification` |
| Use `DrawScheduler` while the app is running and `BackgroundSyncWorker` for periodic Firebase checks to request due draws on an eligible owner's or admin's device. | `Clock`, `UserProfile`, `LotteryRepository` |
| Recheck whether a draw is still due before saving. The Firestore transaction commits the draw status, entry results, and notifications together. | `LotteryRepository`, `FirestoreEventsStore`, `LotteryDrawer` |

## Reservation (`Reservation`)

| Responsibilities | Collaborators |
|---|---|
| Supply the campsite, guest, and stay dates for the owner's booking calendar and reservation list. | `Campsite`, `WaitlistEntry`, `LotteryRepository`, `OwnerBookingsViewModel` |
| Distinguish active and past stays using the checkout date. | `OwnerBookingsViewModel`, `OwnerBookingsScreen` |

## Notification (`AppNotification`)

| Responsibilities | Collaborators |
|---|---|
| Hold the recipient, win or loss type, text, timestamp, read status, and linked campsite. | `UserProfile`, `LotteryDrawer`, `NotificationRepository` |
| Supply the stored results shown in the in-app inbox. | `NotificationRepository`, `NotificationsViewModel`, `NotificationsScreen` |

## Notification Service (`LocalNotifier` and `BackgroundSync`)

| Responsibilities | Collaborators |
|---|---|
| Read stored result alerts in the foreground or during a background check. Apply the user's phone notification preferences and Android permission before posting. | `NotificationEffect`, `BackgroundSyncWorker`, `NotificationRepository`, `UserProfile`, `NotificationPrefs` |
| Track which unread alerts have already been shown on the phone to avoid repeat alerts. | `AppNotification`, Android notification manager |

## Firebase Connection (`AppContainer` and `FirebaseAuthStore`)

| Responsibilities | Collaborators |
|---|---|
| Initialize or reuse Firebase and supply the app's authentication and data implementations. Use the in-memory implementations for builds without Firebase configuration. | `FirebaseAuthStore`, `FirestoreEventsStore`, `InMemoryAuth`, `InMemoryEventsStore` |
| Supply Firebase-backed authentication, including a phone-only session through anonymous sign-in. | `AuthRepository`, `AccountViewModel`, `AuthAccount` |

## Database (`FirestoreEventsStore` and `InMemoryEventsStore`)

| Responsibilities | Collaborators |
|---|---|
| Persist and observe profiles, trusted devices, campsite listings, and result alerts. Supply data for owner listings and admin browsing. | `UserProfile`, `TrustedDevice`, `Campsite`, `AppNotification`, `ProfileRepository`, `CampsiteRepository`, `NotificationRepository` |
| Load owner-scoped reservations and waitlists. Apply lottery edits, joins, leaves, and draw results to the stored records. | `LotteryRepository`, `Lottery`, `LotteryEditPolicy`, `WaitlistPolicy`, `LotteryDrawer`, `Reservation` |
| Apply an authorized campsite removal. The Firestore implementation removes the listing and its nested records in a batch. | Admin, `CampsiteRepository`, `Campsite`, `Lottery`, `WaitlistEntry` |

