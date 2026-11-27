## Agenda

We met on Wednesday, November 25, 2026, and reviewed the work completed from November 19 to November 25 for [Project Part 4](https://ualberta-cmput301.github.io/projects/project_part4.html) in a [Daily SCRUM](https://www.scrum.org/resources/what-is-a-daily-scrum) meeting format. We implemented the remaining 30 original user stories and addressed Part 3 demo feedback. We discussed bugs and partially working flows found during integration, along with the new stories highlighted in blue in the [project problem description](https://ualberta-cmput301.github.io/projects/project_problem_descr.html).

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
    * Completed filters and filtered campsite results, policies and guidelines, campsite ratings, and admin role switching for user stories 01.01.02, 01.01.03, 01.11.01, 01.13.01 and 03.11.01.
    * Added SearchFiltersTest, PoliciesTest, CampsiteRatingTest, and AdminRoleSwitchTest, covering combined filters, empty results, saved ratings, and role restrictions.
    * Expanded the campsite details flow with amenities, tags, host information, stay dates, rules, cancellation policy, reviews, and reporting.
    * Split Explore into smaller files for search, maps, and the entrant shell to make the feature easier to maintain.
* Problems:
    * Campsite details needed to show the lottery currently accepting entrants when several lotteries existed for the same campsite.
    * Rating eligibility needed to include guests from earlier lotteries, and the details page needed to display their written reviews.
* Next:
    * Resolve remaining discovery, details, and rating bugs and verify the fixes with the related tests.
    * Complete and verify written campsite reviews for the new user story 01.13.02.

***Suvir***

* Done:
    * Completed available booking dates, choosing a campsite after winning a multiple-campsite lottery, declining a reservation, and booking confirmations for user stories 01.04.01, 01.04.02, 01.04.03, 01.05.01 and 01.05.02.
    * Added WinnerBookingTest, WinnerChoosesSiteTest, and WinnerDeclineTest to cover free nights, required rules acceptance, confirmations, CSV downloads, and releasing unused winning spots.
    * Worked with Aditya on LotteryGroups so linked campsites share a lottery group and winners can choose which campsite to reserve.
    * Fixed rotation behaviour so screens and entered text are retained, prevented promo links from reopening after rotation, and improved the animated sky's drawing and motion.
    * Started the new shared-owner lottery and admin rating/review moderation features, with tests for invitations, acceptance, and removing ratings or written reviews.
* Problems:
    * Rotation previously returned the app to the splash or lost screen state and entered text.
    * Shared-owner lotteries still needed checks for late invitations, because entrants already in the group are not automatically added to a campsite accepted later.
* Next:
    * Finish testing shared-owner lotteries for new user story 02.04.08, including invitations accepted after entrants have already joined.
    * Work with Tausif to complete and verify admin rating and review removal for new user stories 03.09.01 and 03.10.01.
    * Continue resolving booking and notification regressions.

***Vaibhav***

* Done:
    * Completed active and past entrant reservations, cancelling reservations, cancellation confirmations, and the optional waitlist cap for user stories 01.06.01, 01.06.02, 01.07.01, 01.07.02 and 02.04.07.
    * Added MyReservationsTest, CancelReservationTest, OwnerWaitlistCapTest, and cancellation error and persistence tests.
    * Updated Bookings to show the nearest stay as a photo card and later stays as rows, and connected successful cancellation to the Booking Cancelled screen, notification, and CSV receipt.
    * Added typed waitlist-cap input, with zero or a cleared value meaning no limit, and tests that a full list rejects another entrant until a spot becomes available.
    * Updated the shared models, repositories, and lottery rules for grouped lotteries, cancellation notices, booking deadlines, and preventing overlapping stay periods across a campsite's lotteries.
* Problems:
    * A failed cancellation previously gave the guest insufficient feedback, and cancellation charges needed consistent wording in the dialog, confirmation, notification, and receipt.
    * Integration exposed overlapping lottery stay periods and spots being offered after their stay dates had ended.
* Next:
    * Continue testing cancellation, capacity limits, booking deadlines, and overlapping-date fixes against both repository implementations and Firebase rules.
    * Support the data and permission changes required by the new blue-highlighted stories, especially shared-owner lotteries.

***Aditya***

* Done:
    * Completed listing several campsites in one lottery, notifying waitlisted entrants, viewing sent notifications, confirming campsite rules, and admin notification logs for user stories 02.04.02, 02.10.01, 02.10.02, 02.11.01 and 03.08.01.
    * Added OwnerMultiCampsiteLotteryTest, OwnerNotifyWaitlistTest, and OwnerSentNotificationsTest, and worked on AdminLogsTest with Tausif.
    * Connected the owner's multi-select lottery form to the shared lottery group and the entrant's booking flow.
    * Updated notification logs to include owner waitlist announcements and their recipient counts.
    * Maintained the shared UI components and workflows, including editable number controls, readable tablet widths, and larger touch targets.
* Problems:
    * Notification history needed to include announcements as well as individual system notifications.
    * Small controls and stretched tablet layouts needed usability fixes, and linked lottery settings needed to stay consistent across campsites.
* Next:
    * Finish verifying tablet layouts, touch targets, owner notifications, and the multi-campsite form.
    * Work with Suvir on shared-owner lottery invitations and the remaining integration work for user story 02.04.08.

***Rayner***

* Done:
    * Completed profile deletion, notification opt-out, cancelled owner reservations, rejecting reservations, and owner-to-guest messaging for user stories 01.08.01, 01.10.01, 02.07.03, 02.08.01 and 02.12.01.
    * Added DeleteProfileTest, NotificationOptOutTest, OwnerCancelledReservationsTest, OwnerRejectReservationTest, and OwnerMessageGuestTest.
    * Added checks for deleting the Firebase sign-in account, requesting a fresh password when required, and removing a deleted profile from waiting lists.
    * Expanded trusted-phone tests for sign-up, revoking a device, signing out, and logging out of all devices.
    * Worked on background draw behaviour and its tests, including restricting draws to the owner's phones and handling winners who do not book before the deadline.
* Problems:
    * Deleting a profile needed to handle Firebase's recent-sign-in requirement and clean up related waiting-list entries and reservations.
    * Revoked trusted phones and logging out of all devices needed consistent behaviour across active sessions.
* Next:
    * Resolve remaining profile-deletion, device-session, and owner reservation bugs.
    * Verify owner-to-guest messaging alongside the entrant-to-owner flow in new user story 01.14.01.
    * Keep the build and test workflows working as the final stories are integrated.

***Tausif***

* Done:
    * Completed removing profiles, browsing and removing uploaded images, removing campsite owners, and reviewing owner-to-entrant message logs for user stories 03.02.01, 03.03.01, 03.06.01, 03.07.01 and 03.12.01.
    * Added AdminRemoveProfilesTest and AdminImagesTest, worked on AdminLogsTest with Aditya, and expanded removed-account and Firebase persistence tests.
    * Updated moderation to retain removed-profile records, block the associated phones, remove an owner's campsites, and let an admin restore access.
    * Expanded account and profile tests, including trusted-device actions, failed operations, profile editing, and notification preferences.
    * Extended the messaging feature with gallery photos, full-screen photo viewing, and emoji reactions, and split the account, profile, and messaging code into smaller files.
* Problems:
    * Removing a profile needed to prevent the same account or phone from immediately returning while preserving the admin's ability to restore it.
    * Admin logs and messaging needed permission checks, including read-only admin conversations and restrictions on who can notify entrants.
* Next:
    * Resolve the remaining moderation, account, and messaging bugs and verify them against the Firebase rules.
    * Complete and verify profile image management and entrant-to-owner messaging for new user stories 01.08.02 and 01.14.01.
    * Finish admin rating and review moderation with Suvir for new user stories 03.09.01 and 03.10.01.

## Takeaways

* The team implemented the remaining 30 original user stories, bringing the original 60-story scope into the app.
* Part 3 demo feedback was addressed through startup, authentication, reservation, notification, and UI fixes.
* Integration and additional tests exposed bugs and partially working flows, so regression testing and bug fixes remain priorities.
* Work has started on several of the six new blue-highlighted stories. They still need completion and verification across the UI, data layer, and Firebase rules.

## Action Items

* **Ansh:** Verify campsite details, filters, ratings, and written reviews, including new user story 01.13.02.
* **Suvir and Aditya:** Complete and verify shared-owner lottery invitations and booking behaviour for new user story 02.04.08.
* **Vaibhav:** Verify cancellation, waitlist capacity, booking deadlines, and overlapping-date fixes, and support the shared data changes.
* **Rayner:** Verify profile deletion, trusted-device sessions, owner reservations, and messaging integration.
* **Tausif:** Verify profile images and entrant-to-owner messaging for new user stories 01.08.02 and 01.14.01.
* **Tausif and Suvir:** Complete and verify admin rating and review removal for new user stories 03.09.01 and 03.10.01.
* **All members:** Resolve outstanding bugs, add regression tests, and update the backlog, UML, CRC cards, UI mockups, and storyboards for the final checkpoint.
