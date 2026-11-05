## Agenda
We met at the lab with our TA and discussed our current progress for [[Project Part 3](https://ualberta-cmput301.github.io/projects/project_part3.html)](https://ualberta-cmput301.github.io/projects/project_part3.html) in a [[Daily SCRUM](https://www.scrum.org/resources/what-is-a-daily-scrum)](https://www.scrum.org/resources/what-is-a-daily-scrum) meeting format. Each member was assigned an area of the app, shared what they had started, any problems encountered, and their next steps.
* What did you do so far?
* What problems did you encounter?
* What will you do next?

## Attendance
- [x] Ansh
- [x] Suvir
- [x] Vaibhav
- [x] Aditya
- [x] Rayner
- [x] Tausif

## Daily SCRUM Updates

***Ansh***
* Done:
    * Was assigned the Explore, Search and Campsite Details screens.
    * Started implementing the explore and search flow along with the campsite details page.
    * Merged the theme and branding work into the main branch.
* Problems:
    * Needed to make sure the search results and details page used the same data models as the data layer.
* Next:
    * Finish the explore, search and campsite details screens.
    * Connect the campsite details page to the event data from the data layer.

***Suvir***
* Done:
    * Set up the Android project skeleton for the team to build on.
    * Was assigned Lotteries, Notifications and the QR Scanner.
    * Started implementing the lottery screens, notifications and QR code scanning.
* Problems:
    * QR scanning needed camera permissions and testing on a real device or emulator.
* Next:
    * Finish the lotteries, notifications and QR Scanner features.
    * Connect the lottery screens to the lottery rules written by Vaibhav.

***Vaibhav***
* Done:
    * Was assigned the Data Layer and Lottery Rules.
    * Started writing the data models and the lottery draw logic.
    * Reviewed and merged the GitHub Actions and Admin / App Root pull requests.
* Problems:
    * The data models had to support every feature, so other members needed to agree on field names early.
* Next:
    * Finish the data layer and lottery rules.
    * Write sample data so other members can try their screens with realistic events.

***Aditya***
* Done:
    * Was assigned Theme and Branding.
    * Started building the app theme, colours, fonts and branding elements.
    * Reviewed and merged the Data and Lottery Rules pull request.
* Problems:
    * Some screens from the mockups used different styles, so a shared theme had to be defined first.
* Next:
    * Finish the theme and branding so all screens look consistent.
    * Apply the shared theme to the screens built by the other members.

***Rayner***
* Done:
    * Was assigned the Owner side and Profiles.
    * Started implementing the owner page.
    * Added the Android CI workflow for building and running tests on GitHub Actions.
    * Merged the project skeleton and the Lotteries and Scan pull request.
* Problems:
    * The CI workflow needed a few tries before the build and test jobs ran correctly.
* Next:
    * Finish the owner side and profile screens.
    * Keep the CI workflow running on every pull request.

***Tausif***
* Done:
    * Was assigned the App Root and Admin Console.
    * Started implementing the app root navigation and the admin console.
    * Reviewed and merged the Owner and Profile pull request.
* Problems:
    * The app root had to connect every member's screens, so it depended on the other areas being started.
* Next:
    * Finish the app root and admin console.
    * Wire each member's screens into the app root as soon as they are pushed.

## Takeaways
* Every member was assigned their own area of the app and has started implementing it.
* The Android project skeleton and the CI workflow are now in place.
* Feature pull requests #64 to #71 were opened and merged into the main branch.

## Action Items
* **Ansh:** Finish the explore, search and campsite details screens and connect them to the event data.
* **Suvir:** Finish the lotteries, notifications and QR Scanner.
* **Vaibhav:** Finish the data layer and lottery rules and write sample data for the team.
* **Aditya:** Finish the theme and branding and apply it to every screen.
* **Rayner:** Finish the owner side and profiles and maintain the CI workflow.
* **Tausif:** Finish the app root and admin console and wire in every member's screens.
* **All members:** Get their area finished and compiling before the next meeting.