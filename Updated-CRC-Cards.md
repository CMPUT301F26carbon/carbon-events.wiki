# Part 3 — CRC Cards

These Class–Responsibility–Collaborator cards describe the Carbon Events design at the halfway checkpoint. A collaborator is the role, model, or service that helps carry out the responsibility in that row. The role and service cards use design names, with their Kotlin counterparts listed below.

## Account and roles

### User

| Responsibilities | Collaborators |
|---|---|
| Maintain the account’s profile, contact details, and profile photo. | Image, Database |
| Associate the account with an authenticated session and trusted phones. | FirebaseConnectionService, Database |
| Keep the active role and the set of roles the account may use. | Entrant, CampsiteOwner, Admin |
| Set preferences for lottery results, booking updates, and other alerts. | NotificationService, Database |

### Entrant

| Responsibilities | Collaborators |
|---|---|
| Discover campsites by searching, filtering, or opening a promotional QR code. | CampsiteSearch, Campsite, QRCode |
| Join or leave an eligible lottery and view its outcome. | Lottery, WaitingList, Notification |
| Accept campsite rules and reserve available dates after being selected, or decline the spot. | Lottery, Reservation, Campsite, Database |
| View booking history, cancel an eligible reservation, and rate a campsite after a stay. | Reservation, Rating, Database |
| Contact the owner when eligible and view their announcements. | CampsiteOwner, Message, WaitingList |

### CampsiteOwner

| Responsibilities | Collaborators |
|---|---|
| Register and maintain owned campsites, including availability, amenities, photos, and promotional codes. | User, Campsite, Image, QRCode, Database |
| Publish a lottery and request changes to its registration dates, booking dates, winner count, or waitlist cap. | User, Campsite, Lottery, LotteryService, Database |
| Inspect a lottery’s waitlist and draw results. | Lottery, WaitingList, LotteryService |
| View booked dates and active or past stays, and manage reservations for owned campsites. | Campsite, Reservation, Database |
| Send announcements to entrants and exchange messages with eligible guests. | WaitingList, NotificationService, Message |

### Admin

| Responsibilities | Collaborators |
|---|---|
| Browse campsite listings, entrant and owner profiles, and uploaded images. | Campsite, User, Image, Database |
| Moderate listings, profiles, and images. When an owner is removed, apply the corresponding cleanup to their listings and dependent records. | User, CampsiteOwner, Campsite, Lottery, Image, Database |
| Review notification and message history for moderation. | Notification, Message, Database |
| Choose an authorized role when acting as an entrant or campsite owner. | User, Entrant, CampsiteOwner |

## Campsites, lotteries, and bookings

### Campsite

| Responsibilities | Collaborators |
|---|---|
| Hold listing details, map location, occupancy, price, amenities, tags, policies, and a reference to the owner. | CampsiteOwner, Image |
| Supply listing details and rating information to discovery screens. | CampsiteSearch, Rating |
| Supply availability and campsite details for lotteries and stays. | Lottery, Reservation |
| Supply the listing identifier used by the promotional code. | QRCode |

### CampsiteSearch

| Responsibilities | Collaborators |
|---|---|
| Match listings by keyword and apply selected location, date, and guest filters. | Campsite, Lottery, Database |
| Present matching campsite summaries and open the selected listing. | Entrant, Campsite |

### Lottery

| Responsibilities | Collaborators |
|---|---|
| Hold the campsite association, owner, registration and booking periods, winner count, cap, and draw status. | Campsite, CampsiteOwner, WaitingList |
| Provide the current state used to validate joins, edits, draws, and reservations. | WaitingList, LotteryService, Reservation |
| Accept a permitted owner edit and persist the updated settings under the existing lottery ID. | CampsiteOwner, User, LotteryService, Database |
| Record the outcome of the draw and support offering a released spot to another entrant. | LotteryService, WaitingList, Reservation |

### WaitingList

| Responsibilities | Collaborators |
|---|---|
| Track one entry per entrant and apply the registration window and capacity rules when entries change. | Entrant, Lottery, Database |
| Give the owner the entries and their current statuses. | CampsiteOwner, Database |
| Supply eligible entries for the draw and retain selection, decline, and booking status. | LotteryService, Reservation |

### Reservation

| Responsibilities | Collaborators |
|---|---|
| Record the selected entrant, campsite, stay dates, party size, and acceptance of campsite rules. | Entrant, Campsite, Lottery, WaitingList |
| Check that the selected dates can be booked and persist the reservation. | Lottery, WaitingList, Database |
| Show active and past stays, handle cancellation or rejection, and supply booking details for CSV export. | Entrant, CampsiteOwner, Database |
| Make a released spot available again and generate the applicable booking update. | LotteryService, NotificationService |

## Communication and media

### Notification

| Responsibilities | Collaborators |
|---|---|
| Represent an alert with a recipient, type, message, timestamp, and read status. | User, NotificationService |
| Carry the campsite or lottery reference needed to open the relevant screen. | Campsite, Lottery |
| Support the in-app inbox and the admin’s notification log. | Admin, Database |

### Message

| Responsibilities | Collaborators |
|---|---|
| Store the sender, conversation, message text, and send time. | Entrant, CampsiteOwner, Database |
| Associate conversations with a campsite and entrant, and check lottery eligibility when sending replies. | Campsite, WaitingList, Database |
| Distinguish an owner’s announcement from a conversation reply and retain history for moderation. | CampsiteOwner, NotificationService, Admin, Database |

