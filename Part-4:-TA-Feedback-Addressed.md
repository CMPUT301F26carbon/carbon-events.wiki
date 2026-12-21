***The TA rated all ten criteria Excellent in our Project Part 3 evaluation. The main recommendation for Part 4 was to extend our messaging wow factor beyond plain-text conversations. Below is the feedback and how we addressed it.***

## Wow Factor

| TA comment | How we addressed it | Where |
|---|---|---|
| Give the messaging system features beyond text. The TA suggested emoji, attachments, or voice messages as examples. | Guests and campsite owners can attach a photo from their gallery, send it with an optional caption, and tap it to view it full screen. They can also long-press a message or photo to choose from six emoji reactions. The conversation displays reaction counts, and users can remove their own reaction by tapping it again. | [Photo attachments — PR #245](https://github.com/CMPUT301F26carbon/carbon-events/pull/245), [Emoji reactions — PR #246](https://github.com/CMPUT301F26carbon/carbon-events/pull/246) |

## Product Backlog and Sprint Planning

| TA comment | How we addressed it | Where |
|---|---|---|
| Start Part 4 promptly because the final presentations are approaching. | We recorded the start of Part 4 work in the November 18 minutes and reviewed each member’s progress, integration issues, and next steps on November 25. The Part 4 backlog records the final status of the original 60 stories and the six stories added for the final checkpoint. | [Meeting Minutes 7](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Meeting-Minutes-7:-November-18,-2026), [Meeting Minutes 8](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Meeting-Minutes-8:-November-25,-2026), [Part 4 Product Backlog](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-4:-Product-Backlog) |

## Additional Comments

| TA comment | How we addressed it | Where |
|---|---|---|
| The wiki was easy to navigate, and the detailed deliverables, including the CRC cards and UML diagrams, made the app’s design clear. | We added a Part 4 section under Project Milestones on the wiki home page so the final checkpoint deliverables are accessible from the same place as the earlier work. | [Wiki Home](https://github.com/CMPUT301F26carbon/carbon-events/wiki#project-milestones) |
| The TA praised the unit and intent test coverage and encouraged us to keep it up. | We added intent tests for photos with and without captions, full-screen viewing, and adding and removing reactions. We also added Firebase emulator tests that check that chat participants can react and each participant can change only their own reaction. | [Photo intent tests](https://github.com/CMPUT301F26carbon/carbon-events/blob/prj_part-4/app/src/androidTest/java/com/carbon/events/ChatPhotosTest.kt), [Reaction intent tests](https://github.com/CMPUT301F26carbon/carbon-events/blob/prj_part-4/app/src/androidTest/java/com/carbon/events/ChatReactionViewsTest.kt), [Firebase reaction tests](https://github.com/CMPUT301F26carbon/carbon-events/blob/prj_part-4/app/src/test/java/com/carbon/events/ChatReactionFirestorePersistenceTest.kt) |