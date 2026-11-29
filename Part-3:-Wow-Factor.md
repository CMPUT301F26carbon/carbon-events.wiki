***Our wow factor is an in-app messaging tool between campsite owners and entrants. The base user stories only ask for an owner to message a user who is reserving (US 02.12.01) and for an admin to review message logs (US 03.12.01). Our messaging tool goes beyond these stories with the features below.***

## What it does

| Feature | Description |
|---|---|
| Two-way chat | Lottery winners can reply to the owner, not just receive messages. Both sides see the full conversation in real time through Firestore. |
| Owner announcements | The owner can send one announcement to every entrant who joined a lottery, without messaging each person. |
| Read-only notices | Entrants who did not win still receive the owner's announcements as a read-only notice thread. They can read it but cannot reply. |
| Access rules | Only lottery winners and the owner can send messages. This is enforced in the app and in the Firestore security rules, so other users cannot read or write a chat. |
| Unread counts | The inbox and the notification bell show how many unread messages each chat has. |
| New message banner | A banner appears when a new message arrives while the app is open. |
| Background notifications | New messages trigger a phone notification even when the app is closed, using a scheduled background check. |
| Admin moderation | Admins can review the message history for moderation (US 03.12.01). |

## User stories it builds on
* US 02.12.01: As a campsite owner, I want to message a user who is reserving my campsite.
* US 03.12.01: As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite.

## Classes involved
* `Chat`, `ChatMessage`, `ChatRules`, `InboxRow` (model)
* `SocialRepository`, `FirestoreEventsStore` (data)
* `ChatViewModel`, `InboxViewModel` (controller)
* `Social.kt` (view)
* `BackgroundSync`, `LocalNotifier` (background notifications)

See [Part 3: CRC Cards](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-CRC-Cards) (Messaging card) and [Part 3: MVC Design](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-MVC-Design).

## UI Mockups

<table>
<tr>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-CHAT.png" width="160" alt="E-CHAT"><br><b>Entrant chat</b><br><sub>Chat with the owner.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-CHAT.png" width="160" alt="O-CHAT"><br><b>Owner chat</b><br><sub>Owner messages a selected guest.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-INBOX.png" width="160" alt="O-INBOX"><br><b>Owner inbox</b><br><sub>All chats and sent notices.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-MESSAGES.png" width="160" alt="A-MESSAGES"><br><b>Admin message log</b><br><sub>Admins review messages.</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-MESSAGES.png" width="160" alt="E-MESSAGES"><br><b>Entrant inbox</b><br><sub>Every chat with a host.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-CHAT-NOTICE.png" width="160" alt="E-CHAT-NOTICE"><br><b>Notices only</b><br><sub>Not selected: read-only notices.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-CHAT-NOTICE.png" width="160" alt="O-CHAT-NOTICE"><br><b>Owner notices</b><br><sub>Notices until the guest is selected.</sub></td>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-MESSAGE-BANNER.png" width="160" alt="E-MESSAGE-BANNER"><br><b>New message banner</b><br><sub>Drops in when a message arrives.</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="25%"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-INBOX-UNREAD.png" width="160" alt="O-INBOX-UNREAD"><br><b>Unread counts</b><br><sub>Unread badge on each chat.</sub></td>
</tr>
</table>