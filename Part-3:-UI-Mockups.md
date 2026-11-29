***These are the UI mockups for the app as it is at Project Part 3, organized like [Part 2: UI Mockups](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-2:-UI-Mockups). Screens marked **(Wow factor)** belong to our messaging tool ([Part 3: Wow Factor](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-Wow-Factor)).***

## Changes from Part 2

| Change | Screens |
|---|---|
| Removed: email verification and forgot password are on hold | S-VERIFY…, S-FORGOT…, S-NEW-PW…, S-PW-CONFIRM, S-START-PW-UPDATED |
| Removed: Events takes no payments; guests pay the owner at check-in | E-PAYMENT |
| Changed: owner bottom bar is now Campsites · Lotteries · Bookings · Inbox · Profile; + New moved to an Add button on the dashboard | All owner screens with a bottom bar, A-VIEW-OWNER |
| Added: continue with just this phone | S-ACCOUNT-PHONE, E-PROFILE-PHONE, E-DELETE-PHONE |
| Added: messaging tool (wow factor) | E-MESSAGES, E-CHAT-NOTICE, E-MESSAGE-BANNER, O-CHAT-NOTICE, O-INBOX-UNREAD |
| Added: report a campsite | E-REPORT |

## Launch & Account

### Splash & sign up (entrant)

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SPLASH.png" width="160" alt="S-SPLASH"><br><b>Loading</b><br><sub>App logo while it loads, then Welcome.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SPLASH-RETURNING.png" width="160" alt="S-SPLASH-RETURNING"><br><b>Returning (entrant)</b><br><sub>Trusted device skips sign-in, opens Explore.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SPLASH-RETURNING-OWNER.png" width="160" alt="S-SPLASH-RETURNING-OWNER"><br><b>Returning (owner)</b><br><sub>Trusted device skips sign-in, opens the dashboard.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-WELCOME.png" width="160" alt="S-WELCOME"><br><b>Welcome</b><br><sub>First screen: get started or sign in.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-ACCOUNT.png" width="160" alt="S-ACCOUNT"><br><b>Create account</b><br><sub>Sign up with email, Google or device only.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-ACCOUNT-PHONE.png" width="160" alt="S-ACCOUNT-PHONE"><br><b>Continue with this phone</b><br><sub>New: use the app without an email or password.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-EMPTY.png" width="160" alt="S-SIGNUP-EMPTY"><br><b>Sign up (empty)</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-NAME-KB.png" width="160" alt="S-SIGNUP-NAME-KB"><br><b>Typing full name</b><br><sub>Keyboard open while typing the name.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-NAME.png" width="160" alt="S-SIGNUP-NAME"><br><b>Full name entered</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-EMAIL-KB.png" width="160" alt="S-SIGNUP-EMAIL-KB"><br><b>Typing email</b><br><sub>Keyboard open while typing the email.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-EMAIL.png" width="160" alt="S-SIGNUP-EMAIL"><br><b>Email entered</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-PASSWORD-KB.png" width="160" alt="S-SIGNUP-PASSWORD-KB"><br><b>Typing password</b><br><sub>Keyboard open while typing the password.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-PASSWORD.png" width="160" alt="S-SIGNUP-PASSWORD"><br><b>Password entered</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-PHONE-KB.png" width="160" alt="S-SIGNUP-PHONE-KB"><br><b>Typing phone</b><br><sub>Number keypad open for the optional phone number.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-PHONE.png" width="160" alt="S-SIGNUP-PHONE"><br><b>Phone entered</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-AGE-KB.png" width="160" alt="S-SIGNUP-AGE-KB"><br><b>Typing age</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP.png" width="160" alt="S-SIGNUP"><br><b>Your details</b><br><sub>Details complete; next are the terms.</sub></td>
</tr>
</table>

### Sign up (campsite owner)

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-OWNER-EMPTY.png" width="160" alt="S-SIGNUP-OWNER-EMPTY"><br><b>Owner sign up (empty)</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-OWNER-NAME-KB.png" width="160" alt="S-SIGNUP-OWNER-NAME-KB"><br><b>Typing full name</b><br><sub>Keyboard open while typing the name.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-OWNER-NAME.png" width="160" alt="S-SIGNUP-OWNER-NAME"><br><b>Full name entered</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-OWNER-EMAIL-KB.png" width="160" alt="S-SIGNUP-OWNER-EMAIL-KB"><br><b>Typing email</b><br><sub>Keyboard open while typing the email.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-OWNER-EMAIL.png" width="160" alt="S-SIGNUP-OWNER-EMAIL"><br><b>Email entered</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-OWNER-PASSWORD-KB.png" width="160" alt="S-SIGNUP-OWNER-PASSWORD-KB"><br><b>Typing password</b><br><sub>Keyboard open while typing the password.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-OWNER-PASSWORD.png" width="160" alt="S-SIGNUP-OWNER-PASSWORD"><br><b>Password entered</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-OWNER-PHONE-KB.png" width="160" alt="S-SIGNUP-OWNER-PHONE-KB"><br><b>Typing phone</b><br><sub>Number keypad open for the phone number.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-OWNER-PHONE.png" width="160" alt="S-SIGNUP-OWNER-PHONE"><br><b>Phone entered</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-OWNER-AGE-KB.png" width="160" alt="S-SIGNUP-OWNER-AGE-KB"><br><b>Typing age</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-SIGNUP-OWNER.png" width="160" alt="S-SIGNUP-OWNER"><br><b>Owner details</b></td>
</tr>
</table>

