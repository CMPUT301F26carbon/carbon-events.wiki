<html>
<body>
<!--StartFragment--><html><head></head><body><p><em><strong>These are the weekly sprints for Project Part 3, starting after Project Part 2 was submitted. Each sprint is one week, from one lab meeting to the next. The user stories and tasks for a sprint are planned at the start of the week, and the sprint is reviewed at the next lab meeting with our TA and all team members present. The full notes for each meeting are in the linked meeting minutes.</strong></em></p>
<h2>Sprint 1: October 21 – October 27, 2026</h2>
<p><strong>Planning:</strong> <a href="https://github.com/CMPUT301F26carbon/carbon-events/wiki/Meeting-Minutes-4:-October-21,-2026">Meeting 4: October 21, 2026</a></p>

Task | Assigned to
-- | --
Start implementing the Project Part 3 user stories in Android Studio | Suvir, Rayner
Update the wiki and set up Firebase/Firestore | Tausif
UML class diagram and help with coding | Ansh
Quality assurance, test cases, and KDocs | Vaibhav, Aditya


<p><strong>Review:</strong></p>
<ul>
<li>All 30 Project Part 3 user stories are completed and merged to master.</li>
<li>All CI checks (build, unit tests, UI tests, and Firestore emulator tests) pass on master.</li>
<li>The Project Part 2 TA feedback was addressed. See <a href="https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-TA-Feedback-Addressed">Part 3: TA Feedback Addressed</a>.</li>
</ul>
<h2>Next Sprint: Project Part 4</h2>
<ul>
<li>Split the remaining 30 user stories in the Product Backlog, 5 per member.</li>
<li>Add tests for every new story and keep file comments and KDocs up to date.</li>
<li>Update the UML, Product Backlog, UI mockups, and storyboards as stories are completed.</li>
<li>Get the wow factor approved by our TA.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>***These are the weekly sprints for Project Part 3, starting after Project Part 2 was submitted. Each sprint is one week, from one lab meeting to the next. The user stories and tasks for a sprint are planned at the start of the week, and the sprint is reviewed at the next lab meeting with our TA and all team members present. The full notes for each meeting are in the linked meeting minutes.***

## Sprint 1: October 21 – October 27, 2026

**Planning:** [Meeting 4: October 21, 2026](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Meeting-Minutes-4:-October-21,-2026)

| Task | Assigned to |
|---|---|
| Start implementing the Project Part 3 user stories in Android Studio | Suvir, Rayner |
| Update the wiki and set up Firebase / Firestore | Tausif |
| UML class diagram and help with coding | Ansh |
| Quality assurance, test cases, and KDocs | Vaibhav, Aditya |

**Review:** [Meeting 5: October 28, 2026](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Meeting-Minutes-5:-October-28,-2026)
* The Android project skeleton and the CI workflow on GitHub Actions were in place.
* The team agreed to split the app into one area per member for the next sprint.

## Sprint 2: October 28 – November 3, 2026

**Planning:** [Meeting 5: October 28, 2026](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Meeting-Minutes-5:-October-28,-2026)

| Area of the app | Assigned to |
|---|---|
| Explore, Search and Campsite Details | Ansh |
| Lotteries, Notifications and QR Scanner | Suvir |
| Data layer and Lottery Rules | Vaibhav |
| Theme and Branding | Aditya |
| Owner side and Profiles | Rayner |
| App Root and Admin Console | Tausif |

The 30 halfway user stories from the [Product Backlog](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-Product-Backlog) were assigned 5 per member:

