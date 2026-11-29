```markdown
## Agenda

Monday, November 30, 2026 — [Project Part 4](https://ualberta-cmput301.github.io/projects/project_part4.html), Sprint 5 review and final presentation preparation. We will review the six new user stories, check the fixes discussed at Meeting 8, and confirm the remaining wiki and demo tasks. The updates below are prepared from [Meeting Minutes 8](Meeting-Minutes-8:-November-25,-2026) and the [Part 4 sprint plan](Part-4:-Sprint-Planning-and-Reviews).

* What did you do so far?
* What problems did you encounter?
* What will you do next?

## Attendance

- [ ] Ansh
- [ ] Suvir
- [ ] Vaibhav
- [ ] Aditya
- [ ] Rayner
- [ ] Tausif

## Daily SCRUM Updates

***Ansh***

* Done:
    * Completed the campsite filtering, campsite details, and rating work reported in Meeting 8. The app now has a written review field and displays guest reviews on Campsite Details.
* Problems:
    * Review eligibility needs a final check for guests whose booking came from an earlier lottery.
* Next:
    * Verify US 01.13.02 by posting a written review from an eligible account and checking that it appears on Campsite Details.

***Suvir***

* Done:
    * Merged app changes now let returning guests message the owner about a new reservation even when the conversation started during an earlier lottery. [Returning guest messaging](https://github.com/CMPUT301F26carbon/carbon-events/pull/297)
    * Added retry handling so failed data loads can show a **Try again** message. [Data loading fix](https://github.com/CMPUT301F26carbon/carbon-events/pull/303)
* Problems:
    * The returning-guest flow needs a final check using both entrant and owner accounts.
* Next:
    * Verify US 01.14.01 and rehearse opening a reservation conversation, sending a photo, and reacting to a message for the demo.

***Vaibhav***

* Done:
    * Updated the Part 4 Product Backlog, TA feedback page, and Sprint Planning and Reviews page. The backlog includes all six new stories and the sprint plan lists their assignees.
* Problems:
    * Rating removal needs a final check of both the displayed average and the rating count.
* Next:
    * Verify US 03.09.01 by removing a rating as an admin and checking the updated campsite summary.
    * Recheck cancellation confirmations, waitlist capacity, and overlapping booking dates.

***Aditya***

* Done:
    * Updated the Part 4 MVC Design and Wow Factor pages. The Wow Factor page documents photo attachments and emoji reactions in chat.
    * The shared-lottery edit fix is on `master`. Editing a lottery updates the owner’s campsites in the group, and dates are locked when the group includes another owner’s campsite. [Grouped lottery edits](https://github.com/CMPUT301F26carbon/carbon-events/pull/301)
* Problems:
    * An invitation accepted after entrants have already joined still needs an end-to-end check.
* Next:
    * Verify US 02.04.08 with two owner accounts. Check that an accepted campsite joins the group and that both owners see the correct dates.

***Rayner***

* Done:
    * Merged the profile name update so a saved name also appears on the owner’s listings, waitlist entries, and conversations. [Profile name updates](https://github.com/CMPUT301F26carbon/carbon-events/pull/305)
    * Profile photo changes are implemented and ready for the final verification pass.
* Problems:
    * Adding, replacing, and removing a profile photo still need to be checked after reopening the profile.
* Next:
    * Verify US 01.08.02 with Tausif and retest the trusted-device and profile deletion flows.

***Tausif***

* Done:
    * Completed the admin profile, image, and message-log work reported in Meeting 8. The app now has separate admin actions for removing a written review and removing its rating.
* Problems:
    * Review removal needs a final permissions check and confirmation that it leaves the star rating and campsite average intact.
* Next:
    * Verify US 03.10.01 and coordinate with Vaibhav on the separate rating-removal check.
    * Recheck the admin’s read-only message log before the demo.

## Takeaways

* The final verification pass covers all six new user stories, with one owner for each story.
* The backlog, TA feedback, sprint planning, MVC Design, and Wow Factor pages have been updated. The CRC cards, UML, UI mockups, and storyboard still need their final content.
* The presentation rehearsal will follow a campsite reservation from discovery through booking, then show how owners and admins use the app.

## Action Items

* **All members:** Verify your assigned story and record the result in the Sprint 5 review.
* **All members:** Rerun the relevant tests after fixes and record any issues that remain open.
* **All members:** Finish the remaining wiki pages and check their links from Home.
* **All members:** Rehearse the live presentation, agree on who presents each part, and time the full run.
```