### Terms & notifications (entrant)

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-TERMS.png" width="160" alt="S-TERMS"><br><b>Terms &amp; policies</b><br><sub>Read the app policy; tick the box to accept.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-TERMS-AGREED.png" width="160" alt="S-TERMS-AGREED"><br><b>Terms accepted</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-TRUST.png" width="160" alt="S-TRUST"><br><b>Trust this device</b><br><sub>Trust the device to be identified by it next time.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-NOTIFS.png" width="160" alt="S-NOTIFS"><br><b>Notification preferences</b><br><sub>Choose which notifications to get or opt out.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-NOTIFS-LOTTERY-OFF.png" width="160" alt="S-NOTIFS-LOTTERY-OFF"><br><b>Lottery results off</b><br><sub>Lottery result notifications turned off.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-NOTIFS-RESERVATIONS-OFF.png" width="160" alt="S-NOTIFS-RESERVATIONS-OFF"><br><b>Reservation updates off</b><br><sub>Reservation update notifications turned off.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-NOTIFS-MESSAGES-OFF.png" width="160" alt="S-NOTIFS-MESSAGES-OFF"><br><b>Owner messages off</b><br><sub>Messages from campsite owners turned off.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-NOTIFS-NEWS-ON.png" width="160" alt="S-NOTIFS-NEWS-ON"><br><b>News &amp; tips on</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-NOTIFS-OPTOUT.png" width="160" alt="S-NOTIFS-OPTOUT"><br><b>Opted out</b><br><sub>Opting out turns every notification off.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-NOTIFS-PERM.png" width="160" alt="S-NOTIFS-PERM"><br><b>Permission</b><br><sub>Android asks to allow notifications.</sub></td>
</tr>
</table>

### Terms & notifications (owner)

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-TERMS-OWNER.png" width="160" alt="S-TERMS-OWNER"><br><b>Terms &amp; policies</b><br><sub>Owner reads and accepts the app policy.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-TERMS-OWNER-AGREED.png" width="160" alt="S-TERMS-OWNER-AGREED"><br><b>Terms accepted</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-TRUST-OWNER.png" width="160" alt="S-TRUST-OWNER"><br><b>Trust this device</b><br><sub>Owner chooses whether to trust this device.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-NOTIFS-OWNER.png" width="160" alt="S-NOTIFS-OWNER"><br><b>Notification preferences</b><br><sub>Owner picks which notifications to get.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-NOTIFS-OWNER-BOOKINGS-OFF.png" width="160" alt="S-NOTIFS-OWNER-BOOKINGS-OFF"><br><b>Bookings off</b><br><sub>New reservation notifications turned off.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-NOTIFS-OWNER-DRAWS-OFF.png" width="160" alt="S-NOTIFS-OWNER-DRAWS-OFF"><br><b>Lottery draws off</b><br><sub>Lottery draw notifications turned off.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-NOTIFS-OWNER-WAITLIST-OFF.png" width="160" alt="S-NOTIFS-OWNER-WAITLIST-OFF"><br><b>Waiting list activity off</b><br><sub>Waiting list notifications turned off.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-NOTIFS-OWNER-MESSAGES-OFF.png" width="160" alt="S-NOTIFS-OWNER-MESSAGES-OFF"><br><b>Messages from entrants off</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-NOTIFS-OWNER-PERM.png" width="160" alt="S-NOTIFS-OWNER-PERM"><br><b>Permission</b><br><sub>Android asks to allow notifications.</sub></td>
</tr>
</table>

### Sign in

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-EMPTY.png" width="160" alt="S-START-EMPTY"><br><b>Sign in (empty)</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-EMAIL-KB.png" width="160" alt="S-START-EMAIL-KB"><br><b>Typing email</b><br><sub>Keyboard with saved account chips (entrant, owner, admin).</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-EMAIL.png" width="160" alt="S-START-EMAIL"><br><b>Email entered</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-PASSWORD-KB.png" width="160" alt="S-START-PASSWORD-KB"><br><b>Typing password</b><br><sub>Keyboard open while typing the password.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START.png" width="160" alt="S-START"><br><b>Get started</b><br><sub>Sign in or create an account.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-NOREMEMBER.png" width="160" alt="S-START-NOREMEMBER"><br><b>Remember me off</b><br><sub>Session is not kept after closing the app.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-WRONG-PW.png" width="160" alt="S-START-WRONG-PW"><br><b>Incorrect password</b><br><sub>Inline error after a wrong password.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-TRUST-SIGNIN.png" width="160" alt="S-TRUST-SIGNIN"><br><b>Trust device (entrant)</b><br><sub>Trusted devices open Explore directly next time.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-OWNER-EMAIL-KB.png" width="160" alt="S-START-OWNER-EMAIL-KB"><br><b>Typing email (owner)</b><br><sub>Owner picks owner@carbon.ca on the keyboard.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-OWNER-EMAIL.png" width="160" alt="S-START-OWNER-EMAIL"><br><b>Email entered (owner)</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-OWNER-PASSWORD-KB.png" width="160" alt="S-START-OWNER-PASSWORD-KB"><br><b>Typing password (owner)</b><br><sub>Keyboard open for the owner password.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-OWNER.png" width="160" alt="S-START-OWNER"><br><b>Signed-in details (owner)</b><br><sub>Email and password filled; Sign in continues.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-TRUST-SIGNIN-OWNER.png" width="160" alt="S-TRUST-SIGNIN-OWNER"><br><b>Trust this device (owner)</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-ADMIN-EMAIL-KB.png" width="160" alt="S-START-ADMIN-EMAIL-KB"><br><b>Typing email (admin)</b><br><sub>Admin picks admin@carbon.ca on the keyboard.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-ADMIN-EMAIL.png" width="160" alt="S-START-ADMIN-EMAIL"><br><b>Email entered (admin)</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-ADMIN-PASSWORD-KB.png" width="160" alt="S-START-ADMIN-PASSWORD-KB"><br><b>Typing password (admin)</b><br><sub>Keyboard open for the admin password.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-START-ADMIN.png" width="160" alt="S-START-ADMIN"><br><b>Signed-in details (admin)</b><br><sub>Email and password filled; Sign in continues.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/launch/S-TRUST-SIGNIN-ADMIN.png" width="160" alt="S-TRUST-SIGNIN-ADMIN"><br><b>Trust this device (admin)</b></td>
</tr>
</table>

