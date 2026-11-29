## User (`UserProfile`)

| Responsibilities | Collaborators |
|---|---|
| Hold the user's name, email, phone number, and optional profile photo. The profile editor submits contact changes and lets the user add, replace, or remove the photo. | `EditProfileScreen`, `ProfileViewModel`, `ProfileValidator`, `ProfileRepository` |
| Associate the signed-in account and trusted phone with its profile. Support the phone-only setup path. | `AccountFlow`, `AccountViewModel`, `AuthRepository`, `TrustedDevice`, `ProfileRepository` |
| Hold the active role, admin privileges, and phone notification preferences. An admin profile can access all three roles. | `Role`, `NotificationPrefs`, Entrant, Campsite Owner, Admin |
| Delete the user's own profile. Leave open waitlists and release eligible bookings during profile cleanup. | `ProfileViewModel`, `ProfileRepository`, `AuthRepository`, `LotteryRepository` |

The code represents all three roles using `UserProfile.activeRole` and `UserProfile.isAdmin`. The next three cards document their separate responsibilities and the Kotlin components that implement them.

## Entrant (`Role.ENTRANT`)

| Responsibilities | Collaborators |
|---|---|
| Search for campsites, see listing summaries, and open a listing from a result or promotional QR code. | `EntrantShell`, `SearchViewModel`, `CampsiteSearch`, `Campsite`, `ScanScreen`, `QrCodes` |
| Join an active lottery from campsite details or leave its waitlist when allowed. | `UserProfile`, `CampsiteDetailsScreen`, `CampsiteDetailsViewModel`, `Lottery`, `WaitlistEntry`, `LotteryRepository` |
| Receive a win or loss result and see it in the notification inbox. | `AppNotification`, `NotificationsScreen`, `NotificationsViewModel`, `LocalNotifier` |
| Choose a campsite and available dates after selection, or decline the spot. View active and past stays, cancel a booking, and download confirmation or cancellation receipts. | `BookDatesViewModel`, `EntrantBookingsViewModel`, `ReservationScreen`, `ReceiptCsv`, `LotteryRepository` |
| Read the app policies, acknowledge campsite rules before booking, and control phone notifications from the profile. | `PoliciesScreen`, `BookDatesViewModel`, `ProfileViewModel`, `NotificationPrefs` |
| Rate and review a campsite after booking a stay. Message the campsite owner about an eligible reservation (US 01.14.01). | `RatingPolicy`, `CampsiteDetailsViewModel`, `ReservationViewModel`, `ChatRules`, `ChatViewModel` |

## Campsite Owner (`Role.OWNER`)

| Responsibilities | Collaborators |
|---|---|
| Register a campsite, supply its listing details, and view or edit owned listings. | `UserProfile`, `OwnerShell`, `CampsiteFormViewModel`, `OwnerCampsitesViewModel`, `ManageCampsiteViewModel`, `CampsiteRepository` |
| View the promotional QR code for a registered campsite. | `Campsite`, `PublishedScreen`, `ManageCampsiteScreen`, `QrCodes` |
| Publish a lottery with registration dates, booking dates, and a winner count. Submit edits to an existing lottery for an owned campsite. | `UserProfile` (owner identity), `Campsite`, `Lottery`, `CreateLotteryViewModel`, `LotteryRepository`, `FirestoreEventsStore` |
| Set an optional waitlist capacity and list multiple campsites in one lottery. Invite other owners to join a shared lottery (US 02.04.08). | `CreateLotteryViewModel`, `OwnerLotteriesViewModel`, `LotteryInvites`, `LotteryRepository` |
| Inspect the waitlist, booked dates, and active and past stays for owned campsites. | `WaitlistViewModel`, `WaitlistEntry`, `OwnerBookingsViewModel`, `Reservation`, `LotteryRepository` |
| View cancelled reservations and reject reservations with a reason. Set campsite rules for entrants to acknowledge before confirming a stay. | `OwnerBookingsViewModel`, `LotteryRepository`, `CampsiteFormViewModel`, `BookDatesViewModel` |
| Notify entrants on a lottery's waitlist, review sent announcements, and message guests who are reserving an owned campsite (US 02.12.01). | `NotifyViewModel`, `InboxViewModel`, `OwnerBookingsScreen`, `ChatViewModel`, `SocialRepository` |

## Admin (`Role.ADMIN` and `UserProfile.isAdmin`)

