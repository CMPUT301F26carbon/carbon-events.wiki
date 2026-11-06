***Below is every comment from our Project Part 2 TA feedback and how we addressed it in Project Part 3. Each fix links to the page where it was made.***

## Product Backlog

| TA comment | How we addressed it | Where |
|---|---|---|
| Only 24 user stories were marked for the halfway checkpoint; around 30 are required. | We marked six more user stories for the halfway checkpoint, bringing the total to 30 out of 60. All 30 are completed. | [Part 3: Product Backlog](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-Product-Backlog) |

## CRC Cards

| TA comment | How we addressed it | Where |
|---|---|---|
| Missing some class relationships, e.g. when the owner updates the lottery, Database and User (owner) collaborate with Lottery. | Added CampsiteOwner, User and Database as collaborators on the Lottery card, and added an example of the owner editing a lottery (US 02.04.06). | [Part 3: CRC Cards](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-CRC-Cards) |
| Consider service/helper classes such as LotteryService, NotificationService and DBConnectService. | Added LotteryService, NotificationService, FirebaseConnectionService and Database cards, and mapped them to the Kotlin classes. | [Part 3: CRC Cards](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-CRC-Cards), [Part 3: MVC Design](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-MVC-Design) |
| Consider separate Owner and Admin classes, possibly inheriting from a User/Entrant class. | Added separate Entrant, CampsiteOwner and Admin cards that extend User. | [Part 3: CRC Cards](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-CRC-Cards), [Part 3: UML Class Diagram](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-UML-Class-Diagram) |

## UI Mockups and Storyboard Sequences

| TA comment | How we addressed it | Where |
|---|---|---|
| In A4, the links to "E-DETAILS Tap Rate" and "E-DETAILS Rating Saved" point to screens that do not exist in A1. | Fixed the A4 links so they point to screens that exist. | [Part 3: Storyboard](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-Storyboard) |
| Links between storyboards are not consistently named, e.g. B1-B references "O-HOME My Campsites" instead of "O-HOME Owner Dashboard". | Renamed the reference to "O-HOME Owner Dashboard" and checked the other cross-storyboard links for consistent names. | [Part 3: Storyboard](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-Storyboard) |

## Additional Comments

| TA comment | How we addressed it | Where |
|---|---|---|
| Include the copyright year and owners on the GPL-3.0 license. | Added "Copyright (C) 2026 Team Carbon" with all six members' names to the LICENSE file and the README. | [LICENSE](https://github.com/CMPUT301F26carbon/carbon-events/blob/master/LICENSE) |
| Indicate the wow factor in the wiki, issues, CRC cards and UI mockups. | Documented our wow factor and linked it from the wiki home page. | [Part 3: Wow Factor](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-Wow-Factor) |