## Entrant

### Discover

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-HOME.png" width="160" alt="E-HOME"><br><b>Explore</b><br><sub>Search bar and campsites with active lotteries.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-HOME-SWIPED.png" width="160" alt="E-HOME-SWIPED"><br><b>Lottery 2 of 4</b><br><sub>Swiping through featured lotteries.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-HOME-SWIPED-3.png" width="160" alt="E-HOME-SWIPED-3"><br><b>Lottery 3 of 4</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-SEARCH-KB.png" width="160" alt="E-SEARCH-KB"><br><b>Typing search</b><br><sub>Keyboard open while searching for a place.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-SEARCH.png" width="160" alt="E-SEARCH"><br><b>Search results</b><br><sub>Campsites matching the search, no filters yet.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-FILTERS-START.png" width="160" alt="E-FILTERS-START"><br><b>Filters (location only)</b><br><sub>Filter sheet with only the location filled.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-FILTERS-LOCATION.png" width="160" alt="E-FILTERS-LOCATION"><br><b>Choose location</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-LOCATION-PERM.png" width="160" alt="E-LOCATION-PERM"><br><b>Permission</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-FILTERS-DATES-OPEN.png" width="160" alt="E-FILTERS-DATES-OPEN"><br><b>Calendar open</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-FILTERS-DATES-START.png" width="160" alt="E-FILTERS-DATES-START"><br><b>Check-in picked</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-FILTERS-DATES.png" width="160" alt="E-FILTERS-DATES"><br><b>Choose dates</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-FILTERS-STEP-DATES.png" width="160" alt="E-FILTERS-STEP-DATES"><br><b>Location + dates set</b><br><sub>Calendar closed, guests not set yet.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-FILTERS-STEP-GUESTS.png" width="160" alt="E-FILTERS-STEP-GUESTS"><br><b>4 guests, no vibe yet</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-FILTERS-STEP-VIBE.png" width="160" alt="E-FILTERS-STEP-VIBE"><br><b>Lakeside picked</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-FILTERS-STEP-FIREPIT.png" width="160" alt="E-FILTERS-STEP-FIREPIT"><br><b>Lakeside + Fire pit</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-FILTERS.png" width="160" alt="E-FILTERS"><br><b>Filters</b><br><sub>All filters set: location, dates, guests.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-FILTERS-RESET.png" width="160" alt="E-FILTERS-RESET"><br><b>Filters cleared</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-SEARCH-FILTERED.png" width="160" alt="E-SEARCH-FILTERED"><br><b>Filtered results</b><br><sub>Matching campsites: name, location, occupancy, rating.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-SEARCH-FILTERED-SCROLLED.png" width="160" alt="E-SEARCH-FILTERED-SCROLLED"><br><b>Scrolled to end</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-DETAILS.png" width="160" alt="E-DETAILS"><br><b>Campsite details</b><br><sub>Details, lottery window, waiting list and map.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-MAP.png" width="160" alt="E-MAP"><br><b>Campsite map</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-REPORT.png" width="160" alt="E-REPORT"><br><b>Report a campsite</b><br><sub>New: send a report about a campsite to the admins.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-SCAN-PERM.png" width="160" alt="E-SCAN-PERM"><br><b>Permission</b><br><sub>Android asks for camera access to scan.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-SCAN-SEARCHING.png" width="160" alt="E-SCAN-SEARCHING"><br><b>Looking for a QR code</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-SCAN.png" width="160" alt="E-SCAN"><br><b>Scan QR</b><br><sub>QR code found; opens the campsite details.</sub></td>
</tr>
</table>

