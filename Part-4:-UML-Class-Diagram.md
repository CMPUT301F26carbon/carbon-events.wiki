<head></head><h1 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">carbon-events: UML Class Diagrams (Part 4)</h1><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">These diagrams are drawn from the code on<span class="Apple-converted-space"> </span><code>master</code><span class="Apple-converted-space"> </span>for Part 4. The editable source is<span class="Apple-converted-space"> </span><code>carbon-events-uml.drawio</code>: open it at<a href="https://app.diagrams.net/">app.diagrams.net</a>, edit the page you need, then use<span class="Apple-converted-space"> </span><strong>File &gt; Export as &gt; PNG</strong><span class="Apple-converted-space"> </span>to replace the matching image below.</p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">The design follows<span class="Apple-converted-space"> </span><strong>MVC</strong>:</p>
MVC part | In our code | Diagram
-- | -- | --
Model («Entity») | Data classes in data/Models.kt, data/SocialData.kt and domain/LotteryInvites.kt, the repositories and stores in data/, AppContainer and the rules in domain/ | 1, 2, 4 and 5
View («Boundary») | MainActivity and the Jetpack Compose screens in ui/ | 3 and 5
Controller («Control») | One ViewModel per screen in ui/ | 3

# carbon-events: UML Class Diagrams (Part 4)

