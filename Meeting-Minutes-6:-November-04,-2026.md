## Agenda
We met at the lab with our TA and discussed our current progress for [Project Part 3](https://ualberta-cmput301.github.io/projects/project_part3.html) in a [Daily SCRUM](https://www.scrum.org/resources/what-is-a-daily-scrum) meeting format. Each member was assigned an area of the app, shared what they had started, any problems encountered, and their next steps.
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
    * Finished the Explore, Search and Campsite Details screens and they are compiling.
    * Wrote the AppNavigationTest to check navigation between screens.
* Problems:
    * Some screens did not match the UI mockups exactly after being merged together.
* Next:
    * Fix bugs found during testing.
    * Work on integrating the explore and details screens with the rest of the app.
    * Fix the UI disparities between the app and the mockups.

***Suvir***
* Done:
    * Finished the Lotteries, Notifications and QR Scanner features and they are compiling.
    * Wrote the DomainRulesTest and FeatureRulesTest.
* Problems:
    * Some lottery results did not show correctly when linked to the data layer.
* Next:
    * Fix bugs found in the lottery and notification flow.
    * Integrate the QR Scanner with the event details screens.
    * Fix UI disparities on the lottery screens.

***Vaibhav***
* Done:
    * Finished the Data layer (Data.kt) and Lottery Rules (LotteryRules.kt) and they are compiling.
    * Wrote the sample and test data along with the Model, Ids, InMemoryEventsStore, LotteryDrawer and FirestorePersistence tests.
* Problems:
    * A few tests needed updates after the data models changed.
* Next:
    * Fix bugs found by the unit tests.
    * Support the team with integrating the data layer into every screen.
    * Help review UI disparities during testing.

***Aditya***
* Done:
    * Finished Theme, Branding, Help, Location and Maps (Theme.kt, Branding.kt, Help.kt, Location.kt, Maps.kt) and they are compiling.
    * Wrote the StartupTest.
* Problems:
    * Some colours and fonts were not applied the same way on every screen.
* Next:
    * Fix bugs in the location and maps features.
    * Integrate the theme across all screens.
    * Fix UI disparities in colours, fonts and spacing.

***Rayner***
* Done:
    * Finished the Owner side and Profiles and they are compiling.
    * Restructured the project, removed the old flat-layout files and added MainActivity wiring each team area.
    * Updated app resources (icons, fonts, sky art), Gradle config and CI branches.
    * Wrote the ControllerTest.
* Problems:
    * The restructure caused some merge conflicts that had to be resolved.
* Next:
    * Fix bugs in the owner and profile screens.
    * Set up the CI jobs for unit tests, UI tests and the Firestore emulator.
    * Fix UI disparities on the owner side.

***Tausif***
* Done:
    * Finished the App Root and Social features (AppRoot.kt, Social.kt, SocialData.kt) and they are compiling.
    * Wrote the StartupRoutingTest and RepositoryLifecycleTest.
* Problems:
    * The app root needed changes so each member's screens loaded in the right order.
* Next:
    * Fix bugs in the app root routing.
    * Integrate the social and messaging screens with the rest of the app.
    * Fix UI disparities in the messaging screens.

## Takeaways
* All members finished their assigned areas and the app is compiling.
* Every member wrote tests for their own area.
* The project was restructured so each team area is wired through MainActivity.
* The remaining work is bug fixing, integration and fixing UI disparities.

## Action Items
* **Ansh:** Bug fixing, integration and UI disparities for explore, search and campsite details.
* **Suvir:** Bug fixing, integration and UI disparities for lotteries, notifications and the QR Scanner.
* **Vaibhav:** Bug fixing from unit tests and integration of the data layer.
* **Aditya:** Bug fixing, integration of the theme and UI disparities in branding, location and maps.
* **Rayner:** Bug fixing for the owner side and profiles and setting up the CI test jobs.
* **Tausif:** Bug fixing in the app root routing and integration of the social and messaging screens.
* **All members:** Run the full app end to end on the emulator and report any bugs as GitHub issues.