### Lottery & Booking

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-DETAILS-JOINED.png" width="160" alt="E-DETAILS-JOINED"><br><b>Joined lottery</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-LEAVE-WAITLIST.png" width="160" alt="E-LEAVE-WAITLIST"><br><b>Leave waitlist?</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-DETAILS-LEFT.png" width="160" alt="E-DETAILS-LEFT"><br><b>Left the waiting list</b><br><sub>Back to Join lottery, waiting list count drops.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-LOTTERIES.png" width="160" alt="E-LOTTERIES"><br><b>My lotteries</b><br><sub>Each lottery&#x27;s status: in draw, won, not selected.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-LOTTERIES-RESULTS.png" width="160" alt="E-LOTTERIES-RESULTS"><br><b>Results</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-NOTIFS.png" width="160" alt="E-NOTIFS"><br><b>Notifications</b><br><sub>Lottery results and reservation confirmations.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-WON.png" width="160" alt="E-WON"><br><b>You won</b><br><sub>Choose a campsite and dates, or decline.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-WON-PICK.png" width="160" alt="E-WON-PICK"><br><b>Choosing a site</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-WON-SITE7-NODATES.png" width="160" alt="E-WON-SITE7-NODATES"><br><b>Campsite picked, no dates</b><br><sub>Calendar shows the available dates.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-WON-SITE7-CHECKIN.png" width="160" alt="E-WON-SITE7-CHECKIN"><br><b>Check-in picked</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-WON-SITE7-UNREAD.png" width="160" alt="E-WON-SITE7-UNREAD"><br><b>Rules not ticked</b><br><sub>Dates picked, rules not ticked; Reserve blocked.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-WON-SITE7.png" width="160" alt="E-WON-SITE7"><br><b>Ready to reserve</b><br><sub>Campsite, dates and rules confirmed.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-RULES.png" width="160" alt="E-RULES"><br><b>Rules &amp; policy</b><br><sub>Campsite rules and cancellation policy.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-RULES-AGREED.png" width="160" alt="E-RULES-AGREED"><br><b>Rules accepted</b><br><sub>Entrant confirms they read the rules.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-CONFIRMED.png" width="160" alt="E-CONFIRMED"><br><b>Reservation confirmed</b><br><sub>Confirmed by notification and downloadable CSV.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-BOOKINGS.png" width="160" alt="E-BOOKINGS"><br><b>My reservations</b><br><sub>Active and past reservations, CSV download, cancel.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-CANCEL.png" width="160" alt="E-CANCEL"><br><b>Cancel reservation?</b><br><sub>Confirm cancelling the reservation.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-CANCELLED.png" width="160" alt="E-CANCELLED"><br><b>Cancellation confirmed</b><br><sub>Confirmation by notification or CSV.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-PAST.png" width="160" alt="E-PAST"><br><b>Past reservations</b><br><sub>Past stays, incl. one rejected by the owner.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-RATE.png" width="160" alt="E-RATE"><br><b>Rate campsite</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-NOTIFS-CHAT.png" width="160" alt="E-NOTIFS-CHAT"><br><b>Owner message alerts (Wow factor)</b><br><sub>Message alerts from the campsite owner.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-CHAT.png" width="160" alt="E-CHAT"><br><b>Chat with owner (Wow factor)</b><br><sub>Entrant side of the owner–entrant chat.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-CHAT-NOTICE.png" width="160" alt="E-CHAT-NOTICE"><br><b>Notices only (Wow factor)</b><br><sub>New: not selected, so the owner&#x27;s notices are read-only.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-MESSAGES.png" width="160" alt="E-MESSAGES"><br><b>Messages (Wow factor)</b><br><sub>New: entrant inbox with every chat and unread counts.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-MESSAGE-BANNER.png" width="160" alt="E-MESSAGE-BANNER"><br><b>New message banner (Wow factor)</b><br><sub>New: banner at the top when a message arrives.</sub></td>
</tr>
</table>

### Edge cases & confirmations

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-NO-LOTTERY.png" width="160" alt="E-NO-LOTTERY"><br><b>No active lottery</b><br><sub>Listed for the dates, but no active lottery.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-NO-LOTTERY-NOTIFY.png" width="160" alt="E-NO-LOTTERY-NOTIFY"><br><b>Notify me on</b><br><sub>Entrant asks to be told about the next lottery.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-DECLINE.png" width="160" alt="E-DECLINE"><br><b>Decline reservation</b><br><sub>Wanted dates already reserved, so decline.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-DECLINED.png" width="160" alt="E-DECLINED"><br><b>Spot declined</b><br><sub>The spot goes to the next entrant on the waiting list.</sub></td>
</tr>
</table>