These diagrams are drawn from the code on `master` for Part 4. The editable source is `carbon-events-uml.drawio`: open it at
[[app.diagrams.net](https://app.diagrams.net/)](https://app.diagrams.net), edit the page you need, then use
**File > Export as > PNG** to replace the matching image below.

The design follows **MVC**:

| MVC part | In our code | Diagram |
|---|---|---|
| Model («Entity») | Data classes in `data/Models.kt`, `data/SocialData.kt` and `domain/LotteryInvites.kt`, the repositories and stores in `data/`, `AppContainer` and the rules in `domain/` | 1, 2, 4 and 5 |
| View («Boundary») | `MainActivity` and the Jetpack Compose screens in `ui/` | 3 and 5 |
| Controller («Control») | One `ViewModel` per screen in `ui/` | 3 |

## Diagram 1: [Model classes](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-1-model.png?raw=true)

![Model classes](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-1-model.png?raw=true)

- Most lines come from an ID field in the code (for example `Campsite.ownerId`); "follows" comes from each campsite's followers list.
- The diagrams show key attributes and methods: private implementation fields, display-only helpers and test-only classes are left out.
- Filled diamonds show data stored inside its parent (how `FirestoreEventsStore` nests collections, and `prefs` inside each profile). Deleting a campsite or a profile also deletes what is stored inside it.
- A `Reservation` is not stored on its own. It is built from a winner's `WaitlistEntry` by `toReservation()`.
- New in Part 4: one lottery over several campsites. Each campsite gets its own `Lottery`, and they share `groupId` and `name`; `hostId` is the owner who created it. A `LotteryInvite` asks another owner's campsite to join, and accepting adds its `Lottery` to the group.

## Diagram 2: [Data layer](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-2-data-layer.png?raw=true)

![Data layer](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-2-data-layer.png?raw=true)

- Controllers reach data only through `AppContainer`. In the app it holds `FirestoreEventsStore` and
  `FirebaseAuthStore`; tests use `InMemoryEventsStore` and `InMemoryAuth`.
- Every `observe...()` method returns a `Flow` that sends each change, which is how the model updates
  the screens (Observer pattern).
- `BackgroundSync` does not use `AppContainer`: `BackgroundSyncWorker` makes its own `FirestoreEventsStore`.
- `DrawScheduler` checks the signed-in person's own lotteries every 15 seconds while the app is open: due draws,
  shared lotteries their host closed, and every 5 minutes winners who did not book in time. `BackgroundSync`
  runs due draws every 15 minutes through WorkManager while the app is closed.
- `PhoneLogin` lets an account made with a phone number sign in. `LoadErrors` reports a live read that still fails after its retries, so the app can show a Try again banner.

## Diagram 3: [MVC controllers](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-3-mvc-controllers.png?raw=true) and screens

![MVC controllers](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-3-mvc-controllers.png?raw=true)

- Each «Boundary» screen sends user input to its «Control» `ViewModel`.
- Every controller is a `ViewModel` and gets its data from `AppContainer` (the `-container: AppContainer` attribute, or a constructor parameter).
- Each controller exposes public `StateFlow` properties (usually one named `state`) that its screen redraws from.
- Methods that only change a screen's form state (for example `onName`, `setStart`, `attachPhoto`) are left out of the boxes.
- New in Part 4: `LotteryPageViewModel` (joining and leaving a lottery over several campsites) and `OwnerPickViewModel` (choosing which owner to message).

## Diagram 4: [Domain rules](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-4-domain-rules.png?raw=true) the stores use

![Domain rules](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-4-domain-rules.png?raw=true)

- Both stores call the same rule objects, so the app and the tests follow identical logic.
- `WaitlistPolicy` and `BookingPolicy` return an error (or `null` when allowed); the store then throws the matching exception.
  `LotteryEditPolicy`, `LotteryInvites.checkAccept()`, `StayPeriods` and `LotteryClosing` give a message, thrown as `LotteryEditException`.
- `LotteryGroups` joins or leaves every campsite of a shared lottery at once, `LotteryClosing` closes it early, and
  `StayPeriods` keeps the spots a night within each campsite's size.

## Diagram 5: Rules used by controllers and screens, and the app entry point

![[Screen rules and app entry](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-5-screen-rules-and-app-entry.png?raw=true)](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-5-screen-rules-and-app-entry.png?raw=true)

- Each arrow from a controller shows a rule object it uses.
- `MainActivity` sets up `AppContainer`, passes deep links to `PromoLinks` (which reads them with `QrCodes`),
  passes notification taps to `NotificationTaps`, and shows `EventsApp`, which gives every screen an `AppSession`.
- `ReceiptCsv` builds the downloadable CSV receipts.

## Notation

| Symbol | Meaning |
|---|---|
| `+` / `-` / `#` | public / private / protected |
| Solid line, hollow triangle | inheritance (is a) |
| Dashed line, hollow triangle | implements an interface |
| Filled diamond | composition (strong has a) |
| Hollow diamond | aggregation (weak has a, can be shared) |
| Plain line with numbers at both ends | association with multiplicities |
| Open arrow | navigability: the class at the tail uses or holds the one at the head |
| «enumeration» | Kotlin `enum class` |
| «object» | Kotlin `object` (one shared instance) |
| Plain rectangle with text | note |
| Class box with empty compartments | shown in full on another diagram, a library class, or a Compose function |<head></head><h1 style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">carbon-events: UML Class Diagrams (Part 4)</h1><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">These diagrams are drawn from the code on<span class="Apple-converted-space"> </span><code>master</code><span class="Apple-converted-space"> </span>for Part 4. The editable source is<span class="Apple-converted-space"> </span><code>carbon-events-uml.drawio</code>: open it at<a href="https://app.diagrams.net/">app.diagrams.net</a>, edit the page you need, then use<span class="Apple-converted-space"> </span><strong>File &gt; Export as &gt; PNG</strong><span class="Apple-converted-space"> </span>to replace the matching image below.</p><p style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;">The design follows<span class="Apple-converted-space"> </span><strong>MVC</strong>:</p>
MVC part | In our code | Diagram
-- | -- | --
Model («Entity») | Data classes in data/Models.kt, data/SocialData.kt and domain/LotteryInvites.kt, the repositories and stores in data/, AppContainer and the rules in domain/ | 1, 2, 4 and 5
View («Boundary») | MainActivity and the Jetpack Compose screens in ui/ | 3 and 5
Controller («Control») | One ViewModel per screen in ui/ | 3

# carbon-events: UML Class Diagrams (Part 4)

These diagrams are drawn from the code on `master` for Part 4. The editable source is `carbon-events-uml.drawio`: open it at
[[app.diagrams.net](https://app.diagrams.net/)](https://app.diagrams.net), edit the page you need, then use
**File > Export as > PNG** to replace the matching image below.

The design follows **MVC**:

| MVC part | In our code | Diagram |
|---|---|---|
| Model («Entity») | Data classes in `data/Models.kt`, `data/SocialData.kt` and `domain/LotteryInvites.kt`, the repositories and stores in `data/`, `AppContainer` and the rules in `domain/` | 1, 2, 4 and 5 |
| View («Boundary») | `MainActivity` and the Jetpack Compose screens in `ui/` | 3 and 5 |
| Controller («Control») | One `ViewModel` per screen in `ui/` | 3 |

## Diagram 1: [Model classes](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-1-model.png?raw=true)

![Model classes](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-1-model.png?raw=true)

- Most lines come from an ID field in the code (for example `Campsite.ownerId`); "follows" comes from each campsite's followers list.
- The diagrams show key attributes and methods: private implementation fields, display-only helpers and test-only classes are left out.
- Filled diamonds show data stored inside its parent (how `FirestoreEventsStore` nests collections, and `prefs` inside each profile). Deleting a campsite or a profile also deletes what is stored inside it.
- A `Reservation` is not stored on its own. It is built from a winner's `WaitlistEntry` by `toReservation()`.
- New in Part 4: one lottery over several campsites. Each campsite gets its own `Lottery`, and they share `groupId` and `name`; `hostId` is the owner who created it. A `LotteryInvite` asks another owner's campsite to join, and accepting adds its `Lottery` to the group.

## Diagram 2: [Data layer](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-2-data-layer.png?raw=true)

![Data layer](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-2-data-layer.png?raw=true)

- Controllers reach data only through `AppContainer`. In the app it holds `FirestoreEventsStore` and
  `FirebaseAuthStore`; tests use `InMemoryEventsStore` and `InMemoryAuth`.
- Every `observe...()` method returns a `Flow` that sends each change, which is how the model updates
  the screens (Observer pattern).
- `BackgroundSync` does not use `AppContainer`: `BackgroundSyncWorker` makes its own `FirestoreEventsStore`.
- `DrawScheduler` checks the signed-in person's own lotteries every 15 seconds while the app is open: due draws,
  shared lotteries their host closed, and every 5 minutes winners who did not book in time. `BackgroundSync`
  runs due draws every 15 minutes through WorkManager while the app is closed.
- `PhoneLogin` lets an account made with a phone number sign in. `LoadErrors` reports a live read that still fails after its retries, so the app can show a Try again banner.

## Diagram 3: [MVC controllers](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-3-mvc-controllers.png?raw=true) and screens

![MVC controllers](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-3-mvc-controllers.png?raw=true)

- Each «Boundary» screen sends user input to its «Control» `ViewModel`.
- Every controller is a `ViewModel` and gets its data from `AppContainer` (the `-container: AppContainer` attribute, or a constructor parameter).
- Each controller exposes public `StateFlow` properties (usually one named `state`) that its screen redraws from.
- Methods that only change a screen's form state (for example `onName`, `setStart`, `attachPhoto`) are left out of the boxes.
- New in Part 4: `LotteryPageViewModel` (joining and leaving a lottery over several campsites) and `OwnerPickViewModel` (choosing which owner to message).

## Diagram 4: [Domain rules](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-4-domain-rules.png?raw=true) the stores use

![Domain rules](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-4-domain-rules.png?raw=true)

- Both stores call the same rule objects, so the app and the tests follow identical logic.
- `WaitlistPolicy` and `BookingPolicy` return an error (or `null` when allowed); the store then throws the matching exception.
  `LotteryEditPolicy`, `LotteryInvites.checkAccept()`, `StayPeriods` and `LotteryClosing` give a message, thrown as `LotteryEditException`.
- `LotteryGroups` joins or leaves every campsite of a shared lottery at once, `LotteryClosing` closes it early, and
  `StayPeriods` keeps the spots a night within each campsite's size.

## Diagram 5: Rules used by controllers and screens, and the app entry point

![[Screen rules and app entry](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-5-screen-rules-and-app-entry.png?raw=true)](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/images/uml/uml-5-screen-rules-and-app-entry.png?raw=true)

- Each arrow from a controller shows a rule object it uses.
- `MainActivity` sets up `AppContainer`, passes deep links to `PromoLinks` (which reads them with `QrCodes`),
  passes notification taps to `NotificationTaps`, and shows `EventsApp`, which gives every screen an `AppSession`.
- `ReceiptCsv` builds the downloadable CSV receipts.

## Notation

| Symbol | Meaning |
|---|---|
| `+` / `-` / `#` | public / private / protected |
| Solid line, hollow triangle | inheritance (is a) |
| Dashed line, hollow triangle | implements an interface |
| Filled diamond | composition (strong has a) |
| Hollow diamond | aggregation (weak has a, can be shared) |
| Plain line with numbers at both ends | association with multiplicities |
| Open arrow | navigability: the class at the tail uses or holds the one at the head |
| «enumeration» | Kotlin `enum class` |
| «object» | Kotlin `object` (one shared instance) |
| Plain rectangle with text | note |
| Class box with empty compartments | shown in full on another diagram, a library class, or a Compose function |