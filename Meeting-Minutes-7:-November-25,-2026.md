## Agenda

We met on Wednesday, November 18, 2026, and discussed our progress for [Project Part 4](https://ualberta-cmput301.github.io/projects/project_part4.html) in a [Daily SCRUM](https://www.scrum.org/resources/what-is-a-daily-scrum) meeting format. We demonstrated the Part 3 app, covering 30 of the original 60 user stories, received feedback, and started work on the remaining Part 4 stories. Each member shared their progress, problems, and next steps.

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
    * Started Part 4 work on campsite filters and filtered results, policies and guidelines, campsite ratings, and switching an admin profile between roles.
    * Reviewed the existing Explore and Campsite Details screens as the starting point for user stories 01.01.02, 01.01.03, 01.11.01, 01.13.01 and 03.11.01.
    * Reviewed and merged the Gradle wrapper permission fix so the project can run on Linux and macOS.
* Problems:
    * The remaining search, rating, and role-switching flows needed dedicated tests and checks against the Part 3 demo feedback.
* Next:
    * Continue the assigned Part 4 stories and add tests for filters, policies, ratings, and admin role switching.
    * Resolve the demo issues affecting campsite discovery and details.

***Suvir***

* Done:
    * Started Part 4 work on the winner's booking flow, including available dates, choosing a campsite after winning a multiple-campsite lottery, declining a reservation, and receiving booking confirmation.
    * Reviewed the existing Booking and Lotteries screens for user stories 01.04.01, 01.04.02, 01.04.03, 01.05.01 and 01.05.02.
* Problems:
    * The booking flow needed tests covering unavailable dates, giving back unwanted winning spots, and reservation confirmations.
    * The multiple-campsite flow needed coordination with the owner's lottery form and the shared data layer.
* Next:
    * Continue the winner booking stories and connect them to the multiple-campsite lottery work.
    * Add tests for booking, declining, confirmation, and downloadable receipts, and address the relevant demo feedback.

***Vaibhav***

* Done:
    * Started Part 4 work on active and past entrant reservations, cancelling a reservation, cancellation confirmation, and the optional lottery waitlist cap for user stories 01.06.01, 01.06.02, 01.07.01, 01.07.02 and 02.04.07.
    * Updated the data layer so a build without Firebase starts signed out and opens on Welcome.
    * Updated sign-up handling in Data.kt to reuse an existing linked profile when appropriate, clear an obsolete account link, and give separate phone-only sign-ups their own login identities.
    * Reviewed and merged the trusted-device sign-up fix.
* Problems:
    * Offline builds could start with a signed-in demo identity.
    * Signing up on a previously used phone or login could encounter an existing profile or trusted-device association.
* Next:
    * Continue the reservation and waitlist-cap stories and add tests before the implementation changes.
    * Verify the sign-up fixes against Firebase rules and resolve the remaining Part 3 demo issues.

***Aditya***

* Done:
    * Started Part 4 work on listing several campsites in one lottery, notifying entrants, viewing sent notifications, confirming campsite rules, and reviewing the admin notification log for user stories 02.04.02, 02.10.01, 02.10.02, 02.11.01 and 03.08.01.
    * Updated the Firestore workflow to run AccessRulesTest against the Firebase emulators.
    * Reviewed and merged the fix that makes offline builds start signed out.
* Problems:
    * The Firestore workflow needed to include the existing access-rule tests.
    * Multiple-campsite lotteries and owner notifications needed consistent behaviour across the owner, entrant, and data layers.
* Next:
    * Continue the lottery, notification, and rules-confirmation stories with dedicated tests.
    * Work with Suvir and Vaibhav on the shared lottery and booking behaviour.

***Rayner***

* Done:
    * Started Part 4 work on profile deletion, notification opt-out, owner cancellation lists, rejecting reservations, and owner-to-guest messaging for user stories 01.08.01, 01.10.01, 02.07.03, 02.08.01 and 02.12.01.
    * Added DeviceTrustTest and TrustedDeviceFirestorePersistenceTest for reusing a phone, replacing its trusted profile, and signing up again after an earlier profile was removed.
    * Marked the Gradle wrapper as executable and reviewed the access-rule workflow changes.
* Problems:
    * A phone previously trusted by another profile needed correct reassignment during sign-up and sign-in.
    * The Gradle wrapper needed execute permission for Linux and macOS builds.
* Next:
    * Continue the profile and owner reservation stories and test their effects on waiting lists, reservations, and messages.
    * Keep the CI workflows running while the team resolves demo feedback.

***Tausif***

* Done:
    * Started Part 4 work on removing profiles, browsing and removing uploaded images, removing campsite owners, and reviewing owner-to-entrant message logs for user stories 03.02.01, 03.03.01, 03.06.01, 03.07.01 and 03.12.01.
    * Extended StartupRoutingTest to check that a build without Firebase has no signed-in account and opens on Welcome.
    * Reviewed the startup and authentication integration needed for the next set of admin features.
* Problems:
    * Startup needed consistent signed-out behaviour in both offline and Firebase builds.
    * Admin removal and message-log features needed checks for permissions and their effects on related records.
* Next:
    * Continue the admin moderation and logging stories and add tests for each flow.
    * Coordinate with the team on startup, profile, and database issues found during the Part 3 demo.

## Takeaways

* The Part 3 demo covered the 30 user stories implemented for the halfway checkpoint.
* The team received Part 3 feedback and began the remaining 30 original user stories for Part 4.
* The November 18 changes addressed offline startup, sign-up on reused phones, trusted-device testing, and CI coverage.
* The next sprint will combine Part 4 implementation with fixes from the Part 3 demo.

## Action Items

* **Ansh:** Continue filters, filtered results, policies, ratings, and admin role switching.
* **Suvir:** Continue available dates, campsite selection, declining, and reservation confirmations.
* **Vaibhav:** Continue entrant reservations, cancellation confirmation, and waitlist capacity.
* **Aditya:** Continue multiple-campsite lottery creation, owner notifications, rules confirmation, and notification logs.
* **Rayner:** Continue profile deletion, notification opt-out, owner cancellation and rejection flows, and guest messaging.
* **Tausif:** Continue admin profile and image removal, owner moderation, and message logs.
* **All members:** Address the Part 3 demo feedback, add tests for the new stories, and keep the documentation and backlog up to date.