### Profile, help & policies

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-PROFILE.png" width="160" alt="E-PROFILE"><br><b>Profile &amp; settings</b><br><sub>Edit, notifications, help, policies, sign out, delete.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-PROFILE-EDIT-CURRENT.png" width="160" alt="E-PROFILE-EDIT-CURRENT"><br><b>Current details</b><br><sub>Opens with the current name, email and phone.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-PROFILE-EDIT-EMAIL-CLEAR.png" width="160" alt="E-PROFILE-EDIT-EMAIL-CLEAR"><br><b>Deleting email</b><br><sub>Keyboard open, clearing the old email.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-PROFILE-EDIT-EMAIL-EMPTY.png" width="160" alt="E-PROFILE-EDIT-EMAIL-EMPTY"><br><b>Email required</b><br><sub>Empty email shows an error and Save is disabled.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-PROFILE-EDIT-EMAIL-KB.png" width="160" alt="E-PROFILE-EDIT-EMAIL-KB"><br><b>Typing new email</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-PROFILE-EDIT.png" width="160" alt="E-PROFILE-EDIT"><br><b>Edit profile</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-PHOTO.png" width="160" alt="E-PHOTO"><br><b>Profile photo</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-CAMERA-PERM.png" width="160" alt="E-CAMERA-PERM"><br><b>Permission</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-PHOTO-PERM.png" width="160" alt="E-PHOTO-PERM"><br><b>Permission</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-PROFILE-SAVED.png" width="160" alt="E-PROFILE-SAVED"><br><b>Profile updated</b><br><sub>Confirmation that the profile changes were saved.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-PROFILE-NOTIFS-OFF.png" width="160" alt="E-PROFILE-NOTIFS-OFF"><br><b>Notifications off</b><br><sub>Entrant opted out of notifications.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-HELP-CLOSED.png" width="160" alt="E-HELP-CLOSED"><br><b>Help &amp; Support (all closed)</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-HELP.png" width="160" alt="E-HELP"><br><b>Help &amp; support</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-HELP-BOOKINGS.png" width="160" alt="E-HELP-BOOKINGS"><br><b>Bookings questions</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-HELP-REFUNDS.png" width="160" alt="E-HELP-REFUNDS"><br><b>Help (refunds)</b><br><sub>Questions about cancellations and refunds.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-HELP-SEARCH-KB.png" width="160" alt="E-HELP-SEARCH-KB"><br><b>Typing help search</b><br><sub>Keyboard open while searching help.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-HELP-SEARCH-RESULTS.png" width="160" alt="E-HELP-SEARCH-RESULTS"><br><b>Results for “refund”</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-HELP-SEARCH.png" width="160" alt="E-HELP-SEARCH"><br><b>Search results</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-POLICY.png" width="160" alt="E-POLICY"><br><b>Policy &amp; guidelines</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-POLICY-GUIDELINES.png" width="160" alt="E-POLICY-GUIDELINES"><br><b>Community guidelines</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-SIGNOUT.png" width="160" alt="E-SIGNOUT"><br><b>Sign out?</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-DELETE.png" width="160" alt="E-DELETE"><br><b>Delete profile (blank)</b><br><sub>Type your email to confirm; button stays grey.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-DELETE-KB.png" width="160" alt="E-DELETE-KB"><br><b>Typing email</b><br><sub>Keyboard open while typing the email.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-DELETE-TYPED.png" width="160" alt="E-DELETE-TYPED"><br><b>Email matches</b><br><sub>Delete profile turns red and can be tapped.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-PROFILE-PHONE.png" width="160" alt="E-PROFILE-PHONE"><br><b>Phone-only profile</b><br><sub>New: profile for an entrant signed in with this phone only.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/entrant/E-DELETE-PHONE.png" width="160" alt="E-DELETE-PHONE"><br><b>Delete profile (phone only)</b><br><sub>New: type DELETE to confirm when there is no email.</sub></td>
</tr>
</table>

## Campsite Owner

### Campsites

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-HOME.png" width="160" alt="O-HOME"><br><b>Owner dashboard</b><br><sub>Owner home: my campsites with lottery / booking status. Add starts a new campsite.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-EDIT-EMPTY.png" width="160" alt="O-EDIT-EMPTY"><br><b>New campsite (blank)</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-EDIT-NAME-KB.png" width="160" alt="O-EDIT-NAME-KB"><br><b>Typing name</b><br><sub>Keyboard open while typing the campsite name.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-EDIT-NAME.png" width="160" alt="O-EDIT-NAME"><br><b>Name entered</b><br><sub>Name filled in; next, choose the location.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-MAP.png" width="160" alt="O-MAP"><br><b>Set location</b><br><sub>Drop a pin to set the campsite&#x27;s map location.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-EDIT-LOCATION.png" width="160" alt="O-EDIT-LOCATION"><br><b>Location set</b><br><sub>Location and map preview filled in.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-EDIT-GUESTS.png" width="160" alt="O-EDIT-GUESTS"><br><b>Guests set</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-EDIT-AMENITIES-KB.png" width="160" alt="O-EDIT-AMENITIES-KB"><br><b>Typing description</b><br><sub>Keyboard open while typing the amenities description.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-EDIT-AMENITIES.png" width="160" alt="O-EDIT-AMENITIES"><br><b>Description entered</b><br><sub>Amenities entered; a tag is still needed.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-EDIT.png" width="160" alt="O-EDIT"><br><b>Register campsite</b><br><sub>Name, location, description, occupancy, map, image, tags.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-PHOTO-PERM.png" width="160" alt="O-PHOTO-PERM"><br><b>Photo permission</b><br><sub>Android asks to access photos for the optional promo image.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-TAGS-OPEN.png" width="160" alt="O-TAGS-OPEN"><br><b>Add tags (blank)</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-TAGS-KB.png" width="160" alt="O-TAGS-KB"><br><b>Typing tag</b><br><sub>Keyboard open while typing a new tag.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-TAGS-TYPED.png" width="160" alt="O-TAGS-TYPED"><br><b>Tag typed</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-TAGS.png" width="160" alt="O-TAGS"><br><b>Add tags</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-TAGS-PET-FRIENDLY.png" width="160" alt="O-TAGS-PET-FRIENDLY"><br><b>Pet friendly added</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-TAGS-FIRE-PITS.png" width="160" alt="O-TAGS-FIRE-PITS"><br><b>Fire pits added</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-TAGS-ACCESSIBLE.png" width="160" alt="O-TAGS-ACCESSIBLE"><br><b>Accessible added</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-TAGS-QUIET-HOURS.png" width="160" alt="O-TAGS-QUIET-HOURS"><br><b>Quiet hours added</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-TAGS-FAMILY-FRIENDLY.png" width="160" alt="O-TAGS-FAMILY-FRIENDLY"><br><b>Family friendly added</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-TAGS-WI-FI.png" width="160" alt="O-TAGS-WI-FI"><br><b>Wi-Fi added</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-EDIT-TAGGED.png" width="160" alt="O-EDIT-TAGGED"><br><b>Tags added</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-AVAILABILITY-EMPTY.png" width="160" alt="O-AVAILABILITY-EMPTY"><br><b>Availability (blank)</b><br><sub>Set price, cancellation policy and dates.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-AVAILABILITY-PRICE-KB.png" width="160" alt="O-AVAILABILITY-PRICE-KB"><br><b>Typing price</b><br><sub>Number keypad open for the price per night.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-AVAILABILITY-PRICE.png" width="160" alt="O-AVAILABILITY-PRICE"><br><b>Price set</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-AVAILABILITY-DATES-START.png" width="160" alt="O-AVAILABILITY-DATES-START"><br><b>First night picked</b><br><sub>Start date picked; end date is optional.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-AVAILABILITY-DATES.png" width="160" alt="O-AVAILABILITY-DATES"><br><b>Nights picked</b><br><sub>Availability set; cancellation policy still needed.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-AVAILABILITY.png" width="160" alt="O-AVAILABILITY"><br><b>Availability &amp; price</b><br><sub>Price, policy and dates set; Publish listing.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-PUBLISHED.png" width="160" alt="O-PUBLISHED"><br><b>Listing published</b><br><sub>Campsite is live with its unique promo QR code.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-MANAGE.png" width="160" alt="O-MANAGE"><br><b>Manage campsite</b><br><sub>Campsite details, QR code and lottery summary.</sub></td>
</tr>
</table>

