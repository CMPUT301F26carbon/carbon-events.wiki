```markdown
***These are the weekly sprints for Project Part 4, continuing the sprint numbering from [Part 3: Sprint Planning and Reviews](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-Sprint-Planning-and-Reviews). Each sprint runs from one lab meeting to the next. The planning tables record who owns each story, and the reviews summarize progress and follow-up work. Full notes are in the linked meeting minutes.***

## Sprint 4: November 18 – November 24, 2026

**Planning:** [Meeting 7: November 18, 2026](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Meeting-Minutes-7:-November-18,-2026)

We demonstrated the Part 3 app with 30 of the original 60 stories, received TA feedback, and continued with the remaining 30 stories. Each member carried forward the five stories assigned during Part 3 planning.

| Assigned to | User stories planned |
|---|---|
| Ansh | US 01.01.02, US 01.01.03, US 01.11.01, US 01.13.01, US 03.11.01 |
| Suvir | US 01.04.01, US 01.04.02, US 01.04.03, US 01.05.01, US 01.05.02 |
| Vaibhav | US 01.06.01, US 01.06.02, US 01.07.01, US 01.07.02, US 02.04.07 |
| Aditya | US 02.04.02, US 02.10.01, US 02.10.02, US 02.11.01, US 03.08.01 |
| Rayner | US 01.08.01, US 01.10.01, US 02.07.03, US 02.08.01, US 02.12.01 |
| Tausif | US 03.02.01, US 03.03.01, US 03.06.01, US 03.07.01, US 03.12.01 |

The Part 4 plan also assigns one owner to each of the six stories added in the [course project description](https://ualberta-cmput301.github.io/projects/project_problem_descr.html).

| Assigned to | New user story |
|---|---|
| Ansh | US 01.13.02 — Post a written campsite review |
| Suvir | US 01.14.01 — Message the campsite owner about an existing reservation |
| Vaibhav | US 03.09.01 — Remove a campsite rating that violates app policy |
| Aditya | US 02.04.08 — List campsites in a shared lottery with other owners |
| Rayner | US 01.08.02 — Add, update, or remove a profile image |
| Tausif | US 03.10.01 — Remove a written campsite review that violates app policy |

Other tasks for this sprint:

* Address feedback from the Part 3 demo, including offline startup and sign-up on a previously used phone.
* Add tests for the reservation, lottery, profile, and admin flows. Run the relevant Firebase access-rule tests in CI.
* Keep KDoc and the final backlog, UML, CRC cards, mockups, and storyboards in sync with the implementation.

**Review:** [Meeting 8: November 25, 2026](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Meeting-Minutes-8:-November-25,-2026)

* The team reported implementing the remaining 30 original stories, including booking and cancellation, owner lottery management, and admin moderation and logs.
* We reviewed fixes made after the Part 3 demo, including startup and sign-in changes, keeping screen state through rotation, and improving tablet layouts and touch targets.
* We reviewed progress on shared-owner lottery invitations, written reviews, and rating and review moderation. Messaging also gained gallery photos, full-screen photo viewing, and emoji reactions.
* Integration testing exposed issues that needed another pass, including overlapping lottery stay periods, booking deadlines, cancellation wording, and account and device cleanup.

## Sprint 5: November 25 – December 1, 2026

**Planning:** [Meeting 8: November 25, 2026](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Meeting-Minutes-8:-November-25,-2026)

The sprint focuses on resolving integration bugs, finishing and verifying the six new stories, and bringing the wiki up to date for the final checkpoint.

| Assigned to | User story and tasks planned |
|---|---|
| Ansh | **US 01.13.02** — Verify that eligible guests can post written reviews and that the reviews appear on Campsite Details. Recheck filters, campsite details, and rating eligibility. |
| Suvir | **US 01.14.01** — Verify guest-to-owner messaging from a reservation with Rayner and Tausif. Help test shared-owner invitations and investigate booking and notification regressions. |
| Vaibhav | **US 03.09.01** — Verify that removing a rating updates the campsite’s rating count and average. Recheck cancellation, waitlist capacity, booking deadlines, and overlapping stay periods. |
| Aditya | **US 02.04.08** — Verify shared-owner invitations and what happens when an owner accepts after entrants have already joined. Recheck the lottery form, tablet layouts, and touch targets. |
| Rayner | **US 01.08.02** — Verify adding, replacing, and removing profile images with Tausif. Retest profile deletion, trusted-device sessions, and owner reservation workflows. |
| Tausif | **US 03.10.01** — Verify that removing written review text preserves the star rating. Recheck moderation, account, and messaging permissions against the Firebase rules. |

Other tasks for this sprint:

* Add regression tests for the bugs found during integration and rerun the relevant unit, intent, and Firebase emulator tests.
* Update the backlog, UML, CRC cards, UI mockups, and storyboards to reflect the final app.
* Document the photo and emoji reaction features added in response to the TA’s messaging feedback.

**Review:** At the next lab meeting. Review notes are pending.
```