| ID | User story | Points | Assigned to |
|---|---|:-:|---|
| US 01.01.01 | As an entrant, I want to search for campsites. | 3 | Ansh |
| US 01.01.04 | As an entrant, I want to see campsite summary information including name, location, maximum occupancy, and rating. | 2 | Ansh |
| US 01.01.05 | As an entrant, I want to see details of a campsite. | 2 | Ansh |
| US 01.01.06 | As an entrant, I want to join an active lottery from the campsite details screen. | 2 | Ansh |
| US 01.02.01 | As an entrant, I want to join the waiting list for a campsite lottery. | 3 | Ansh |
| US 01.02.02 | As an entrant, I want to leave the waiting list for a campsite lottery. | 2 | Vaibhav |
| US 02.04.03 | As a campsite owner, I want to set a registration period. | 2 | Vaibhav |
| US 02.04.04 | As a campsite owner, I want to set a booking period. | 2 | Vaibhav |
| US 02.04.05 | As a campsite owner, I want to set the number of lottery winners. | 1 | Vaibhav |
| US 02.06.01 | As a campsite owner, I want to view the currently booked dates for my campsite. | 3 | Vaibhav |
| US 01.03.01 | As an entrant, I want to receive a notification when I win the campsite lottery. | 5 | Suvir |
| US 01.03.02 | As an entrant, I want to receive a notification when I lose the campsite lottery. | 2 | Suvir |
| US 01.12.01 | As an entrant, I want to view campsite details by scanning the promotional QR code. | 5 | Suvir |
| US 02.07.01 | As a campsite owner, I want to view a list of active reservations. | 2 | Suvir |
| US 02.07.02 | As a campsite owner, I want to view a list of past reservations. | 2 | Suvir |
| US 01.07.03 | As an entrant, I want to update my personal information, such as name, email, and phone number, on my profile. | 2 | Tausif |
| US 01.09.01 | As an entrant, I want to be identified by my device, so that I do not have to use a username and password. | 3 | Tausif |
| US 03.01.01 | As an admin, I want to remove registered campsites. | 2 | Tausif |
| US 03.04.01 | As an admin, I want to browse campsites. | 2 | Tausif |
| US 03.05.01 | As an admin, I want to browse profiles. | 2 | Tausif |
| US 02.01.02 | As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags. | 8 | Aditya |
| US 02.02.01 | As a campsite owner, I want the system to generate a unique QR code that links to the campsite details. | 3 | Aditya |
| US 02.04.01 | As a campsite owner, I want to list my campsite in a lottery for a certain period. | 5 | Aditya |
| US 02.04.06 | As a campsite owner, I want to update my campsite lottery listing. | 3 | Aditya |
| US 02.09.01 | As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery. | 2 | Aditya |
| US 02.01.01 | As a campsite owner, I want to register my campsite with the app. | 3 | Rayner |
| US 02.01.03 | As a campsite owner, I want to update details about my campsite. | 2 | Rayner |
| US 02.01.04 | As a campsite owner, I want to view details of my campsite. | 1 | Rayner |
| US 02.03.01 | As a campsite owner, I want to view a list of my campsites. | 2 | Rayner |
| US 02.05.01 | As a campsite owner, I want the system to automatically draw winners after the registration period ends. | 8 | Rayner |

Between lab meetings, the team coordinated through GitHub pull requests and reviews. Feature pull requests #64 to #71 were opened, reviewed, and merged during this sprint.

**Review:** [Meeting 6: November 04, 2026](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Meeting-Minutes-6:-November-04,-2026)
* All members finished their assigned areas, and the app was compiling.
* Every member wrote tests for their own area.
* The project was restructured so each team area is wired through MainActivity.

## Sprint 3: November 4 – November 10, 2026

**Planning:** [Meeting 6: November 04, 2026](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Meeting-Minutes-6:-November-04,-2026)

| Task | Assigned to |
|---|---|
| Bug fixing, integration, and UI disparities for explore, search, and campsite details | Ansh |
| Bug fixing, integration and UI disparities for lotteries, notifications and the QR Scanner | Suvir |
| Bug fixing from unit tests and integration of the data layer | Vaibhav |
| Bug fixing, theme integration and UI disparities in branding, location and maps | Aditya |
| Bug fixing for the owner side and profiles, and the CI test jobs | Rayner |
| Bug fixing in the app root routing and integration of the social and messaging screens | Tausif |
| Run the full app end-to-end and report bugs as GitHub issues | All members |

**Review:**
* All 30 Project Part 3 user stories are completed and merged to master.
* All CI checks (build, unit tests, UI tests, and Firestore emulator tests) pass on master.
* The Project Part 2 TA feedback was addressed. See [Part 3: TA Feedback Addressed](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-TA-Feedback-Addressed).

## Next Sprint: Project Part 4
* Split the remaining 30 user stories in the Product Backlog, 5 per member.
* Add tests for every new story and keep file comments and KDocs up to date.
* Update the UML, Product Backlog, UI mockups, and storyboards as stories are completed.
* Get the wow factor approved by our TA.