### Lotteries

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERIES.png" width="160" alt="O-LOTTERIES"><br><b>My lotteries</b><br><sub>The owner&#x27;s live and drawn lotteries.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW-EMPTY.png" width="160" alt="O-LOTTERY-NEW-EMPTY"><br><b>New lottery (blank)</b><br><sub>Pick campsites; ones in an open lottery are greyed.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW-CAMPSITES.png" width="160" alt="O-LOTTERY-NEW-CAMPSITES"><br><b>2 campsites picked</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW-REG-EMPTY.png" width="160" alt="O-LOTTERY-NEW-REG-EMPTY"><br><b>Pick registration period</b><br><sub>Calendar for the registration period.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW-REG-START.png" width="160" alt="O-LOTTERY-NEW-REG-START"><br><b>Waitlist opens</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW-REG.png" width="160" alt="O-LOTTERY-NEW-REG"><br><b>Waitlist dates</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW-REG-SET.png" width="160" alt="O-LOTTERY-NEW-REG-SET"><br><b>Waitlist dates set</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW-BOOK-EMPTY.png" width="160" alt="O-LOTTERY-NEW-BOOK-EMPTY"><br><b>Pick booking period</b><br><sub>Booking period; only available nights can be picked.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW-BOOK-START.png" width="160" alt="O-LOTTERY-NEW-BOOK-START"><br><b>First night</b><br><sub>Start of the booking period picked.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW-BOOK.png" width="160" alt="O-LOTTERY-NEW-BOOK"><br><b>Stay dates</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW-BOOK-SET.png" width="160" alt="O-LOTTERY-NEW-BOOK-SET"><br><b>Stay dates set</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW-WINNERS-KB.png" width="160" alt="O-LOTTERY-NEW-WINNERS-KB"><br><b>Typing winners</b><br><sub>Number keypad for the number of winners.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW-WINNERS.png" width="160" alt="O-LOTTERY-NEW-WINNERS"><br><b>Winners set</b><br><sub>Winners set; waiting list cap is optional.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW-CAP-KB.png" width="160" alt="O-LOTTERY-NEW-CAP-KB"><br><b>Typing waitlist cap</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-NEW.png" width="160" alt="O-LOTTERY-NEW"><br><b>Lottery ready</b><br><sub>All settings filled; Publish lottery.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERIES-PUBLISHED.png" width="160" alt="O-LOTTERIES-PUBLISHED"><br><b>Lottery published</b><br><sub>New lottery appears in the list with a confirmation.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-WAITLIST.png" width="160" alt="O-WAITLIST"><br><b>Waitlist</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-NOTIFY-EMPTY.png" width="160" alt="O-NOTIFY-EMPTY"><br><b>Notify entrants (blank)</b><br><sub>Write a notification to the waiting list.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-NOTIFY-KB.png" width="160" alt="O-NOTIFY-KB"><br><b>Typing message</b><br><sub>Keyboard open while writing the notification.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-NOTIFY.png" width="160" alt="O-NOTIFY"><br><b>Notify entrants</b><br><sub>Message ready with a preview; Send notification.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-WAITLIST-NOTIFIED.png" width="160" alt="O-WAITLIST-NOTIFIED"><br><b>Waiting list notified</b><br><sub>Confirmation that the entrants were notified.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-EDIT.png" width="160" alt="O-LOTTERY-EDIT"><br><b>Edit lottery</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-LOTTERY-EDIT-DATES.png" width="160" alt="O-LOTTERY-EDIT-DATES"><br><b>Edit booking period</b><br><sub>Calendar for changing the booking period.</sub></td>
</tr>
</table>

