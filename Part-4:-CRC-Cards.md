## User (`UserProfile`)

| Responsibilities | Collaborators |
|---|---|
| Hold the user's name, email, phone number, and optional profile photo. The profile editor submits contact changes and lets the user add, replace, or remove the photo. | `EditProfileScreen`, `ProfileViewModel`, `ProfileValidator`, `ProfileRepository` |
| Associate the signed-in account and trusted phone with its profile. Set up an account with an email address or phone number and a password. On an untrusted phone, offer to remember the session after sign-in. | `AccountFlow`, `AccountViewModel`, `SignInTrustScreen`, `PhoneLogin`, `AuthRepository`, `TrustedDevice`, `ProfileRepository` |
| Hold the active role, admin privileges, and phone notification preferences. An admin profile can access all three roles. | `Role`, `NotificationPrefs`, Entrant, Campsite Owner, Admin |
| Delete the user's own profile. Leave open waitlists and release eligible bookings during profile cleanup. | `ProfileViewModel`, `ProfileRepository`, `AuthRepository`, `LotteryRepository` |

## Entrant (`Role.ENTRANT`)

| Responsibilities | Collaborators |
|---|---|
| Search for campsites, see listing summaries, and open a listing from a result or promotional QR code. | `EntrantShell`, `SearchViewModel`, `CampsiteSearch`, `Campsite`, `ScanScreen`, `QrCodes` |
| Open an active or upcoming lottery from campsite details. On its lottery page, view the campsites and prices and join or leave the waitlist when allowed. | `CampsiteDetailsScreen`, `LotteryPageScreen`, `LotteryPageViewModel`, `LotteryGroups`, `LotteryRepository` |
| Receive a win or loss result and see it in the notification inbox. | `AppNotification`, `NotificationsScreen`, `NotificationsViewModel`, `LocalNotifier` |
| Choose a campsite and available dates after selection, or decline the spot. View active and past stays, cancel a booking, and download confirmation or cancellation receipts. | `BookDatesViewModel`, `EntrantBookingsViewModel`, `ReservationScreen`, `ReceiptCsv`, `LotteryRepository` |
| Read the app policies, acknowledge campsite rules before booking, and control phone notifications from the profile. | `PoliciesScreen`, `BookDatesViewModel`, `ProfileViewModel`, `NotificationPrefs` |
| Rate and review a campsite after booking a stay. Message the campsite owner about an eligible reservation (US 01.14.01). My Lotteries lets entrants choose an owner in a multi-campsite lottery before booking. | `RatingPolicy`, `CampsiteDetailsViewModel`, `ReservationViewModel`, `MyLotteriesScreen`, `MessageOwnerPickerScreen`, `ChatRules`, `ChatViewModel` |

## Campsite Owner (`Role.OWNER`)

| Responsibilities | Collaborators |
|---|---|
| Register a campsite, supply its listing details, and view or edit owned listings. | `UserProfile`, `OwnerShell`, `CampsiteFormViewModel`, `OwnerCampsitesViewModel`, `ManageCampsiteViewModel`, `CampsiteRepository` |
| View the promotional QR code for a registered campsite. | `Campsite`, `PublishedScreen`, `ManageCampsiteScreen`, `QrCodes` |
| Publish a named lottery with registration dates, booking dates, a winner count, and spots per night for each campsite. Submit edits to an existing lottery for an owned campsite. | `UserProfile` (owner identity), `Campsite`, `Lottery`, `CreateLotteryViewModel`, `LotteryRepository`, `FirestoreEventsStore` |
| Set an optional waitlist capacity and list multiple campsites in one lottery. Invite other owners to join a shared lottery (US 02.04.08). An invited owner can decline, defer, or accept and set the site's nightly spots. | `CreateLotteryViewModel`, `OwnerLotteriesViewModel`, `LotteryInvites`, `LotteryRepository` |
| Close open registration early as the host and request the draw. | `WaitlistScreen`, `WaitlistViewModel`, `LotteryClosing`, `LotteryRepository` |
| Inspect the waitlist, booked dates, and active and past stays for owned campsites. | `WaitlistViewModel`, `WaitlistEntry`, `OwnerBookingsViewModel`, `Reservation`, `LotteryRepository` |
| View cancelled reservations and reject reservations with a reason. Set campsite rules for entrants to acknowledge before confirming a stay. | `OwnerBookingsViewModel`, `LotteryRepository`, `CampsiteFormViewModel`, `BookDatesViewModel` |
| Notify entrants on a lottery's waitlist, review sent announcements, and message guests who are reserving an owned campsite (US 02.12.01). | `NotifyViewModel`, `InboxViewModel`, `OwnerBookingsScreen`, `ChatViewModel`, `SocialRepository` |

