***Below is every comment from our Project Part 2 TA feedback and how we addressed it in Project Part 3. Each fix links to the page where it was made.***

## Product Backlog

| TA comment | How we addressed it | Where |
|---|---|---|
| Only 24 user stories were marked for the halfway checkpoint; around 30 are required. | We marked six more user stories for the halfway checkpoint, bringing the total to 30 out of 60. All 30 are implemented and merged to master, and each has a GitHub issue assigned to its owner. | [Part 3: Product Backlog](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-Product-Backlog), [Part 3: Sprint Planning and Reviews](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-Sprint-Planning-and-Reviews) |

## CRC Cards

| TA comment | How we addressed it | Where |
|---|---|---|
| Missing some class relationships, e.g. when the owner updates the lottery, Database and User (owner) collaborate with Lottery. | The Lottery card now lists the owner (`UserProfile`) and the database (`LotteryRepository`, `FirestoreEventsStore`) as collaborators, and describes how an owner edit to a lottery is checked and saved (US 02.04.06). | [Part 3: CRC Cards](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-CRC-Cards) |
| Consider service/helper classes such as LotteryService, NotificationService, and DBConnectService. | Added Lottery Service (`LotteryDrawer`, `DrawScheduler`, `BackgroundSync`), Notification Service (`LocalNotifier`, `BackgroundSync`), Firebase Connection (`AppContainer`, `FirebaseAuthStore`), and Database (`FirestoreEventsStore`) cards, named after the Kotlin classes that implement them. | [Part 3: CRC Cards](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-CRC-Cards), [Part 3: MVC Design](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-MVC-Design) |
| Consider separate Owner and Admin classes, possibly inheriting from a User/Entrant class. | Added separate Entrant, Campsite Owner, and Admin cards with their own responsibilities. In the code, one `UserProfile` holds an `activeRole` and an `isAdmin` flag instead of subclasses, because an admin can switch between all three roles on the same account; the User card explains this. | [Part 3: CRC Cards](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-CRC-Cards), [Part 3: UML Class Diagram](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-UML-Class-Diagram) |

## UI Mockups and Storyboard Sequences

| TA comment | How we addressed it | Where |
|---|---|---|
| In A4, the links to "E-DETAILS Tap Rate" and "E-DETAILS Rating Saved" point to screens that do not exist in A1. | Both A4 links now point to the real A1 screen "E-DETAILS · Campsite details". | [Part 3: Storyboard](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-Storyboard) |
| Links between storyboards are not consistently named, e.g., B1-B references "O-HOME My Campsites" instead of "O-HOME Owner Dashboard". | Renamed it to "O-HOME · Owner Dashboard", and renamed every other cross-storyboard link to the exact screen name used in the UI mockups. | [Part 3: Storyboard](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-Storyboard) |

## Additional Comments

| TA comment | How we addressed it | Where |
|---|---|---|
| Include the copyright year and owners on the GPL-3.0 license. | Added "Copyright (C) 2026 Team Carbon" with all six members' names to the LICENSE file and the README. | [LICENSE](https://github.com/CMPUT301F26carbon/carbon-events/blob/prj_part-4/LICENSE) |
| Indicate the wow factor in the wiki, issues, CRC cards, and UI mockups. | Our wow factor is the messaging tool. It has its own wiki page, a Messaging card in the CRC cards, "Wow factor" labels on its UI mockups, and a `wow-factor` label on its GitHub issue. | [Part 3: Wow Factor](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-Wow-Factor), [Part 3: CRC Cards](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-CRC-Cards), [Part 3: UI Mockups](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-UI-Mockups) |