| Responsibilities | Collaborators |
|---|---|
| Browse registered campsites and entrant and owner profiles. | `AdminShell`, `AdminCampsitesViewModel`, `AdminProfilesViewModel`, `CampsiteRepository`, `ProfileRepository` |
| Confirm removal of a registered campsite and display the outcome. | `UserProfile` (admin privileges), `AdminCampsiteScreen`, `AdminCampsiteViewModel`, `CampsiteRepository`, `FirestoreEventsStore` |
| Review and remove entrant or owner profiles that violate app policy. Browse and remove campsite and profile photos. | `AdminProfileDetailScreen`, `ProfileModerationViewModel`, `ProfileRepository`, `AdminImagesViewModel`, `CampsiteRepository` |
| Remove a campsite rating or its written review. Review notification logs and open read-only message histories (US 03.12.01). | `AdminCampsiteViewModel`, `AdminLogsViewModel`, `AdminChatLogScreen`, `SocialRepository` |
| Switch between administrator, campsite owner, and entrant using the same profile. | `UserProfile`, `ProfileViewModel`, `EventsApp`, `EntrantShell`, `OwnerShell`, `AdminShell` |

## Campsite (`Campsite`)

| Responsibilities | Collaborators |
|---|---|
| Hold the owner ID, name, location, amenities, maximum occupancy, map coordinates, optional image, tags, and rating summary. | `UserProfile`, `CampsiteRepository`, `CampsiteFormViewModel` |
| Supply listing data for summaries and detail views, and the ID used in the promotional link. | `CampsiteListCard`, `CampsiteDetailsScreen`, `QrCodes` |
| Associate a listing with the lotteries and reservations used for its waitlist and booked dates. | `Lottery`, `Reservation`, `LotteryRepository` |
| Hold the nightly price, stay limits, campsite rules, and cancellation policy used when an entrant books or cancels. | `CampsiteFormViewModel`, `BookDatesViewModel`, `ReservationViewModel`, `CancellationPolicy`, `ReceiptCsv` |

## Campsite Search (`CampsiteSearch` and `CampsiteFilter`)

| Responsibilities | Collaborators |
|---|---|
| Match listings against the entrant's search terms. Supply matching listings for the search screen to display. | `Campsite`, `SearchViewModel`, `SearchScreen` |
| Filter matching listings by location, stay dates, and number of guests, with optional price and amenity filters. | `SearchFilters`, `Campsite`, `Lottery`, `SearchViewModel` |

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
| Link campsite lotteries in the same group. Share settings through owner invitations and add the invited campsite when its owner accepts. | `LotteryInvite`, `LotteryInvites`, `CreateLotteryViewModel`, `OwnerLotteriesViewModel`, `LotteryRepository` |

## Waiting List (`WaitlistEntry` and `WaitlistPolicy`)

| Responsibilities | Collaborators |
|---|---|
| Record each entrant's membership and result. Check the registration window, duplicate membership, and optional capacity when processing joins and leaves. | `UserProfile`, `Lottery`, `CampsiteDetailsViewModel`, `LotteryRepository` |
| Supply the owner with current waitlist entries and the draw helper with eligible entries. | `WaitlistViewModel`, `LotteryRepository`, `LotteryDrawer` |

## Lottery Service (`LotteryDrawer`, `DrawScheduler`, and `BackgroundSync`)

| Responsibilities | Collaborators |
|---|---|
| Have `LotteryDrawer` select winners and prepare updated entries and a win or loss notification for each entrant. | `Lottery`, `WaitlistEntry`, `DrawResult`, `AppNotification` |
| Use `DrawScheduler` while the app is running and `BackgroundSyncWorker` for periodic Firebase checks to request due draws for the signed-in user's own lotteries. | `Clock`, `UserProfile`, `LotteryRepository` |
| Recheck whether a draw is still due before saving. The Firestore transaction commits the draw status, entry results, and notifications together. | `LotteryRepository`, `FirestoreEventsStore`, `LotteryDrawer` |
| Reoffer freed spots and expire unbooked wins during the app's scheduled checks. | `DrawScheduler`, `LotteryDrawer`, `WaitlistEntry`, `LotteryRepository` |

## Reservation (`Reservation`)

| Responsibilities | Collaborators |
|---|---|
| Supply the campsite, guest, and stay dates for the owner's booking calendar and reservation list. | `Campsite`, `WaitlistEntry`, `LotteryRepository`, `OwnerBookingsViewModel` |
| Distinguish active and past stays using the checkout date. | `OwnerBookingsViewModel`, `OwnerBookingsScreen`, `EntrantBookingsViewModel` |
| Confirm dates and party size after checking booking rules and the entrant's acknowledgement of campsite policies. For a grouped lottery, return the entrant's unused wins after a stay is confirmed. | `BookDatesViewModel`, `BookingPolicy`, `LotteryGroups`, `LotteryRepository` |
| Use the stored waitlist entry to represent a booked, cancelled, or rejected stay, including a rejection reason when supplied. Present booking and cancellation confirmations and provide CSV receipts. | `WaitlistEntry`, `ReservationScreen`, `BookingCancelledScreen`, `OwnerBookingsViewModel`, `ReceiptCsv`, `LotteryRepository` |