## Admin (`Role.ADMIN` and `UserProfile.isAdmin`)

| Responsibilities | Collaborators |
|---|---|
| Browse registered campsites and entrant and owner profiles. | `AdminShell`, `AdminCampsitesViewModel`, `AdminProfilesViewModel`, `CampsiteRepository`, `ProfileRepository` |
| Confirm removal of a registered campsite and display the outcome. | `UserProfile` (admin privileges), `AdminCampsiteScreen`, `AdminCampsiteViewModel`, `CampsiteRepository`, `FirestoreEventsStore` |
| Review and remove entrant or owner profiles that violate app policy. Browse and remove campsite and profile photos. | `AdminProfileDetailScreen`, `ProfileModerationViewModel`, `ProfileRepository`, `AdminImagesViewModel`, `CampsiteRepository` |
| Remove a campsite rating together with its written review. Review notification logs and open read-only message histories (US 03.12.01). | `AdminCampsiteViewModel`, `AdminLogsViewModel`, `AdminChatLogScreen`, `SocialRepository` |
| Switch between administrator, campsite owner, and entrant using the same profile. | `UserProfile`, `ProfileViewModel`, `EventsApp`, `EntrantShell`, `OwnerShell`, `AdminShell` |

## Lottery (`Lottery`)

| Responsibilities | Collaborators |
|---|---|
| Hold the lottery name, campsite, owner and host IDs, registration and booking periods, winner count, nightly spots, optional waitlist cap, and draw and early-closure state. Determine whether registration is open or a draw is due. | `Campsite`, `UserProfile` (owner), `WaitlistEntry`, `LotteryDrawer` |
| Supply the settings for an owner edit (US 02.04.06). The signed-in owner submits changes through `CreateLotteryViewModel`. `LotteryGroups` checks grouped edits, keeps dates fixed when other owners share the lottery, and saves permitted changes to the owner's records under their existing IDs. Firestore rules authorize owner and admin edits. | `UserProfile` (owner identity), `CreateLotteryViewModel`, `LotteryGroups`, `LotteryValidator`, `LotteryEditPolicy`, `StayPeriods`, `LotteryRepository`, `FirestoreEventsStore` |
| Link campsite lotteries in the same group. Share settings through owner invitations and add the invited campsite with its chosen nightly spots when its owner accepts. | `LotteryInvite`, `LotteryInvites`, `CreateLotteryViewModel`, `OwnerLotteriesViewModel`, `LotteryRepository` |

## Waiting List (`WaitlistEntry` and `WaitlistPolicy`)

| Responsibilities | Collaborators |
|---|---|
| Record each entrant's membership and result. Check the registration window and membership when joining or leaving, and apply the optional cap when joining. The lottery page requests the change for its campsite and attempts it for other campsites in the group. | `UserProfile`, `Lottery`, `LotteryPageViewModel`, `LotteryGroups`, `LotteryRepository` |
| Supply the owner with current waitlist entries and the draw helper with eligible entries. | `WaitlistViewModel`, `LotteryRepository`, `LotteryDrawer` |

## Lottery Service (`LotteryDrawer`, `DrawScheduler`, and `BackgroundSync`)

| Responsibilities | Collaborators |
|---|---|
| Have `LotteryDrawer` select winners and prepare updated entries and a win or loss notification for each entrant. | `Lottery`, `WaitlistEntry`, `DrawResult`, `AppNotification` |
| Use `DrawScheduler` while the app is running and `BackgroundSyncWorker` for periodic Firebase checks to request due draws for the signed-in user's own lotteries. | `Clock`, `UserProfile`, `LotteryRepository` |
| Recheck whether a draw is still due before saving. The Firestore transaction commits the draw status, entry results, and notifications together. | `LotteryRepository`, `FirestoreEventsStore`, `LotteryDrawer` |
| Reoffer freed spots and expire unbooked wins during the app's scheduled checks. | `DrawScheduler`, `LotteryDrawer`, `WaitlistEntry`, `LotteryRepository` |
| Close the host's open campsite waitlists on request. During foreground checks, follow an early closure for open campsites belonging to the signed-in owner. | `LotteryClosing`, `WaitlistViewModel`, `Lottery`, `LotteryRepository` |

## Reservation (`Reservation`)

