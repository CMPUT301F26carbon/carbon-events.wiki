Our Wow Factor in Events is an enhanced in-app messaging system for campsite owners and entrants. Building on the reservation conversations introduced in Part 3, participants can exchange messages in real time, react with emojis, send emojis and photos, and see new-message alerts while using the app. This helps owners and entrants coordinate check-in, share directions, and acknowledge changes to their plans in the same conversation.

## What it does

| Feature | Description |
|---|---|
| Two-way chat | Eligible entrants and campsite owners can start a conversation from their bookings and see replies in real time. Each conversation stays with the entrant and campsite across eligible reservations. |
| Message reactions | Long-press a message or photo to add an emoji reaction, such as 👍 to acknowledge check-in instructions. The chat shows reaction counts, and tapping your reaction again removes it. |
| Emoji messages | Send an emoji on its own or with text. For example, send ⛺ to let the owner know you’ve arrived. |
| Picture messages | Attach a photo from your gallery, with an optional caption, to show the campsite entrance or a meeting spot. Tap the photo in the chat to view it full screen. |
| In-app message notifications | When a new message arrives in another conversation while you’re using Events, a banner shows a preview. Tap it to open the conversation. |
| Owner announcements | Owners can notify everyone in a lottery or choose an audience, such as entrants waiting for the draw. Recipients see the announcement in their campsite conversation, and owners can review it in the Sent tab. |
| Read-only notices | Entrants who are still waiting or were not selected can read and react to the owner’s notices but cannot send replies. Replying becomes available when they qualify for two-way chat. |
| Conversation access | The owner and entrant are the conversation participants. The app enables direct messaging when the entrant has a qualifying lottery win for the campsite. Administrators can review the conversation through the message log. |
| Unread message counts | The inbox shows the unread count for each conversation. Unread messages also contribute to the notification bell badge. Opening a conversation clears its unread count for you. |
| Background notifications | Scheduled background checks can show an Android notification for a recent unread message while Events is in the background, subject to notification preferences and Android permissions. |
| Administrator moderation | Administrators can filter message logs by owner and date range and open a read-only conversation for review. |

## User stories it builds on

- **US 01.14.01**: As an entrant, I want to message the campsite owner for a reservation that I have.
- **US 02.12.01**: As a campsite owner, I want to message a user who is reserving my campsite.
- **US 03.12.01**: As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite.

These stories cover sending reservation messages in either direction and reviewing message logs. The Wow Factor adds live conversation updates, reactions, emoji and photo messages, and in-app alerts for incoming replies. Owner waitlist notices and sent history support US 02.10.01 and US 02.10.02, and the phone notification preference supports US 01.10.01.

## Classes involved

- `Chat`, `ChatMessage`, `ChatRules`, `ChatReactions`, `InboxRow` (model)
- `SocialRepository`, `FirestoreEventsStore` (data)
- `ChatViewModel`, `InboxViewModel`, `NotifyViewModel`, `AdminLogsViewModel` (controller)
- `Chat.kt`, `ChatPhotos.kt`, `ChatReactionViews.kt`, `Social.kt`, `NotifyWaitlist.kt`, `Moderation.kt` (view)
- `NewMessageBannerHost`, `BackgroundSync`, `LocalNotifier` (notifications)

## UI Mockups