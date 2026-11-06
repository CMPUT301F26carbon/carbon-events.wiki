## Agenda
We met at the lab with our TA and discussed our current progress for [[Project Part 3](https://ualberta-cmput301.github.io/projects/project_part3.html)](https://ualberta-cmput301.github.io/projects/project_part3.html) in a [[Daily SCRUM](https://www.scrum.org/resources/what-is-a-daily-scrum)](https://www.scrum.org/resources/what-is-a-daily-scrum) meeting format. Each member was assigned an area of the app, shared what they had completed, any problems encountered, and their next steps.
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
    * Finished the Explore, Search, and Campsite Details screens and integrated them with the rest of the app.
    * Completed user stories 01.01.01, 01.01.04, 01.01.05, 01.01.06 and 01.02.01.
    * Wrote the AppNavigationTest to check navigation between screens.
    * Fixed the UI disparities between the app and the mockups.
* Problems:
    * Some screens did not match the UI mockups exactly after being merged together.
* Next:
    * Work on the Project Part 4 user stories assigned to me.
    * Add intent tests for the new stories.

***Suvir***
* Done:
    * Finished the Lotteries, Notifications, and QR Scanner features and integrated them with the event details screens.
    * Completed user stories 01.03.01, 01.03.02, 01.12.01, 02.07.01 and 02.07.02.
    * Wrote the DomainRulesTest and FeatureRulesTest.
    * Fixed the lottery result and notification bugs.
* Problems:
    * Some lottery results did not show correctly when linked to the data layer.
* Next:
    * Work on the Project Part 4 user stories assigned to me.
    * Add intent tests for the new stories.

***Vaibhav***
* Done:
    * Finished the Data layer (Data.kt) and Lottery Rules (LotteryRules.kt) and integrated the data layer into every screen.
    * Completed user stories 01.02.02, 02.04.03, 02.04.04, 02.04.05 and 02.06.01.
    * Wrote the sample and test data along with the Model, Ids, InMemoryEventsStore, LotteryDrawer, and FirestorePersistence tests.
    * Fixed the bugs found by the unit tests.
* Problems:
    * A few tests needed updates after the data models changed.
* Next:
    * Work on the Project Part 4 user stories assigned to me.
    * Add tests for the new stories.

***Aditya***
* Done:
    * Finished Theme, Branding, Help, Location, and Maps (Theme.kt, Branding.kt, Help.kt, Location.kt, Maps.kt) and applied the theme across all screens.
    * Completed user stories 02.01.02, 02.02.01, 02.04.01, 02.04.06 and 02.09.01.
    * Wrote the StartupTest.
    * Fixed the colour, font, and spacing disparities.
* Problems:
    * Some colours and fonts were not applied the same way on every screen.
* Next:
    * Work on the Project Part 4 user stories assigned to me.
    * Add intent tests for the new stories.

***Rayner***
* Done:
    * Finished the Owner side and Profiles and fixed the bugs in those screens.
    * Completed user stories 02.01.01, 02.01.03, 02.01.04, 02.03.01 and 02.05.01.
    * Restructured the project, removed the old flat-layout files, and added MainActivity wiring for each team area.
    * Set up the CI jobs for unit tests, UI tests, and the Firestore emulator, and they pass on master.
    * Wrote the ControllerTest.
* Problems:
    * The restructure caused some merge conflicts that had to be resolved.
* Next:
    * Work on the Project Part 4 user stories assigned to me.
    * Keep the CI jobs passing for the new stories.

***Tausif***
* Done:
    * Finished the App Root and Social features (AppRoot.kt, Social.kt, SocialData.kt) and integrated the social and messaging screens with the rest of the app.
    * Completed user stories 01.07.03, 01.09.01, 03.01.01, 03.04.01 and 03.05.01.
    * Wrote the StartupRoutingTest and RepositoryLifecycleTest.
    * Fixed the app root routing bugs.
* Problems:
    * The app root needed changes so each member's screens loaded in the right order.
* Next:
    * Work on the Project Part 4 user stories assigned to me.
    * Add intent tests for the new stories.

## Takeaways
* All members finished their assigned areas, and all 30 Project Part 3 user stories are completed.
* Every member wrote tests for their own area, and all CI checks pass on master.
* The Project Part 2 TA feedback was addressed.
* The next sprint will focus on the Project Part 4 user stories.

## Action Items
* **All members:** Start the remaining Project Part 4 user stories, 5 stories each.
* **All members:** Add tests for each new story and keep the file comments and KDoc up to date.
* **All members:** Update the UML, Product Backlog, UI mockups, and storyboards as stories are completed.
* **All members:** Get the wow factor approved by our TA.