| Responsibilities | Collaborators |
|---|---|
| Supply the campsite, guest, and stay dates for the owner's booking calendar and reservation list. | `Campsite`, `WaitlistEntry`, `LotteryRepository`, `OwnerBookingsViewModel` |
| Distinguish active and past stays using the checkout date. | `OwnerBookingsViewModel`, `OwnerBookingsScreen`, `EntrantBookingsViewModel` |
| Check dates against the lottery's nightly spots, then save the selected dates and party size after the entrant acknowledges campsite policies. For a grouped lottery, return the entrant's unused wins after a stay is confirmed. | `BookDatesViewModel`, `BookingPolicy`, `LotteryGroups`, `LotteryRepository` |
| Use the stored waitlist entry to represent a booked, cancelled, or rejected stay, including a rejection reason when supplied. Present booking and cancellation confirmations and provide CSV receipts. | `WaitlistEntry`, `ReservationScreen`, `BookingCancelledScreen`, `OwnerBookingsViewModel`, `ReceiptCsv`, `LotteryRepository` |

## Rating and Review (`Rating` and `RatingPolicy`)

| Responsibilities | Collaborators |
|---|---|
| Store an entrant's stars and written review together. The app requires both before an entrant with a booked win can submit or update them (US 01.13.01 and US 01.13.02). | `Campsite`, `WaitlistEntry`, `RateDialog`, `CampsiteDetailsViewModel`, `ReservationViewModel`, `SocialRepository` |
| Update the campsite's rating average and count on submission or removal. The admin screen removes the rating and its written review together (US 03.09.01 and US 03.10.01). | `AdminCampsiteViewModel`, `SocialRepository`, `FirestoreEventsStore`, `InMemoryEventsStore` |

## Notification (`AppNotification`)

| Responsibilities | Collaborators |
|---|---|
| Hold the recipient, type, text, timestamp, read status, and linked campsite for stored alerts such as lottery results and cancellation confirmations. | `UserProfile`, `LotteryDrawer`, `NotificationRepository` |
| Supply the stored results shown in the in-app inbox. | `NotificationRepository`, `NotificationsViewModel`, `NotificationsScreen` |
| Supply stored alerts for the notification list and bell alongside conversation previews. | `InboxRow`, `Chat`, `NotificationsViewModel`, `NotificationsScreen`, `buildInbox`, `bellBadge` |
| Carry booking updates for the campsite owner and the lottery's winners, with booked and remaining slots for that lottery. | `LotteryDrawer`, `Lottery`, `WaitlistEntry`, `FirestoreEventsStore`, `NotificationRepository` |

## Firebase Connection (`AppContainer` and `FirebaseAuthStore`)

| Responsibilities | Collaborators |
|---|---|
| Initialize or reuse Firebase and supply the app's authentication and data implementations. Use the in-memory implementations for builds without Firebase configuration. | `FirebaseAuthStore`, `FirestoreEventsStore`, `InMemoryAuth`, `InMemoryEventsStore` |
| Supply Firebase email and password authentication. `PhoneLogin` maps a phone number to an internal email address so the same authentication flow supports phone-number accounts. | `AuthRepository`, `AccountViewModel`, `AuthAccount`, `PhoneLogin` |

## Database (`FirestoreEventsStore` and `InMemoryEventsStore`)

| Responsibilities | Collaborators |
|---|---|
| Persist and observe profiles, trusted devices, campsite listings, and result alerts. Supply data for owner listings and admin browsing. | `UserProfile`, `TrustedDevice`, `Campsite`, `AppNotification`, `ProfileRepository`, `CampsiteRepository`, `NotificationRepository` |
| Load owner-scoped reservations and waitlists. Apply lottery edits, joins, leaves, and draw results to the stored records. | `LotteryRepository`, `Lottery`, `LotteryEditPolicy`, `WaitlistPolicy`, `LotteryDrawer`, `Reservation` |
| Apply an authorized campsite removal. Notify affected entrants and remove the listing and its nested records in Firestore batches. | Admin, `CampsiteRepository`, `Campsite`, `Lottery`, `WaitlistEntry`, `CampsiteRemoval` |
| Store reservation changes and notices, profile and image updates, ratings, and conversation history. Apply the removal actions used by the administrator screens. | `LotteryRepository`, `ProfileRepository`, `CampsiteRepository`, `SocialRepository`, `Reservation`, `Rating`, `ChatMessage` |
| Save invitation decisions and early registration closures. After a successful booking, prepare slot updates for the site's owner and winners. The Firestore store attempts to write those notices after committing the booking. | `LotteryRepository`, `LotteryInvite`, `LotteryInvites`, `LotteryDrawer`, `WaitlistEntry`, `AppNotification` |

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
| From My Lotteries, open the booked campsite's conversation or let an entrant choose a campsite owner in a multi-campsite lottery before booking. Use the same reply rules after opening the chat. | `MyLotteriesScreen`, `OwnerPickViewModel`, `MessageOwnerPickerScreen`, `EntrantShell`, `ChatRules` |