### Reservations & messages

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-BOOKINGS-START.png" width="160" alt="O-BOOKINGS-START"><br><b>Pick a campsite</b><br><sub>Choose which campsite&#x27;s reservations to view.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-BOOKINGS.png" width="160" alt="O-BOOKINGS"><br><b>Reservations</b><br><sub>Booked dates and active reservations, paid / unpaid.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-BOOKINGS-CAMPSITE.png" width="160" alt="O-BOOKINGS-CAMPSITE"><br><b>Switch campsite</b><br><sub>Pick another campsite&#x27;s reservations.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-REJECT-EMPTY.png" width="160" alt="O-REJECT-EMPTY"><br><b>Reject (blank)</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-REJECT-REASON.png" width="160" alt="O-REJECT-REASON"><br><b>Reason picked</b><br><sub>Reason chosen, e.g. fire / safety warning.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-REJECT-REFUND.png" width="160" alt="O-REJECT-REFUND"><br><b>Refund picked</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-REJECT-KB.png" width="160" alt="O-REJECT-KB"><br><b>Typing message</b><br><sub>Keyboard open for the message to the entrant.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-REJECT.png" width="160" alt="O-REJECT"><br><b>Reject reservation</b><br><sub>Reason, refund and message filled in.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-REJECT-CONFIRM.png" width="160" alt="O-REJECT-CONFIRM"><br><b>Confirm reject</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-BOOKINGS-REJECTED.png" width="160" alt="O-BOOKINGS-REJECTED"><br><b>Reservation rejected</b><br><sub>Reservation removed with a refund confirmation.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-BOOKINGS-PAST.png" width="160" alt="O-BOOKINGS-PAST"><br><b>Past reservations</b><br><sub>Past stays: completed, rated or no-show.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-BOOKINGS-CANCELLED.png" width="160" alt="O-BOOKINGS-CANCELLED"><br><b>Cancelled reservations</b><br><sub>Cancelled by the entrant or rejected by the owner.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-INBOX.png" width="160" alt="O-INBOX"><br><b>Inbox (Wow factor)</b><br><sub>Chats with guests and notifications you sent; Profile is now a tab.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-CHAT.png" width="160" alt="O-CHAT"><br><b>Message entrant (Wow factor)</b><br><sub>Owner messages an entrant who reserved.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-CHAT-NOTICE.png" width="160" alt="O-CHAT-NOTICE"><br><b>Notices only (Wow factor)</b><br><sub>New: owner can send notices until the guest is selected.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-INBOX-UNREAD.png" width="160" alt="O-INBOX-UNREAD"><br><b>Messages (unread counts) (Wow factor)</b><br><sub>New: unread count on each chat.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/owner/O-PROFILE.png" width="160" alt="O-PROFILE"><br><b>Owner profile</b><br><sub>Owner profile, opened from the Profile tab.</sub></td>
</tr>
</table>

## Administrator

### Campsites

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-CAMPSITES.png" width="160" alt="A-CAMPSITES"><br><b>Browse campsites</b><br><sub>All campsites with search and filters.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-CAMPSITES-FLAGGED.png" width="160" alt="A-CAMPSITES-FLAGGED"><br><b>Flagged filter</b><br><sub>Only campsites the admin flagged for review.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-CAMPSITES-LIVE.png" width="160" alt="A-CAMPSITES-LIVE"><br><b>Live lotteries filter</b><br><sub>Only campsites with an active lottery.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-CAMPSITES-SEARCH-KB.png" width="160" alt="A-CAMPSITES-SEARCH-KB"><br><b>Typing search</b><br><sub>Keyboard open while searching campsites.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-CAMPSITES-SEARCH.png" width="160" alt="A-CAMPSITES-SEARCH"><br><b>Search results</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-CAMPSITE-DETAIL.png" width="160" alt="A-CAMPSITE-DETAIL"><br><b>Campsite status</b><br><sub>Lottery, reservations, rating and owner; flag or remove.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-CAMPSITE-FLAGGED.png" width="160" alt="A-CAMPSITE-FLAGGED"><br><b>Campsite flagged</b><br><sub>Flagged for review; can be unflagged or removed.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-REMOVE.png" width="160" alt="A-REMOVE"><br><b>Remove campsite</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-REMOVE-OWNER.png" width="160" alt="A-REMOVE-OWNER"><br><b>Remove campsite + owner</b><br><sub>Also remove the policy-violating owner.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-CAMPSITES-REMOVED.png" width="160" alt="A-CAMPSITES-REMOVED"><br><b>Campsite removed</b><br><sub>Campsite gone from the list with a confirmation.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-CAMPSITES-REMOVED-OWNER.png" width="160" alt="A-CAMPSITES-REMOVED-OWNER"><br><b>Campsite + owner removed</b><br><sub>All of that owner&#x27;s campsites are gone.</sub></td>
</tr>
</table>