### Rating

| Responsibilities | Collaborators |
|---|---|
| Record an eligible entrant’s star rating for a campsite after a stay. | Entrant, Reservation, Campsite, Database |
| Supply the values used to display the campsite’s aggregate rating. | Campsite, Database |

### Image

| Responsibilities | Collaborators |
|---|---|
| Supply the image used by a profile or campsite promotion. | User, Campsite, Database |
| Associate the image with the record an authorized user can update or an admin can remove. | User, CampsiteOwner, Admin, Database |

### QRCode

| Responsibilities | Collaborators |
|---|---|
| Encode the campsite identifier in a promotional link. | Campsite, CampsiteOwner |
| Validate a scanned link and resolve it to the campsite details. | Entrant, Campsite, Database |

## Services and persistence

### LotteryService

| Responsibilities | Collaborators |
|---|---|
| Validate proposed registration and booking periods, winner count, and waitlist cap. Check edits against the latest lottery state. | CampsiteOwner, Lottery, WaitingList, Database |
| Check when draws are due, select winners from eligible entries, and prepare results. | Lottery, WaitingList |
| Commit the draw, entry updates, and result alerts together. Recheck that the draw is still due before committing. | Lottery, WaitingList, NotificationService, Database |
| Offer released spots to eligible entrants when the lottery allows it. | Reservation, WaitingList, NotificationService, Database |

### NotificationService

| Responsibilities | Collaborators |
|---|---|
| Turn lottery outcomes, reservation events, and announcements into alerts for the appropriate recipients. | LotteryService, Reservation, CampsiteOwner, WaitingList, Notification |
| Store and retrieve alerts for the inbox and moderation logs. | Notification, Admin, Database |
| Apply notification preferences and Android permission when posting phone alerts. Check for new alerts while the app runs and during scheduled background work. | User, Notification, Message, Database |

### FirebaseConnectionService

| Responsibilities | Collaborators |
|---|---|
| Initialize Firebase Authentication and Firestore when the build has Firebase configuration. | User, Database |
| Provide authenticated sessions for phone-only and email/password accounts. | User, Database |
| Supply an in-memory store when running the offline build or tests. | Database |

### Database

| Responsibilities | Collaborators |
|---|---|
| Persist profiles and trusted-device links, and provide profile data for the signed-in account. | User, FirebaseConnectionService |
| Query listings, waitlists, and bookings scoped to the relevant owner, entrant, or campsite. | Campsite, CampsiteSearch, CampsiteOwner, Lottery, WaitingList, Reservation |
| Apply permitted lottery updates and commit draw and booking changes consistently. | CampsiteOwner, Lottery, LotteryService, WaitingList, Reservation |
| Store and observe alerts, messages, ratings, and image data. | NotificationService, Notification, Message, Rating, Image |
| Provide moderation queries and apply authorized removals and dependent-record cleanup. | Admin, User, Campsite, Lottery, Image |

## Example — the owner edits a lottery (US 02.04.06)

1. The **CampsiteOwner** opens an existing **Lottery** for a campsite they own. Their authenticated **User** supplies the owner identity.
2. The owner changes the dates or settings. **LotteryService** validates the input and checks the proposed edit against the current lottery state.
3. **Database** rereads the lottery in a transaction, applies the edit policy to that version, and saves the allowed fields under the existing ID. Firestore rules enforce ownership or admin permission.
4. The owner sees the saved settings or an explanation of why the update was rejected.

## How the cards map to the Kotlin project

| CRC card | Kotlin implementation |
|---|---|
| User | `UserProfile`, `AuthAccount`, `TrustedDevice`, and `ProfileViewModel` |
| Entrant, CampsiteOwner, Admin | Separate role responsibilities implemented with `UserProfile.activeRole`, `isAdmin`, and the entrant, owner, and admin screens and view models. A shared profile allows an admin to use another role with the same account. |
| LotteryService | `LotteryValidator` and `LotteryEditPolicy` validate changes. `LotteryDrawer` selects winners, `DrawScheduler` and `BackgroundSync` trigger due work, and `LotteryRepository` saves changes. |
| Notification and NotificationService | `AppNotification`, `NotificationPrefs`, `NotificationRepository`, `LocalNotifier`, and `BackgroundSync` |
| FirebaseConnectionService and Database | `AppContainer` configures the app’s dependencies. `FirebaseAuthStore` supplies authentication. Repository interfaces are backed by `FirestoreEventsStore` or `InMemoryEventsStore`. |
| WaitingList, Message, Image, QRCode | `WaitlistEntry` and `WaitlistPolicy`, `Chat` and `ChatMessage`, campsite and profile image fields, and `QrCodes` and `PromoLinks`, respectively. |

Background draws depend on an eligible signed-in owner or admin device running scheduled work. The cards describe responsibilities across the product backlog. The halfway backlog records which stories are selected for the checkpoint.

[Part 3 backlog](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-Product-Backlog) · [Kotlin source reviewed](https://github.com/CMPUT301F26carbon/carbon-events/tree/9caee08/app/src/main/java/com/carbon/events) · [Lottery edit issue](https://github.com/CMPUT301F26carbon/carbon-events/issues/38)
