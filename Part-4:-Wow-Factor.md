***Our Wow Factor in Events is an enhanced in-app messaging system for campsite owners and entrants. Building on the reservation conversations introduced in Part 3, participants can exchange messages in real time, react with emojis, send emojis and photos, and see new-message alerts while using the app. This helps owners and entrants coordinate check-in, share directions, and acknowledge changes to their plans in the same conversation.***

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

## Classes involved

- `Chat`, `ChatMessage`, `ChatRules`, `ChatReactions`, `InboxRow` (model)
- `SocialRepository`, `FirestoreEventsStore` (data)
- `ChatViewModel`, `InboxViewModel`, `NotifyViewModel`, `AdminLogsViewModel` (controller)
- `Chat.kt`, `ChatPhotos.kt`, `ChatReactionViews.kt`, `Social.kt`, `NotifyWaitlist.kt`, `Moderation.kt` (view)
- `NewMessageBannerHost`, `BackgroundSync`, `LocalNotifier` (notifications)

See [Part 4: CRC Cards](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-4:-CRC-Cards) (Messaging card) and [Part 4: MVC Design](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-4:-MVC-Design).

## UI Mockups

The following mockups show the Part 4 messaging enhancements from the entrant and campsite owner perspectives. See [Part 4: UI Mockups](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-4:-UI-Mockups) for the full design.

### Entrant messaging

<table width="100%">
<tr>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-MESSAGES.png" width="160" alt="Messages"><br><b>Messages</b><br><sub>View conversations and unread counts.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CHAT-PICK.png" width="160" alt="Choose an owner"><br><b>Choose an owner</b><br><sub>Choose an owner in a shared lottery.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CHAT.png" width="160" alt="Chat with owner"><br><b>Chat with owner</b><br><sub>Two-way chat for eligible entrants.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CHAT-KB.png" width="160" alt="Compose a message"><br><b>Compose a message</b><br><sub>Type and send a reply to the owner.</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CHAT-NOTICE.png" width="160" alt="Notices only"><br><b>Notices only</b><br><sub>Read owner announcements when replies are unavailable.</sub></td>
<td width="25%"></td>
<td width="25%"></td>
<td width="25%"></td>
</tr>
</table>

### Campsite owner messaging

<table width="100%">
<tr>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-INBOX.png" width="160" alt="Owner inbox"><br><b>Owner inbox</b><br><sub>View guest conversations and sent announcements.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-INBOX-UNREAD.png" width="160" alt="Unread messages"><br><b>Unread messages</b><br><sub>Unread counts on guest conversations.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-INBOX-EMPTY.png" width="160" alt="Empty inbox"><br><b>Empty inbox</b><br><sub>No conversations to display yet.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-INBOX-SENT.png" width="160" alt="Sent announcements"><br><b>Sent announcements</b><br><sub>Review announcements sent to lottery entrants.</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-CHAT.png" width="160" alt="Chat with entrant"><br><b>Chat with entrant</b><br><sub>Owner side of an eligible conversation.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-CHAT-KB.png" width="160" alt="Compose a reply"><br><b>Compose a reply</b><br><sub>Owner typing a message to an entrant.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-CHAT-NOTICE.png" width="160" alt="Notices only"><br><b>Notices only</b><br><sub>Announcement history before two-way replies are available.</sub></td>
<td width="25%"></td>
</tr>
</table>

### Photo and emoji messages & reactions

<table width="100%">
<tr>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CHAT-REACT.png" width="160" alt="Reaction picker"><br><b>Reaction picker</b><br><sub>Long-press a message to choose an emoji reaction.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CHAT-REACTED.png" width="160" alt="Photos, emojis and reactions"><br><b>Photos, emojis and reactions</b><br><sub>Conversation showing a photo, an emoji message and reactions.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-CHAT-REACTED.png" width="160" alt="Owner reactions and emojis"><br><b>Owner reactions and emojis</b><br><sub>Owner conversation showing emoji messages and reaction counts.</sub></td>
<td width="25%"></td>
</tr>
</table>

### Message notifications & in-app banners

<table width="100%">
<tr>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-NOTIFS-CHAT.png" width="160" alt="Message notifications"><br><b>Message notifications</b><br><sub>Example message alerts in the entrant notification list.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-MESSAGE-BANNER.png" width="160" alt="New message banner"><br><b>New message banner</b><br><sub>In-app preview of an incoming text message.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-MESSAGE-BANNER-PHOTO.png" width="160" alt="Photo message banner"><br><b>Photo message banner</b><br><sub>Preview of an incoming photo message.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-MESSAGE-BANNER-EMOJI.png" width="160" alt="Emoji message banner"><br><b>Emoji message banner</b><br><sub>Preview of an incoming emoji message.</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-MESSAGE-BANNER-REACTION.png" width="160" alt="Reaction banner (design example)"><br><b>Reaction banner (design example)</b><br><sub>Illustrative reaction-only banner; not a current app trigger.</sub></td>
<td width="25%"></td>
<td width="25%"></td>
<td width="25%"></td>
</tr>
</table>

**Design note:** The reaction-only banner is illustrative. The current in-app banner responds to new unread messages, while reactions are available within the conversation.