### Profiles

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-PROFILES-ENTRANTS.png" width="160" alt="A-PROFILES-ENTRANTS"><br><b>Browse entrants</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-ENTRANT-DETAIL.png" width="160" alt="A-ENTRANT-DETAIL"><br><b>Entrant profile</b><br><sub>Activity (cancellations, no-shows) and reservations.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-ENTRANT-WARNED.png" width="160" alt="A-ENTRANT-WARNED"><br><b>Warning sent</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-REMOVE-PROFILE.png" width="160" alt="A-REMOVE-PROFILE"><br><b>Remove profile?</b><br><sub>Confirm removing the entrant profile.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-REMOVE-PROFILE-BLOCK.png" width="160" alt="A-REMOVE-PROFILE-BLOCK"><br><b>Remove + block device</b><br><sub>Also block the device from signing up again.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-PROFILES-ENTRANTS-REMOVED.png" width="160" alt="A-PROFILES-ENTRANTS-REMOVED"><br><b>Profile removed</b><br><sub>Entrant gone from the list with a confirmation.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-PROFILES-ENTRANTS-BLOCKED.png" width="160" alt="A-PROFILES-ENTRANTS-BLOCKED"><br><b>Removed + device blocked</b><br><sub>Confirmation that the device is blocked.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-PROFILES.png" width="160" alt="A-PROFILES"><br><b>Browse profiles</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-PROFILES-SEARCH-KB.png" width="160" alt="A-PROFILES-SEARCH-KB"><br><b>Typing search</b><br><sub>Keyboard open while searching profiles.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-PROFILES-SEARCH.png" width="160" alt="A-PROFILES-SEARCH"><br><b>Search results</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-PROFILE-DETAIL.png" width="160" alt="A-PROFILE-DETAIL"><br><b>Owner profile</b><br><sub>Owner activity and campsites; warn or remove.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-PROFILE-WARNED.png" width="160" alt="A-PROFILE-WARNED"><br><b>Warning sent</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-REMOVE-OWNER-PROFILE.png" width="160" alt="A-REMOVE-OWNER-PROFILE"><br><b>Remove owner?</b><br><sub>Confirm removing the owner and their campsites.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-PROFILES-OWNER-REMOVED.png" width="160" alt="A-PROFILES-OWNER-REMOVED"><br><b>Owner removed</b><br><sub>Owner gone; their entrants are refunded.</sub></td>
</tr>
</table>

### Images

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-IMAGES.png" width="160" alt="A-IMAGES"><br><b>Browse images</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-IMAGES-FOLDER.png" width="160" alt="A-IMAGES-FOLDER"><br><b>Campsite folder</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-IMAGE-DETAIL.png" width="160" alt="A-IMAGE-DETAIL"><br><b>Image details</b><br><sub>Who uploaded the image and when; remove.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-IMAGE-REMOVE.png" width="160" alt="A-IMAGE-REMOVE"><br><b>Remove image?</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-IMAGES-FOLDER-REMOVED.png" width="160" alt="A-IMAGES-FOLDER-REMOVED"><br><b>Image removed</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-IMAGES-PROFILE.png" width="160" alt="A-IMAGES-PROFILE"><br><b>Profile photos</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-IMAGE-PROFILE-DETAIL.png" width="160" alt="A-IMAGE-PROFILE-DETAIL"><br><b>Profile photo</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-IMAGE-PROFILE-REMOVE.png" width="160" alt="A-IMAGE-PROFILE-REMOVE"><br><b>Remove profile image?</b><br><sub>Confirm removing the profile image.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-IMAGES-PROFILE-REMOVED.png" width="160" alt="A-IMAGES-PROFILE-REMOVED"><br><b>Profile photo removed</b></td>
</tr>
</table>

### Logs & messages

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-LOGS.png" width="160" alt="A-LOGS"><br><b>Notification log</b><br><sub>Every notification sent, last 7 days.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-LOGS-DATES.png" width="160" alt="A-LOGS-DATES"><br><b>Log date range</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-LOGS-DATES-14.png" width="160" alt="A-LOGS-DATES-14"><br><b>Last 14 days</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-LOGS-14.png" width="160" alt="A-LOGS-14"><br><b>Logs (last 14 days)</b></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-MESSAGES.png" width="160" alt="A-MESSAGES"><br><b>Message log (Wow factor)</b><br><sub>Every message from owners to entrants who reserved.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-MESSAGES-FLAGGED.png" width="160" alt="A-MESSAGES-FLAGGED"><br><b>Flagged messages</b><br><sub>Flagged messages, e.g. off-platform payment request.</sub></td>
</tr>
</table>

### Account

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-ACCOUNT.png" width="160" alt="A-ACCOUNT"><br><b>Admin account</b><br><sub>Admin profile with the role switch.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-VIEW-ENTRANT.png" width="160" alt="A-VIEW-ENTRANT"><br><b>Admin viewing as entrant</b></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/prj_part-3/images/part3/ui/admin/A-VIEW-OWNER.png" width="160" alt="A-VIEW-OWNER"><br><b>Admin as campsite owner</b><br><sub>Admin using the owner role, with the owner&#x27;s bottom bar.</sub></td>
</tr>
</table>