## Rating and Review (`Rating` and `RatingPolicy`)

| Responsibilities | Collaborators |
|---|---|
| Store an entrant's stars and optional written review together. Let an entrant with a booked win submit or update a rating and review (US 01.13.01 and US 01.13.02). | `Campsite`, `WaitlistEntry`, `RateDialog`, `CampsiteDetailsViewModel`, `ReservationViewModel`, `SocialRepository` |
| Update the campsite's rating average and count on submission or rating removal. When an admin removes only the review, clear its text and keep the stars (US 03.09.01 and US 03.10.01). | `AdminCampsiteViewModel`, `SocialRepository`, `FirestoreEventsStore`, `InMemoryEventsStore` |

## Notification (`AppNotification`)

| Responsibilities | Collaborators |
|---|---|
| Hold the recipient, type, text, timestamp, read status, and linked campsite for stored alerts such as lottery results and cancellation confirmations. | `UserProfile`, `LotteryDrawer`, `NotificationRepository` |
| Supply the stored results shown in the in-app inbox. | `NotificationRepository`, `NotificationsViewModel`, `NotificationsScreen` |
| Show stored alerts alongside conversation previews in the in-app notification list and count unread items on the bell. | `InboxRow`, `Chat`, `NotificationsViewModel`, `NotificationsScreen` |

## Notification Service (`LocalNotifier` and `BackgroundSync`)

| Responsibilities | Collaborators |
|---|---|
| Read stored result alerts in the foreground or during a background check. Apply the user's phone notification preferences and Android permission before posting. | `NotificationEffect`, `BackgroundSyncWorker`, `NotificationRepository`, `UserProfile`, `NotificationPrefs` |
| Track which unread alerts have already been shown on the phone to avoid repeat alerts. | `AppNotification`, Android notification manager |
| Build Android message alerts from recent unread conversations during foreground and scheduled background checks. Open the conversation when its notification is tapped. | `NotificationEffect`, `BackgroundSyncWorker`, `SocialRepository`, `Chat`, `OpenTappedChat` |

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
| Apply an authorized campsite removal. Notify affected entrants and remove the listing and its nested records in Firestore batches. | Admin, `CampsiteRepository`, `Campsite`, `Lottery`, `WaitlistEntry`, `CampsiteRemoval` |
| Store reservation changes and notices, profile and image updates, ratings, and conversation history. Apply the removal actions used by the administrator screens. | `LotteryRepository`, `ProfileRepository`, `CampsiteRepository`, `SocialRepository`, `Reservation`, `Rating`, `ChatMessage` |

## Messaging (`Chat`, `ChatMessage`, and `ChatRules`) · Wow factor

| Responsibilities | Collaborators |
|---|---|
| Hold one conversation for an entrant at a campsite, with messages, announcements, and unread counts for each side. Keep the same conversation across eligible reservations. | `UserProfile`, `Campsite`, `Lottery`, `ChatMessage`, `InboxRow` |
| Require a qualifying win at the campsite for two-way replies. Entrants in notice-only conversations can read and react to announcements while the reply composer is unavailable. | `ChatRules`, `WaitlistEntry`, `ChatViewModel`, `ChatScreen` |
| Send emoji-only messages or include emojis in text. Attach a gallery photo with an optional caption and open it full screen from the conversation. | `ChatScreen`, `ChatViewModel`, `ChatPhotoButton`, `MessagePhoto`, `PhotoViewer`, `ChatMessage` |
| Let participants add, change, or remove their own emoji reaction on a message or photo. Show the count for each reaction. | `ChatReactions`, `ChatViewModel`, `ReactionBar`, `ReactionPills`, `SocialRepository` |
| Send owner announcements to a selected waitlist audience and keep a sent history. | `Audience`, `Announcement`, `NotifyViewModel`, `InboxViewModel`, `SocialRepository` |
| Persist and observe chats and messages, and let admins review the message history. | `SocialRepository`, `FirestoreEventsStore`, `InboxViewModel`, `AdminLogsViewModel` |
| Update both participants' views in real time. Increase the recipient's unread count on a new message and clear it for the viewer when they open the conversation. | `ChatViewModel`, `FirestoreEventsStore`, `ChatScreen`, `InboxViewModel`, `InboxRow` |
| Show a tappable in-app banner for a new message in another conversation. Use scheduled checks for Android alerts about unread messages. | `NewMessageBannerHost`, `BackgroundSync`, `LocalNotifier`, `NotificationPrefs` |
