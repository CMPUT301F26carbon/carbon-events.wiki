***These are the Project Part 4 UI mockups for Events, organized like [Part 3: UI Mockups](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-3:-UI-Mockups). Screens marked **(Wow factor)** show the messaging enhancements described in [Part 4: Wow Factor](https://github.com/CMPUT301F26carbon/carbon-events/wiki/Part-4:-Wow-Factor). See the [updated Figma design](https://www.figma.com/design/i1JPePIj2hsjKGcYLI0IFb/LodgeIt?node-id=0-1&p=f&t=ntdAXlFkkYRcePDF-0) and the [Part 4 storyboards](https://www.figma.com/design/i1JPePIj2hsjKGcYLI0IFb/LodgeIt?node-id=1106-54264).***

## Changes from Part 3

| Change | Screens |
|---|---|
| Replaced device-only signup and the separate Google choice with email or phone-number signup and sign-in. Trusting a device still lets it reopen the account. | S-ACCOUNT, S-DETAILS-PHONE…, S-TERMS-PHONE…, S-START-PHONE…, S-TRUST… |
| Removed the onboarding notification-preference walkthrough, its permission mockups and the Remember Me variant. Profile retains a Notifications switch. | S-NOTIFS…, S-START-NOREMEMBER, E-PROFILE-NOTIFS-OFF |
| Added trusted-device lists and log-out-all confirmation for entrant, owner and administrator. | E/O/A-TRUSTED, E/O/A-LOGOUT-ALL |
| Updated campsite discovery and added name search, empty states, retry and manual campsite-code entry. | E-HOME, E-SEARCH…, E-SCAN-CODE, E-LOAD-ERROR, E-LOTTERIES-EMPTY, E-BOOKINGS-EMPTY |
| Replaced campsite-level waitlist walkthroughs with dedicated lottery details, a participating-campsite dropdown and per-lottery joined and leave states. The winner flow chooses a campsite and dates. | E-DETAILS-LOTTERIES, E-LOTTERY…, E-WON-CAMPSITE… |
| Updated confirmations and receipts for simulated CarbonPay payments and refunds. The rating form now includes a written review. | E-CONFIRMED, E-CANCELLED, O-REJECT…, E-RATE, E-RATE-KB |
| Expanded lottery setup and editing with nightly spots, shared-lottery invitations and early closure. Sent announcements are shown in the owner inbox. Added more owner booking and deletion states. | O-LOTTERY-NEW…, O-LOTTERY-EDIT…, O-INVITE…, O-WAITLIST-CLOSE, O-WAITLIST-CLOSED, O-BOOKINGS-SINGLE, O-INBOX…, O-DELETE-CAMPSITE |
| Expanded the messaging wow factor with photo and emoji messages, reactions, and more banner states. Added illustrative notification examples for entrants and owners. | E-CHAT…, O-CHAT…, E-MESSAGE-BANNER…, E/O-NOTIFS-ALL… |
| Added a combined rating-and-review removal confirmation and empty moderation states for administrators. | A-REVIEW-REMOVE, A-PROFILES-EMPTY, A-IMAGES-EMPTY, A-LOGS-EMPTY |

Shared account mockups are shown once. The entrant Trusted devices screen also covers owner and administrator accounts. The owner Log out of all devices confirmation also covers the administrator.

### Design and app differences

- **Account and alerts.** Android asks for notification permission when joining a lottery or enabling notifications in Profile. The notification example frames illustrate sample messages and do not establish which triggers ship. The legacy no-email profile and deletion states apply to accounts without an email. [Account flow](https://github.com/CMPUT301F26carbon/carbon-events/blob/cdde57e7dddab74edddc53768d2455a6afe243a6/app/src/main/java/com/carbon/events/ui/account/AccountScreens.kt#L65-L74) · [Lottery detail](https://github.com/CMPUT301F26carbon/carbon-events/blob/cdde57e7dddab74edddc53768d2455a6afe243a6/app/src/main/java/com/carbon/events/ui/entrant/LotteryPage.kt#L194-L205) · [Profile settings](https://github.com/CMPUT301F26carbon/carbon-events/blob/cdde57e7dddab74edddc53768d2455a6afe243a6/app/src/main/java/com/carbon/events/ui/account/Profile.kt#L129-L148) 
- **Payment.** CarbonPay is a demonstration. No real charge or refund occurs. The Android booking price line still says “pay at check-in” while the confirmation shows simulated payment. [Booking and confirmation](https://github.com/CMPUT301F26carbon/carbon-events/blob/cdde57e7dddab74edddc53768d2455a6afe243a6/app/src/main/java/com/carbon/events/ui/entrant/Booking.kt#L299-L405)
- **Owner availability and bookings.** The mockups show listing-level dates and campsite pickers. Android sets available stay windows on lotteries and filters bookings with campsite chips. [Availability](https://github.com/CMPUT301F26carbon/carbon-events/blob/cdde57e7dddab74edddc53768d2455a6afe243a6/app/src/main/java/com/carbon/events/ui/owner/Availability.kt#L103-L117) · [Owner bookings](https://github.com/CMPUT301F26carbon/carbon-events/blob/cdde57e7dddab74edddc53768d2455a6afe243a6/app/src/main/java/com/carbon/events/ui/owner/OwnerBookings.kt#L95-L104)
- **Profile photos.** Figma shows a Take photo option and permission states. Android opens the system photo picker for profile images. [Edit profile](https://github.com/CMPUT301F26carbon/carbon-events/blob/cdde57e7dddab74edddc53768d2455a6afe243a6/app/src/main/java/com/carbon/events/ui/account/EditProfile.kt#L43-L63)
- **Messaging alerts.** Figma shows a reaction-only banner. The current banner responds to new unread messages. Reactions are available in the conversation. [Banner trigger](https://github.com/CMPUT301F26carbon/carbon-events/blob/cdde57e7dddab74edddc53768d2455a6afe243a6/app/src/main/java/com/carbon/events/data/SocialData.kt#L225-L236)
- **Administrator moderation.** The mockups show a flagged-message view, grouped campsite images and removal of a campsite together with its owner. Android offers owner and time filters with read-only message histories, image grids, and separate campsite and owner removal actions. The combined rating-and-review action updates the average. The mockup also depicts a notice to the reviewer, which the app removal path does not send. [Administrator logs](https://github.com/CMPUT301F26carbon/carbon-events/blob/cdde57e7dddab74edddc53768d2455a6afe243a6/app/src/main/java/com/carbon/events/ui/admin/Moderation.kt#L94-L135) · [Message logs](https://github.com/CMPUT301F26carbon/carbon-events/blob/cdde57e7dddab74edddc53768d2455a6afe243a6/app/src/main/java/com/carbon/events/ui/admin/Moderation.kt#L205-L255) · [Campsite removal](https://github.com/CMPUT301F26carbon/carbon-events/blob/cdde57e7dddab74edddc53768d2455a6afe243a6/app/src/main/java/com/carbon/events/ui/admin/Admin.kt#L250-L255) · [Rating and review removal](https://github.com/CMPUT301F26carbon/carbon-events/blob/cdde57e7dddab74edddc53768d2455a6afe243a6/app/src/main/java/com/carbon/events/data/FirestoreEventsStore.kt#L618-L632)

## Launch & Account

### Splash & sign up (entrant)

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SPLASH.png" width="160" alt="Launch &amp; Account — Loading. App logo while it loads, then Welcome."><br><b>Loading</b><br><sub>App logo while it loads, then Welcome.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SPLASH-RETURNING.png" width="160" alt="Launch &amp; Account — Returning (entrant). Trusted device skips sign-in, opens Explore."><br><b>Returning (entrant)</b><br><sub>Trusted device skips sign-in, opens Explore.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SPLASH-RETURNING-OWNER.png" width="160" alt="Launch &amp; Account — Returning (owner). Trusted device skips sign-in, opens the dashboard."><br><b>Returning (owner)</b><br><sub>Trusted device skips sign-in, opens the dashboard.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-WELCOME.png" width="160" alt="Launch &amp; Account — Welcome. First screen: get started or sign in."><br><b>Welcome</b><br><sub>First screen: get started or sign in.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-ACCOUNT.png" width="160" alt="Launch &amp; Account — Create account. Choose email or phone number for sign-up."><br><b>Create account</b><br><sub>Choose email or phone number for sign-up.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-EMPTY.png" width="160" alt="Launch &amp; Account — Sign up. Start the entrant details form."><br><b>Sign up</b><br><sub>Start the entrant details form.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-NAME-KB.png" width="160" alt="Launch &amp; Account — Typing full name. Keyboard open while typing the name."><br><b>Typing full name</b><br><sub>Keyboard open while typing the name.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-NAME.png" width="160" alt="Launch &amp; Account — Full name entered. The entrant form shows the name before email and password are entered."><br><b>Full name entered</b><br><sub>The entrant form shows the name before email and password are entered.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-EMAIL-KB.png" width="160" alt="Launch &amp; Account — Typing email. Keyboard open while typing the email."><br><b>Typing email</b><br><sub>Keyboard open while typing the email.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-EMAIL.png" width="160" alt="Launch &amp; Account — Email entered. The entrant form shows the email address."><br><b>Email entered</b><br><sub>The entrant form shows the email address.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-PASSWORD-KB.png" width="160" alt="Launch &amp; Account — Typing password. Keyboard open while typing the password."><br><b>Typing password</b><br><sub>Keyboard open while typing the password.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-PASSWORD.png" width="160" alt="Launch &amp; Account — Password entered. The password field is filled and masked."><br><b>Password entered</b><br><sub>The password field is filled and masked.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-PHONE-KB.png" width="160" alt="Launch &amp; Account — Typing phone. Number keypad open for the optional phone number."><br><b>Typing phone</b><br><sub>Number keypad open for the optional phone number.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-PHONE.png" width="160" alt="Launch &amp; Account — Phone entered. The entrant form shows the supplied phone number."><br><b>Phone entered</b><br><sub>The entrant form shows the supplied phone number.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-AGE-KB.png" width="160" alt="Launch &amp; Account — Typing age. The numeric keypad is open for the age field."><br><b>Typing age</b><br><sub>The numeric keypad is open for the age field.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP.png" width="160" alt="Launch &amp; Account — Your details. Details complete; next are the terms."><br><b>Your details</b><br><sub>Details complete; next are the terms.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-DETAILS-PHONE.png" width="160" alt="Launch &amp; Account — Entrant sign-up by phone number. Enter a phone number and password. Email is optional."><br><b>Entrant sign-up by phone number</b><br><sub>Enter a phone number and password. Email is optional.</sub></td>
<td></td>
<td></td>
<td></td>
</tr>
</table>

### Sign up (campsite owner)

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-OWNER-EMPTY.png" width="160" alt="Launch &amp; Account — Owner sign-up. Start the campsite-owner details form."><br><b>Owner sign-up</b><br><sub>Start the campsite-owner details form.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-OWNER-NAME-KB.png" width="160" alt="Launch &amp; Account — Typing full name. Keyboard open while typing the name."><br><b>Typing full name</b><br><sub>Keyboard open while typing the name.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-OWNER-NAME.png" width="160" alt="Launch &amp; Account — Owner name entered. The owner form shows the name before email and password are entered."><br><b>Owner name entered</b><br><sub>The owner form shows the name before email and password are entered.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-OWNER-EMAIL-KB.png" width="160" alt="Launch &amp; Account — Typing email. Keyboard open while typing the email."><br><b>Typing email</b><br><sub>Keyboard open while typing the email.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-OWNER-EMAIL.png" width="160" alt="Launch &amp; Account — Owner email entered. The owner form shows the email address."><br><b>Owner email entered</b><br><sub>The owner form shows the email address.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-OWNER-PASSWORD-KB.png" width="160" alt="Launch &amp; Account — Typing password. Keyboard open while typing the password."><br><b>Typing password</b><br><sub>Keyboard open while typing the password.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-OWNER-PASSWORD.png" width="160" alt="Launch &amp; Account — Owner password entered. The password field is filled and masked."><br><b>Owner password entered</b><br><sub>The password field is filled and masked.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-OWNER-PHONE-KB.png" width="160" alt="Launch &amp; Account — Typing phone. Number keypad open for the phone number."><br><b>Typing phone</b><br><sub>Number keypad open for the phone number.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-OWNER-PHONE.png" width="160" alt="Launch &amp; Account — Owner phone entered. The owner form shows the supplied phone number."><br><b>Owner phone entered</b><br><sub>The owner form shows the supplied phone number.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-OWNER-AGE-KB.png" width="160" alt="Launch &amp; Account — Typing owner age. The numeric keypad is open for the age field."><br><b>Typing owner age</b><br><sub>The numeric keypad is open for the age field.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-SIGNUP-OWNER.png" width="160" alt="Launch &amp; Account — Owner details complete. Continue to the terms from the completed owner form."><br><b>Owner details complete</b><br><sub>Continue to the terms from the completed owner form.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-DETAILS-PHONE-OWNER.png" width="160" alt="Launch &amp; Account — Owner sign-up by phone number. Enter owner details using a phone number and password."><br><b>Owner sign-up by phone number</b><br><sub>Enter owner details using a phone number and password.</sub></td>
</tr>
</table>

### Terms & device trust

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-TERMS.png" width="160" alt="Launch &amp; Account — Entrant terms and policies. Review and accept the shared terms for email and phone-number signup."><br><b>Entrant terms and policies</b><br><sub>Review and accept the shared terms for email and phone-number signup.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-TERMS-AGREED.png" width="160" alt="Launch &amp; Account — Entrant terms accepted. The checked agreement enables the next step."><br><b>Entrant terms accepted</b><br><sub>The checked agreement enables the next step.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-TRUST.png" width="160" alt="Launch &amp; Account — Trust this device. Trust the device to be identified by it next time."><br><b>Trust this device</b><br><sub>Trust the device to be identified by it next time.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-TERMS-OWNER.png" width="160" alt="Launch &amp; Account — Terms &amp; policies. Owner reads and accepts the app policy."><br><b>Terms &amp; policies</b><br><sub>Owner reads and accepts the app policy.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-TERMS-OWNER-AGREED.png" width="160" alt="Launch &amp; Account — Owner terms accepted. The checked agreement enables the device-trust step."><br><b>Owner terms accepted</b><br><sub>The checked agreement enables the device-trust step.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-TERMS-PHONE-OWNER.png" width="160" alt="Launch &amp; Account — Owner terms for phone-number sign-up. Review app policy before trusting the device."><br><b>Owner terms for phone-number sign-up</b><br><sub>Review app policy before trusting the device.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-TRUST-OWNER.png" width="160" alt="Launch &amp; Account — Trust this device. Owner chooses whether to trust this device."><br><b>Trust this device</b><br><sub>Owner chooses whether to trust this device.</sub></td>
<td></td>
</tr>
</table>

### Sign in

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-EMPTY.png" width="160" alt="Launch &amp; Account — Sign-in form. Enter an email and password or switch to phone-number sign-in."><br><b>Sign-in form</b><br><sub>Enter an email and password or switch to phone-number sign-in.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-EMAIL-KB.png" width="160" alt="Launch &amp; Account — Typing email. The keyboard is open while entering the sign-in email."><br><b>Typing email</b><br><sub>The keyboard is open while entering the sign-in email.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-EMAIL.png" width="160" alt="Launch &amp; Account — Entrant email entered. The sign-in form is ready for the entrant password."><br><b>Entrant email entered</b><br><sub>The sign-in form is ready for the entrant password.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-PASSWORD-KB.png" width="160" alt="Launch &amp; Account — Typing password. Keyboard open while typing the password."><br><b>Typing password</b><br><sub>Keyboard open while typing the password.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START.png" width="160" alt="Launch &amp; Account — Get started. Sign in or create an account."><br><b>Get started</b><br><sub>Sign in or create an account.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-WRONG-PW.png" width="160" alt="Launch &amp; Account — Incorrect password. Inline error after a wrong password."><br><b>Incorrect password</b><br><sub>Inline error after a wrong password.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-TRUST-SIGNIN.png" width="160" alt="Launch &amp; Account — Trust this device after sign-in. Entrants, owners and administrators share this prompt on an untrusted device."><br><b>Trust this device after sign-in</b><br><sub>Entrants, owners and administrators share this prompt on an untrusted device.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-PHONE-EMPTY.png" width="160" alt="Launch &amp; Account — Phone-number sign-in. Switch to the phone-number sign-in form."><br><b>Phone-number sign-in</b><br><sub>Switch to the phone-number sign-in form.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-PHONE-KB.png" width="160" alt="Launch &amp; Account — Typing a phone number. The numeric keypad is open on the sign-in form."><br><b>Typing a phone number</b><br><sub>The numeric keypad is open on the sign-in form.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-PHONE.png" width="160" alt="Launch &amp; Account — Phone number entered. Continue with the account password."><br><b>Phone number entered</b><br><sub>Continue with the account password.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-OWNER-EMAIL-KB.png" width="160" alt="Launch &amp; Account — Typing email (owner). The keyboard is open while entering the sign-in email."><br><b>Typing email (owner)</b><br><sub>The keyboard is open while entering the sign-in email.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-OWNER-EMAIL.png" width="160" alt="Launch &amp; Account — Owner email entered. The sign-in form is ready for the owner password."><br><b>Owner email entered</b><br><sub>The sign-in form is ready for the owner password.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-OWNER-PASSWORD-KB.png" width="160" alt="Launch &amp; Account — Typing password (owner). Keyboard open for the owner password."><br><b>Typing password (owner)</b><br><sub>Keyboard open for the owner password.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-OWNER.png" width="160" alt="Launch &amp; Account — Signed-in details (owner). Email and password filled; Sign in continues."><br><b>Signed-in details (owner)</b><br><sub>Email and password filled; Sign in continues.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-ADMIN-EMAIL-KB.png" width="160" alt="Launch &amp; Account — Typing email (admin). The keyboard is open while entering the sign-in email."><br><b>Typing email (admin)</b><br><sub>The keyboard is open while entering the sign-in email.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-ADMIN-EMAIL.png" width="160" alt="Launch &amp; Account — Administrator email entered. The sign-in form is ready for the administrator password."><br><b>Administrator email entered</b><br><sub>The sign-in form is ready for the administrator password.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-ADMIN-PASSWORD-KB.png" width="160" alt="Launch &amp; Account — Typing password (admin). Keyboard open for the admin password."><br><b>Typing password (admin)</b><br><sub>Keyboard open for the admin password.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/launch/S-START-ADMIN.png" width="160" alt="Launch &amp; Account — Signed-in details (admin). Email and password filled; Sign in continues."><br><b>Signed-in details (admin)</b><br><sub>Email and password filled; Sign in continues.</sub></td>
<td></td>
<td></td>
</tr>
</table>

## Entrant

### Discover

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-HOME.png" width="160" alt="Entrant — Explore. Browse nearby and all campsites or search for a specific listing."><br><b>Explore</b><br><sub>Browse nearby and all campsites or search for a specific listing.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-HOME-SWIPED.png" width="160" alt="Entrant — Lottery 2 of 4. Swiping through featured lotteries."><br><b>Lottery 2 of 4</b><br><sub>Swiping through featured lotteries.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-HOME-SWIPED-3.png" width="160" alt="Entrant — Third featured lottery. Swipe to the next campsite in the discovery carousel."><br><b>Third featured lottery</b><br><sub>Swipe to the next campsite in the discovery carousel.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-HOME-EMPTY.png" width="160" alt="Entrant — No campsites yet. Explore shows an empty state when there are no listings."><br><b>No campsites yet</b><br><sub>Explore shows an empty state when there are no listings.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-SEARCH.png" width="160" alt="Entrant — Search results. Campsites matching the search, no filters yet."><br><b>Search results</b><br><sub>Campsites matching the search, no filters yet.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-SEARCH-FILTERED.png" width="160" alt="Entrant — Filtered results. Matching campsites: name, location, occupancy, rating."><br><b>Filtered results</b><br><sub>Matching campsites: name, location, occupancy, rating.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-SEARCH-KB.png" width="160" alt="Entrant — Typing search. Keyboard open while searching for a place."><br><b>Typing search</b><br><sub>Keyboard open while searching for a place.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-SEARCH-FILTERED-SCROLLED.png" width="160" alt="Entrant — End of filtered results. Scroll through the campsites matching the filters."><br><b>End of filtered results</b><br><sub>Scroll through the campsites matching the filters.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-SEARCH-NAME-KB.png" width="160" alt="Entrant — Search by campsite name. Enter a specific listing name in the search field."><br><b>Search by campsite name</b><br><sub>Enter a specific listing name in the search field.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-SEARCH-EMPTY.png" width="160" alt="Entrant — No campsites found. No listing matches the current query and filters."><br><b>No campsites found</b><br><sub>No listing matches the current query and filters.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-FILTERS.png" width="160" alt="Entrant — Filters. All filters set: location, dates, guests."><br><b>Filters</b><br><sub>All filters set: location, dates, guests.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-FILTERS-RESET.png" width="160" alt="Entrant — Filters cleared. Reset the selections before applying new filters."><br><b>Filters cleared</b><br><sub>Reset the selections before applying new filters.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-FILTERS-LOCATION.png" width="160" alt="Entrant — Choose a location. Choose a location or use the nearby option."><br><b>Choose a location</b><br><sub>Choose a location or use the nearby option.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-FILTERS-DATES.png" width="160" alt="Entrant — Choose filter dates. Review the selected check-in and check-out."><br><b>Choose filter dates</b><br><sub>Review the selected check-in and check-out.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-FILTERS-START.png" width="160" alt="Entrant — Filters (location only). Filter sheet with only the location filled."><br><b>Filters (location only)</b><br><sub>Filter sheet with only the location filled.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-FILTERS-STEP-DATES.png" width="160" alt="Entrant — Location + dates set. Calendar closed, guests not set yet."><br><b>Location + dates set</b><br><sub>Calendar closed, guests not set yet.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-FILTERS-DATES-OPEN.png" width="160" alt="Entrant — Open the date picker. Open the calendar to choose a stay range."><br><b>Open the date picker</b><br><sub>Open the calendar to choose a stay range.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-FILTERS-DATES-START.png" width="160" alt="Entrant — Filter check-in picked. Select a later date to complete the range."><br><b>Filter check-in picked</b><br><sub>Select a later date to complete the range.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-FILTERS-STEP-GUESTS.png" width="160" alt="Entrant — Four guests. Set the party size before applying optional tags."><br><b>Four guests</b><br><sub>Set the party size before applying optional tags.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-FILTERS-STEP-VIBE.png" width="160" alt="Entrant — Lakeside selected. Apply a campsite vibe to the search."><br><b>Lakeside selected</b><br><sub>Apply a campsite vibe to the search.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-FILTERS-STEP-FIREPIT.png" width="160" alt="Entrant — Lakeside and fire pit. Narrow the search to add a fire pit."><br><b>Lakeside and fire pit</b><br><sub>Narrow the search to add a fire pit.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOCATION-PERM.png" width="160" alt="Entrant — Permission. Android permission prompt for this action."><br><b>Permission</b><br><sub>Android permission prompt for this action.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-SCAN.png" width="160" alt="Entrant — Scan QR. QR code found; opens the campsite details."><br><b>Scan QR</b><br><sub>QR code found; opens the campsite details.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-SCAN-PERM.png" width="160" alt="Entrant — Permission. Android asks for camera access to scan."><br><b>Permission</b><br><sub>Android asks for camera access to scan.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-SCAN-SEARCHING.png" width="160" alt="Entrant — Looking for a QR code. Point the camera at the campsite’s promotional code."><br><b>Looking for a QR code</b><br><sub>Point the camera at the campsite’s promotional code.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-SCAN-CODE.png" width="160" alt="Entrant — Enter campsite code. Use a campsite code when camera scanning is unavailable."><br><b>Enter campsite code</b><br><sub>Use a campsite code when camera scanning is unavailable.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-DETAILS.png" width="160" alt="Entrant — Campsite details. See the listing, map, availability and entry points to its lotteries."><br><b>Campsite details</b><br><sub>See the listing, map, availability and entry points to its lotteries.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-DETAILS-LOTTERIES.png" width="160" alt="Entrant — Campsite lotteries. Scroll to see active and upcoming lotteries for the listing."><br><b>Campsite lotteries</b><br><sub>Scroll to see active and upcoming lotteries for the listing.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-MAP.png" width="160" alt="Entrant — Campsite map. Inspect a campsite pin or open directions."><br><b>Campsite map</b><br><sub>Inspect a campsite pin or open directions.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-REPORT.png" width="160" alt="Entrant — Report a campsite. send a report about a campsite to the admins."><br><b>Report a campsite</b><br><sub>send a report about a campsite to the admins.</sub></td>
<td></td>
<td></td>
</tr>
</table>

### Lottery & Booking

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOTTERY-SUMMER-WEEKENDS.png" width="160" alt="Entrant — Summer Weekends lottery. Review registration, stay dates and participating campsites."><br><b>Summer Weekends lottery</b><br><sub>Review registration, stay dates and participating campsites.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOTTERY-FALL-COLOURS.png" width="160" alt="Entrant — Fall Colours lottery. Review registration, stay dates and participating campsites."><br><b>Fall Colours lottery</b><br><sub>Review registration, stay dates and participating campsites.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOTTERY-SITES.png" width="160" alt="Entrant — Campsites in a lottery. Expand the list of participating campsites and their prices."><br><b>Campsites in a lottery</b><br><sub>Expand the list of participating campsites and their prices.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOTTERY-JOINED-SUMMER-WEEKENDS.png" width="160" alt="Entrant — Summer Weekends waitlist joined. The lottery shows the entrant’s joined status."><br><b>Summer Weekends waitlist joined</b><br><sub>The lottery shows the entrant’s joined status.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOTTERY-JOINED-FALL-COLOURS.png" width="160" alt="Entrant — Fall Colours waitlist joined. The lottery shows the entrant’s joined status."><br><b>Fall Colours waitlist joined</b><br><sub>The lottery shows the entrant’s joined status.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOTTERY-WINTER-ESCAPE.png" width="160" alt="Entrant — Winter Escape lottery. Preview the upcoming lottery before registration opens."><br><b>Winter Escape lottery</b><br><sub>Preview the upcoming lottery before registration opens.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOTTERIES.png" width="160" alt="Entrant — My lotteries. Each lottery&#x27;s status: in draw, won, not selected."><br><b>My lotteries</b><br><sub>Each lottery&#x27;s status: in draw, won, not selected.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOTTERIES-RESULTS.png" width="160" alt="Entrant — Lottery results. Review the outcomes of previously entered lotteries."><br><b>Lottery results</b><br><sub>Review the outcomes of previously entered lotteries.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOTTERIES-EMPTY.png" width="160" alt="Entrant — No waiting lists. An empty view leads back to campsite discovery."><br><b>No waiting lists</b><br><sub>An empty view leads back to campsite discovery.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-WON.png" width="160" alt="Entrant — You won. Choose a campsite and dates, or decline."><br><b>You won</b><br><sub>Choose a campsite and dates, or decline.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-WON-PICK.png" width="160" alt="Entrant — Choose a campsite after winning. Open the campsite options before picking nights."><br><b>Choose a campsite after winning</b><br><sub>Open the campsite options before picking nights.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-WON-CAMPSITE.png" width="160" alt="Entrant — Campsite, dates and rules set. The selected campsite and dates are ready for booking."><br><b>Campsite, dates and rules set</b><br><sub>The selected campsite and dates are ready for booking.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-WON-CAMPSITE-UNREAD.png" width="160" alt="Entrant — Rules still unread. The date range is set and the rules checkbox is still clear."><br><b>Rules still unread</b><br><sub>The date range is set and the rules checkbox is still clear.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-WON-CAMPSITE-CHECKIN.png" width="160" alt="Entrant — Check-in picked. The calendar waits for a check-out date."><br><b>Check-in picked</b><br><sub>The calendar waits for a check-out date.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-WON-CAMPSITE-NODATES.png" width="160" alt="Entrant — Campsite picked. View available dates before choosing either date."><br><b>Campsite picked</b><br><sub>View available dates before choosing either date.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-RULES.png" width="160" alt="Entrant — Rules &amp; policy. Campsite rules and cancellation policy."><br><b>Rules &amp; policy</b><br><sub>Campsite rules and cancellation policy.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-RULES-AGREED.png" width="160" alt="Entrant — Rules accepted. Entrant confirms they read the rules."><br><b>Rules accepted</b><br><sub>Entrant confirms they read the rules.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CONFIRMED.png" width="160" alt="Entrant — Reservation confirmed. View the reservation details and confirmation after simulated CarbonPay payment."><br><b>Reservation confirmed</b><br><sub>View the reservation details and confirmation after simulated CarbonPay payment.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-BOOKINGS.png" width="160" alt="Entrant — My reservations. Active and past reservations, CSV download, cancel."><br><b>My reservations</b><br><sub>Active and past reservations, CSV download, cancel.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-BOOKINGS-EMPTY.png" width="160" alt="Entrant — No upcoming stays. The bookings page shows an empty state for active stays."><br><b>No upcoming stays</b><br><sub>The bookings page shows an empty state for active stays.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-PAST.png" width="160" alt="Entrant — Past reservations. Past stays, incl. one rejected by the owner."><br><b>Past reservations</b><br><sub>Past stays, incl. one rejected by the owner.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-RATE.png" width="160" alt="Entrant — Rate and review a campsite. Choose a star rating and enter a written review."><br><b>Rate and review a campsite</b><br><sub>Choose a star rating and enter a written review.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-RATE-KB.png" width="160" alt="Entrant — Typing a campsite review. The keyboard is open for the written review."><br><b>Typing a campsite review</b><br><sub>The keyboard is open for the written review.</sub></td>
<td></td>
</tr>
</table>

### Edge cases & confirmations

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOTTERY-LEAVE-SUMMER-WEEKENDS.png" width="160" alt="Entrant — Leave Summer Weekends waitlist. Confirm leaving this lottery’s waiting list."><br><b>Leave Summer Weekends waitlist</b><br><sub>Confirm leaving this lottery’s waiting list.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOTTERY-LEAVE-FALL-COLOURS.png" width="160" alt="Entrant — Leave Fall Colours waitlist. Confirm leaving this lottery’s waiting list."><br><b>Leave Fall Colours waitlist</b><br><sub>Confirm leaving this lottery’s waiting list.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOTTERY-LEFT.png" width="160" alt="Entrant — Summer Weekends waitlist left. The lottery restores its Join action after the entrant leaves."><br><b>Summer Weekends waitlist left</b><br><sub>The lottery restores its Join action after the entrant leaves.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-NO-LOTTERY.png" width="160" alt="Entrant — No active lottery. Listed for the dates, but no active lottery."><br><b>No active lottery</b><br><sub>Listed for the dates, but no active lottery.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-NO-LOTTERY-NOTIFY.png" width="160" alt="Entrant — Notify me on. Entrant asks to be told about the next lottery."><br><b>Notify me on</b><br><sub>Entrant asks to be told about the next lottery.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-DECLINE.png" width="160" alt="Entrant — Decline reservation. Wanted dates already reserved, so decline."><br><b>Decline reservation</b><br><sub>Wanted dates already reserved, so decline.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-DECLINED.png" width="160" alt="Entrant — Spot declined. The spot goes to the next entrant on the waiting list."><br><b>Spot declined</b><br><sub>The spot goes to the next entrant on the waiting list.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CANCEL.png" width="160" alt="Entrant — Cancel reservation?. Confirm cancelling the reservation."><br><b>Cancel reservation?</b><br><sub>Confirm cancelling the reservation.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CANCELLED.png" width="160" alt="Entrant — Cancellation confirmed. Review the cancellation outcome and save a CSV receipt."><br><b>Cancellation confirmed</b><br><sub>Review the cancellation outcome and save a CSV receipt.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOAD-ERROR.png" width="160" alt="Entrant — Couldn’t load. The data-loading error state offers a retry."><br><b>Couldn’t load</b><br><sub>The data-loading error state offers a retry.</sub></td>
<td></td>
<td></td>
</tr>
</table>

### Messages & notifications

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-NOTIFS.png" width="160" alt="Entrant — Notifications. Lottery results and reservation confirmations."><br><b>Notifications</b><br><sub>Lottery results and reservation confirmations.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-NOTIFS-CHAT.png" width="160" alt="Entrant — Owner message alerts (Wow factor). Message alerts from the campsite owner."><br><b>Owner message alerts (Wow factor)</b><br><sub>Message alerts from the campsite owner.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-NOTIFS-EMPTY.png" width="160" alt="Entrant — All caught up. The entrant inbox shows an empty state when there are no notices."><br><b>All caught up</b><br><sub>The entrant inbox shows an empty state when there are no notices.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-WIN-BANNER.png" width="160" alt="Entrant — In-app win banner. A lottery result banner points the entrant to the next action."><br><b>In-app win banner</b><br><sub>A lottery result banner points the entrant to the next action.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-MESSAGES.png" width="160" alt="Entrant — Messages (Wow factor). entrant inbox with every chat and unread counts."><br><b>Messages (Wow factor)</b><br><sub>entrant inbox with every chat and unread counts.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CHAT.png" width="160" alt="Entrant — Chat with owner (Wow factor). Entrant side of the owner–entrant chat."><br><b>Chat with owner (Wow factor)</b><br><sub>Entrant side of the owner–entrant chat.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CHAT-REACT.png" width="160" alt="Entrant — Choose a reaction (Wow factor). Long-press a message to open the reaction picker."><br><b>Choose a reaction (Wow factor)</b><br><sub>Long-press a message to open the reaction picker.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CHAT-REACTED.png" width="160" alt="Entrant — Reactions, photos and emoji (Wow factor). The entrant conversation shows reaction chips and media."><br><b>Reactions, photos and emoji (Wow factor)</b><br><sub>The entrant conversation shows reaction chips and media.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CHAT-PICK.png" width="160" alt="Entrant — Choose a message recipient (Wow factor). Pick a campsite owner to open a conversation."><br><b>Choose a message recipient (Wow factor)</b><br><sub>Pick a campsite owner to open a conversation.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CHAT-NOTICE.png" width="160" alt="Entrant — Notices only (Wow factor). not selected, so the owner&#x27;s notices are read-only."><br><b>Notices only (Wow factor)</b><br><sub>not selected, so the owner&#x27;s notices are read-only.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-MESSAGE-BANNER-PHOTO.png" width="160" alt="Entrant — Photo message banner (Wow factor). The banner identifies the sender and the new photo."><br><b>Photo message banner (Wow factor)</b><br><sub>The banner identifies the sender and the new photo.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-MESSAGE-BANNER-REACTION.png" width="160" alt="Entrant — Reaction banner (Wow factor). A sample banner identifies a reaction to a message."><br><b>Reaction banner (Wow factor)</b><br><sub>A sample banner identifies a reaction to a message.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-MESSAGE-BANNER-EMOJI.png" width="160" alt="Entrant — Emoji message banner (Wow factor). The banner previews an emoji message."><br><b>Emoji message banner (Wow factor)</b><br><sub>The banner previews an emoji message.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-MESSAGE-BANNER.png" width="160" alt="Entrant — New message banner (Wow factor). banner at the top when a message arrives."><br><b>New message banner (Wow factor)</b><br><sub>banner at the top when a message arrives.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-NOTIFS-ALL.png" width="160" alt="Entrant — Entrant notification examples (1/3). Lottery, booking and message examples."><br><b>Entrant notification examples (1/3)</b><br><sub>Lottery, booking and message examples.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-NOTIFS-ALL-2.png" width="160" alt="Entrant — Entrant notification examples (2/3). Waitlist, deadlines and replacement-spot examples."><br><b>Entrant notification examples (2/3)</b><br><sub>Waitlist, deadlines and replacement-spot examples.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-NOTIFS-ALL-3.png" width="160" alt="Entrant — Entrant notification examples (3/3). Cancellation, review and moderation notice examples."><br><b>Entrant notification examples (3/3)</b><br><sub>Cancellation, review and moderation notice examples.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CHAT-KB.png" width="160" alt="Entrant — Typing a message (Wow factor). The keyboard is open while the entrant composes a reply."><br><b>Typing a message (Wow factor)</b><br><sub>The keyboard is open while the entrant composes a reply.</sub></td>
<td></td>
<td></td>
</tr>
</table>

### Profile, help & policies

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-PROFILE.png" width="160" alt="Entrant — Profile &amp; settings. Edit, notifications, help, policies, sign out, delete."><br><b>Profile &amp; settings</b><br><sub>Edit, notifications, help, policies, sign out, delete.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-PROFILE-PHONE.png" width="160" alt="Entrant — Entrant profile without email. The profile shows contact details and account controls."><br><b>Entrant profile without email</b><br><sub>The profile shows contact details and account controls.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-PROFILE-EDIT.png" width="160" alt="Entrant — Edit profile. Update contact details and save the profile changes."><br><b>Edit profile</b><br><sub>Update contact details and save the profile changes.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-PROFILE-SAVED.png" width="160" alt="Entrant — Profile updated. Confirmation that the profile changes were saved."><br><b>Profile updated</b><br><sub>Confirmation that the profile changes were saved.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-PROFILE-NOTIFS-OFF.png" width="160" alt="Entrant — Notifications off. Entrant opted out of notifications."><br><b>Notifications off</b><br><sub>Entrant opted out of notifications.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-PROFILE-EDIT-CURRENT.png" width="160" alt="Entrant — Current details. Opens with the current name, email and phone."><br><b>Current details</b><br><sub>Opens with the current name, email and phone.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-PROFILE-EDIT-EMAIL-CLEAR.png" width="160" alt="Entrant — Deleting email. Keyboard open, clearing the old email."><br><b>Deleting email</b><br><sub>Keyboard open, clearing the old email.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-PROFILE-EDIT-EMAIL-EMPTY.png" width="160" alt="Entrant — Email required. Empty email shows an error and Save is disabled."><br><b>Email required</b><br><sub>Empty email shows an error and Save is disabled.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-PROFILE-EDIT-EMAIL-KB.png" width="160" alt="Entrant — Typing a new email. The keyboard is open while editing the profile email."><br><b>Typing a new email</b><br><sub>The keyboard is open while editing the profile email.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-PHOTO.png" width="160" alt="Entrant — Profile photo options. The design shows options to add, change or remove a profile photo."><br><b>Profile photo options</b><br><sub>The design shows options to add, change or remove a profile photo.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-PHOTO-PERM.png" width="160" alt="Entrant — Photo access. Android media permission as shown in the profile-photo flow."><br><b>Photo access</b><br><sub>Android media permission as shown in the profile-photo flow.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-CAMERA-PERM.png" width="160" alt="Entrant — Camera access for profile photo. Android camera permission as shown in the profile-photo flow."><br><b>Camera access for profile photo</b><br><sub>Android camera permission as shown in the profile-photo flow.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-TRUSTED.png" width="160" alt="Entrant — Trusted devices. Review which devices can reopen the account automatically."><br><b>Trusted devices</b><br><sub>Review which devices can reopen the account automatically.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-HELP.png" width="160" alt="Entrant — Help and support. Find common questions and contact information."><br><b>Help and support</b><br><sub>Find common questions and contact information.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-HELP-SEARCH.png" width="160" alt="Entrant — Help search results. Find answers matching the search."><br><b>Help search results</b><br><sub>Find answers matching the search.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-HELP-CLOSED.png" width="160" alt="Entrant — Help topics collapsed. Browse help topics or search for a specific question."><br><b>Help topics collapsed</b><br><sub>Browse help topics or search for a specific question.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-HELP-BOOKINGS.png" width="160" alt="Entrant — Booking questions. Expand booking answers in the help list."><br><b>Booking questions</b><br><sub>Expand booking answers in the help list.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-HELP-REFUNDS.png" width="160" alt="Entrant — Help (refunds). Questions about cancellations and refunds."><br><b>Help (refunds)</b><br><sub>Questions about cancellations and refunds.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-HELP-SEARCH-RESULTS.png" width="160" alt="Entrant — Refund help results. Review answers that match the refund query."><br><b>Refund help results</b><br><sub>Review answers that match the refund query.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-HELP-SEARCH-KB.png" width="160" alt="Entrant — Typing help search. Keyboard open while searching help."><br><b>Typing help search</b><br><sub>Keyboard open while searching help.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-POLICY.png" width="160" alt="Entrant — Policies and guidelines. Open the app’s policy information from Profile."><br><b>Policies and guidelines</b><br><sub>Open the app’s policy information from Profile.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-POLICY-GUIDELINES.png" width="160" alt="Entrant — Community guidelines. Review the standards for using Events."><br><b>Community guidelines</b><br><sub>Review the standards for using Events.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-SIGNOUT.png" width="160" alt="Entrant — Sign out. Confirm ending the session on this device."><br><b>Sign out</b><br><sub>Confirm ending the session on this device.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-LOGOUT-ALL.png" width="160" alt="Entrant — Log out of all devices. Confirm signing out and revoking trusted access across devices."><br><b>Log out of all devices</b><br><sub>Confirm signing out and revoking trusted access across devices.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-DELETE.png" width="160" alt="Entrant — Delete profile (blank). Type your email to confirm; button stays grey."><br><b>Delete profile (blank)</b><br><sub>Type your email to confirm; button stays grey.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-DELETE-TYPED.png" width="160" alt="Entrant — Email matches. Delete profile turns red and can be tapped."><br><b>Email matches</b><br><sub>Delete profile turns red and can be tapped.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-DELETE-KB.png" width="160" alt="Entrant — Typing email. Keyboard open while typing the email."><br><b>Typing email</b><br><sub>Keyboard open while typing the email.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/entrant/E-DELETE-PHONE.png" width="160" alt="Entrant — Delete profile without email. Type DELETE to confirm when the account has no email."><br><b>Delete profile without email</b><br><sub>Type DELETE to confirm when the account has no email.</sub></td>
</tr>
</table>

## Campsite Owner

### Campsites

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-HOME.png" width="160" alt="Campsite Owner — Owner dashboard. Owner home: my campsites with lottery / booking status. Add starts a new campsite."><br><b>Owner dashboard</b><br><sub>Owner home: my campsites with lottery / booking status. Add starts a new campsite.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-HOME-EMPTY.png" width="160" alt="Campsite Owner — Register your first campsite. The owner dashboard shows the Add action before any listings exist."><br><b>Register your first campsite</b><br><sub>The owner dashboard shows the Add action before any listings exist.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-EDIT-EMPTY.png" width="160" alt="Campsite Owner — New campsite form. Start a listing by entering the campsite’s basic details."><br><b>New campsite form</b><br><sub>Start a listing by entering the campsite’s basic details.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-EDIT.png" width="160" alt="Campsite Owner — Register campsite. Name, location, description, occupancy, map, image, tags."><br><b>Register campsite</b><br><sub>Name, location, description, occupancy, map, image, tags.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-PHOTO-PERM.png" width="160" alt="Campsite Owner — Photo permission. Android asks to access photos for the optional promo image."><br><b>Photo permission</b><br><sub>Android asks to access photos for the optional promo image.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-EDIT-NAME.png" width="160" alt="Campsite Owner — Name entered. Name filled in; next, choose the location."><br><b>Name entered</b><br><sub>Name filled in; next, choose the location.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-EDIT-NAME-KB.png" width="160" alt="Campsite Owner — Typing name. Keyboard open while typing the campsite name."><br><b>Typing name</b><br><sub>Keyboard open while typing the campsite name.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-MAP.png" width="160" alt="Campsite Owner — Set location. Drop a pin to set the campsite&#x27;s map location."><br><b>Set location</b><br><sub>Drop a pin to set the campsite&#x27;s map location.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-EDIT-LOCATION.png" width="160" alt="Campsite Owner — Location set. Location and map preview filled in."><br><b>Location set</b><br><sub>Location and map preview filled in.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-EDIT-GUESTS.png" width="160" alt="Campsite Owner — Guest capacity set. Choose the campsite’s maximum occupancy."><br><b>Guest capacity set</b><br><sub>Choose the campsite’s maximum occupancy.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-EDIT-AMENITIES-KB.png" width="160" alt="Campsite Owner — Typing description. Keyboard open while typing the amenities description."><br><b>Typing description</b><br><sub>Keyboard open while typing the amenities description.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-EDIT-AMENITIES.png" width="160" alt="Campsite Owner — Description entered. Amenities entered; a tag is still needed."><br><b>Description entered</b><br><sub>Amenities entered; a tag is still needed.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-TAGS.png" width="160" alt="Campsite Owner — Add campsite tags. Select tags to describe the listing and amenities."><br><b>Add campsite tags</b><br><sub>Select tags to describe the listing and amenities.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-TAGS-PET-FRIENDLY.png" width="160" alt="Campsite Owner — Pet friendly added. The selected tag appears on the campsite listing."><br><b>Pet friendly added</b><br><sub>The selected tag appears on the campsite listing.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-TAGS-FIRE-PITS.png" width="160" alt="Campsite Owner — Fire pits added. The selected tag appears on the campsite listing."><br><b>Fire pits added</b><br><sub>The selected tag appears on the campsite listing.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-TAGS-ACCESSIBLE.png" width="160" alt="Campsite Owner — Accessible added. The selected tag appears on the campsite listing."><br><b>Accessible added</b><br><sub>The selected tag appears on the campsite listing.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-TAGS-QUIET-HOURS.png" width="160" alt="Campsite Owner — Quiet hours added. The selected tag appears on the campsite listing."><br><b>Quiet hours added</b><br><sub>The selected tag appears on the campsite listing.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-TAGS-FAMILY-FRIENDLY.png" width="160" alt="Campsite Owner — Family friendly added. The selected tag appears on the campsite listing."><br><b>Family friendly added</b><br><sub>The selected tag appears on the campsite listing.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-TAGS-WI-FI.png" width="160" alt="Campsite Owner — Wi-Fi added. The selected tag appears on the campsite listing."><br><b>Wi-Fi added</b><br><sub>The selected tag appears on the campsite listing.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-TAGS-OPEN.png" width="160" alt="Campsite Owner — Open the tag picker. Choose suggested tags or enter a new tag."><br><b>Open the tag picker</b><br><sub>Choose suggested tags or enter a new tag.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-TAGS-TYPED.png" width="160" alt="Campsite Owner — Custom tag entered. Add the typed tag to the campsite."><br><b>Custom tag entered</b><br><sub>Add the typed tag to the campsite.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-TAGS-KB.png" width="160" alt="Campsite Owner — Typing tag. Keyboard open while typing a new tag."><br><b>Typing tag</b><br><sub>Keyboard open while typing a new tag.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-EDIT-TAGGED.png" width="160" alt="Campsite Owner — Campsite tags added. The form shows the selected tags before continuing."><br><b>Campsite tags added</b><br><sub>The form shows the selected tags before continuing.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-AVAILABILITY-EMPTY.png" width="160" alt="Campsite Owner — Availability (blank). Set price, cancellation policy and dates."><br><b>Availability (blank)</b><br><sub>Set price, cancellation policy and dates.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-AVAILABILITY.png" width="160" alt="Campsite Owner — Availability &amp; price. Price, policy and dates set; Publish listing."><br><b>Availability &amp; price</b><br><sub>Price, policy and dates set; Publish listing.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-AVAILABILITY-PRICE-KB.png" width="160" alt="Campsite Owner — Typing price. Number keypad open for the price per night."><br><b>Typing price</b><br><sub>Number keypad open for the price per night.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-AVAILABILITY-PRICE.png" width="160" alt="Campsite Owner — Price entered. Set the nightly rate before reviewing cancellation and available dates."><br><b>Price entered</b><br><sub>Set the nightly rate before reviewing cancellation and available dates.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-AVAILABILITY-DATES-START.png" width="160" alt="Campsite Owner — First night picked. Start date picked; end date is optional."><br><b>First night picked</b><br><sub>Start date picked; end date is optional.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-AVAILABILITY-DATES.png" width="160" alt="Campsite Owner — Nights picked. Availability set; cancellation policy still needed."><br><b>Nights picked</b><br><sub>Availability set; cancellation policy still needed.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-PUBLISHED.png" width="160" alt="Campsite Owner — Listing published. Campsite is live with its unique promo QR code."><br><b>Listing published</b><br><sub>Campsite is live with its unique promo QR code.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-MANAGE.png" width="160" alt="Campsite Owner — Manage campsite. Campsite details, QR code and lottery summary."><br><b>Manage campsite</b><br><sub>Campsite details, QR code and lottery summary.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-DELETE-CAMPSITE.png" width="160" alt="Campsite Owner — Delete a campsite. Review the affected waitlist and bookings before confirming deletion."><br><b>Delete a campsite</b><br><sub>Review the affected waitlist and bookings before confirming deletion.</sub></td>
</tr>
</table>

### Lotteries

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERIES.png" width="160" alt="Campsite Owner — My lotteries. The owner&#x27;s live and drawn lotteries."><br><b>My lotteries</b><br><sub>The owner&#x27;s live and drawn lotteries.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-EMPTY.png" width="160" alt="Campsite Owner — New lottery form. Choose campsites and start setting up the lottery."><br><b>New lottery form</b><br><sub>Choose campsites and start setting up the lottery.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-EMPTY-2.png" width="160" alt="Campsite Owner — New lottery (blank) (2/2). Lower form view. Choose campsites and start setting up the lottery."><br><b>New lottery (blank) (2/2)</b><br><sub>Lower form view. Choose campsites and start setting up the lottery.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-CAMPSITES.png" width="160" alt="Campsite Owner — Campsites selected. The form shows the sites included in the lottery."><br><b>Campsites selected</b><br><sub>The form shows the sites included in the lottery.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-CAMPSITES-2.png" width="160" alt="Campsite Owner — 2 campsites picked (2/2). Lower form view. The form shows the sites included in the lottery."><br><b>2 campsites picked (2/2)</b><br><sub>Lower form view. The form shows the sites included in the lottery.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-REG.png" width="160" alt="Campsite Owner — Registration range. Set the waitlist opening and closing dates."><br><b>Registration range</b><br><sub>Set the waitlist opening and closing dates.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-REG-EMPTY.png" width="160" alt="Campsite Owner — Pick registration period. Calendar for the registration period."><br><b>Pick registration period</b><br><sub>Calendar for the registration period.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-REG-START.png" width="160" alt="Campsite Owner — Registration opening date. Choose when the waitlist opens."><br><b>Registration opening date</b><br><sub>Choose when the waitlist opens.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-REG-SET-2.png" width="160" alt="Campsite Owner — Waitlist dates set (2/2). Lower form view. Review the waitlist window before setting the stay dates."><br><b>Waitlist dates set (2/2)</b><br><sub>Lower form view. Review the waitlist window before setting the stay dates.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-BOOK-SET.png" width="160" alt="Campsite Owner — Lottery and stay dates set. Review the upper form after choosing registration and stay dates. The lower-form variants show each date-selection step."><br><b>Lottery and stay dates set</b><br><sub>Review the upper form after choosing registration and stay dates. The lower-form variants show each date-selection step.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-BOOK-EMPTY.png" width="160" alt="Campsite Owner — Pick booking period. Booking period; only available nights can be picked."><br><b>Pick booking period</b><br><sub>Booking period; only available nights can be picked.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-BOOK-START.png" width="160" alt="Campsite Owner — First night. Start of the booking period picked."><br><b>First night</b><br><sub>Start of the booking period picked.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-BOOK.png" width="160" alt="Campsite Owner — Stay-date range. Set the range from which winners can reserve nights."><br><b>Stay-date range</b><br><sub>Set the range from which winners can reserve nights.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-BOOK-SET-2.png" width="160" alt="Campsite Owner — Stay dates set (2/2). Lower form view. Review the upper form after choosing registration and stay dates. The lower-form variants show each date-selection step."><br><b>Stay dates set (2/2)</b><br><sub>Lower form view. Review the upper form after choosing registration and stay dates. The lower-form variants show each date-selection step.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-WINNERS-KB.png" width="160" alt="Campsite Owner — Typing winners. Number keypad for the number of winners."><br><b>Typing winners</b><br><sub>Number keypad for the number of winners.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-WINNERS-KB-2.png" width="160" alt="Campsite Owner — Typing winners (2/2). Lower form view. Number keypad for the number of winners."><br><b>Typing winners (2/2)</b><br><sub>Lower form view. Number keypad for the number of winners.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-WINNERS-2.png" width="160" alt="Campsite Owner — Winners set (2/2). Lower form view. Enter the number of winners and optionally limit the waitlist."><br><b>Winners set (2/2)</b><br><sub>Lower form view. Enter the number of winners and optionally limit the waitlist.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-CAP-KB.png" width="160" alt="Campsite Owner — Typing the waitlist cap. The numeric keypad is open for the optional limit."><br><b>Typing the waitlist cap</b><br><sub>The numeric keypad is open for the optional limit.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-CAP-KB-2.png" width="160" alt="Campsite Owner — Typing waitlist cap (2/2). Lower form view. The numeric keypad is open for the optional limit."><br><b>Typing waitlist cap (2/2)</b><br><sub>Lower form view. The numeric keypad is open for the optional limit.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW.png" width="160" alt="Campsite Owner — Lottery ready to publish. Review the setup and publish the lottery."><br><b>Lottery ready to publish</b><br><sub>Review the setup and publish the lottery.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-NEW-2.png" width="160" alt="Campsite Owner — Lottery ready (2/2). Lower form view. Review the setup and publish the lottery."><br><b>Lottery ready (2/2)</b><br><sub>Lower form view. Review the setup and publish the lottery.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERIES-PUBLISHED.png" width="160" alt="Campsite Owner — Lottery published. New lottery appears in the list with a confirmation."><br><b>Lottery published</b><br><sub>New lottery appears in the list with a confirmation.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-EDIT.png" width="160" alt="Campsite Owner — Edit lottery. Review dates, campsite participation and lottery settings."><br><b>Edit lottery</b><br><sub>Review dates, campsite participation and lottery settings.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-EDIT-DATES.png" width="160" alt="Campsite Owner — Edit booking period. Calendar for changing the booking period."><br><b>Edit booking period</b><br><sub>Calendar for changing the booking period.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-WAITLIST.png" width="160" alt="Campsite Owner — Lottery waitlist. Review registration dates, entrants and winners."><br><b>Lottery waitlist</b><br><sub>Review registration dates, entrants and winners.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-WAITLIST-CLOSE.png" width="160" alt="Campsite Owner — Close lottery early. Confirm closing registration and running the draw."><br><b>Close lottery early</b><br><sub>Confirm closing registration and running the draw.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-WAITLIST-CLOSED.png" width="160" alt="Campsite Owner — Winners drawn. The waitlist view records the closed lottery and its results."><br><b>Winners drawn</b><br><sub>The waitlist view records the closed lottery and its results.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-WAITLIST-EMPTY.png" width="160" alt="Campsite Owner — No entrants yet. The waitlist shows that no entrants have joined."><br><b>No entrants yet</b><br><sub>The waitlist shows that no entrants have joined.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-NOTIFS-INVITES.png" width="160" alt="Campsite Owner — Group lottery invitations. Review an invitation to participate in another owner’s lottery."><br><b>Group lottery invitations</b><br><sub>Review an invitation to participate in another owner’s lottery.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-INVITE.png" width="160" alt="Campsite Owner — Answer an invitation. Accept, decline or defer a group lottery invitation."><br><b>Answer an invitation</b><br><sub>Accept, decline or defer a group lottery invitation.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-NOTIFY.png" width="160" alt="Campsite Owner — Notify entrants. Message ready with a preview; Send notification."><br><b>Notify entrants</b><br><sub>Message ready with a preview; Send notification.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-NOTIFY-EMPTY.png" width="160" alt="Campsite Owner — Notify entrants (blank). Write a notification to the waiting list."><br><b>Notify entrants (blank)</b><br><sub>Write a notification to the waiting list.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-NOTIFY-KB.png" width="160" alt="Campsite Owner — Typing message. Keyboard open while writing the notification."><br><b>Typing message</b><br><sub>Keyboard open while writing the notification.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-INVITE-EXPIRED.png" width="160" alt="Campsite Owner — Invitation expired. An invitation is closed after the associated lottery stops accepting it."><br><b>Invitation expired</b><br><sub>An invitation is closed after the associated lottery stops accepting it.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOTTERY-EDIT-2.png" width="160" alt="Campsite Owner — Edit lottery, lower form. Review winners, waitlist limits and nightly spots."><br><b>Edit lottery, lower form</b><br><sub>Review winners, waitlist limits and nightly spots.</sub></td>
<td></td>
</tr>
</table>

### Reservations & messages

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-BOOKINGS-START.png" width="160" alt="Campsite Owner — Pick a campsite. Choose which campsite&#x27;s reservations to view."><br><b>Pick a campsite</b><br><sub>Choose which campsite&#x27;s reservations to view.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-BOOKINGS-SINGLE.png" width="160" alt="Campsite Owner — Bookings for one campsite. Review the selected campsite’s reservation view."><br><b>Bookings for one campsite</b><br><sub>Review the selected campsite’s reservation view.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-BOOKINGS.png" width="160" alt="Campsite Owner — Active bookings. Review booked dates and active reservations for the selected campsite."><br><b>Active bookings</b><br><sub>Review booked dates and active reservations for the selected campsite.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-BOOKINGS-PAST.png" width="160" alt="Campsite Owner — Past reservations. Past stays: completed, rated or no-show."><br><b>Past reservations</b><br><sub>Past stays: completed, rated or no-show.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-BOOKINGS-CANCELLED.png" width="160" alt="Campsite Owner — Cancelled reservations. Cancelled by the entrant or rejected by the owner."><br><b>Cancelled reservations</b><br><sub>Cancelled by the entrant or rejected by the owner.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-BOOKINGS-REJECTED.png" width="160" alt="Campsite Owner — Reservation rejected. Reservation removed with a refund confirmation."><br><b>Reservation rejected</b><br><sub>Reservation removed with a refund confirmation.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-BOOKINGS-CAMPSITE.png" width="160" alt="Campsite Owner — Switch campsite. Pick another campsite&#x27;s reservations."><br><b>Switch campsite</b><br><sub>Pick another campsite&#x27;s reservations.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-REJECT.png" width="160" alt="Campsite Owner — Reject reservation. Reason, refund and message filled in."><br><b>Reject reservation</b><br><sub>Reason, refund and message filled in.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-REJECT-EMPTY.png" width="160" alt="Campsite Owner — Start a booking rejection. Open the owner’s rejection form for the reservation."><br><b>Start a booking rejection</b><br><sub>Open the owner’s rejection form for the reservation.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-REJECT-REASON.png" width="160" alt="Campsite Owner — Reason picked. Reason chosen, e.g. fire / safety warning."><br><b>Reason picked</b><br><sub>Reason chosen, e.g. fire / safety warning.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-REJECT-REFUND.png" width="160" alt="Campsite Owner — Refund summary in rejection mockup. The example shows a full simulated refund."><br><b>Refund summary in rejection mockup</b><br><sub>The example shows a full simulated refund.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-REJECT-KB.png" width="160" alt="Campsite Owner — Typing message. Keyboard open for the message to the entrant."><br><b>Typing message</b><br><sub>Keyboard open for the message to the entrant.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-REJECT-CONFIRM.png" width="160" alt="Campsite Owner — Confirm booking rejection. Review the guest message and simulated refund before confirming."><br><b>Confirm booking rejection</b><br><sub>Review the guest message and simulated refund before confirming.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-INBOX.png" width="160" alt="Campsite Owner — Owner inbox (Wow factor). Review guest conversations and previously sent announcements."><br><b>Owner inbox (Wow factor)</b><br><sub>Review guest conversations and previously sent announcements.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-INBOX-UNREAD.png" width="160" alt="Campsite Owner — Messages (unread counts) (Wow factor). unread count on each chat."><br><b>Messages (unread counts) (Wow factor)</b><br><sub>unread count on each chat.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-INBOX-EMPTY.png" width="160" alt="Campsite Owner — No messages yet (Wow factor). The owner inbox shows an empty conversation list."><br><b>No messages yet (Wow factor)</b><br><sub>The owner inbox shows an empty conversation list.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-INBOX-SENT.png" width="160" alt="Campsite Owner — Sent notifications (Wow factor). Review announcements sent to lottery entrants in the owner inbox."><br><b>Sent notifications (Wow factor)</b><br><sub>Review announcements sent to lottery entrants in the owner inbox.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-CHAT.png" width="160" alt="Campsite Owner — Message entrant (Wow factor). Owner messages an entrant who reserved."><br><b>Message entrant (Wow factor)</b><br><sub>Owner messages an entrant who reserved.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-CHAT-REACTED.png" width="160" alt="Campsite Owner — Owner chat with media and reactions (Wow factor). The owner conversation displays reactions, a photo and emoji."><br><b>Owner chat with media and reactions (Wow factor)</b><br><sub>The owner conversation displays reactions, a photo and emoji.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-CHAT-NOTICE.png" width="160" alt="Campsite Owner — Notices only (Wow factor). owner can send notices until the guest is selected."><br><b>Notices only (Wow factor)</b><br><sub>owner can send notices until the guest is selected.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-NOTIFS-ALL.png" width="160" alt="Campsite Owner — Owner notification examples (1/3). Booking, messaging and invitation examples."><br><b>Owner notification examples (1/3)</b><br><sub>Booking, messaging and invitation examples.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-NOTIFS-ALL-2.png" width="160" alt="Campsite Owner — Owner notification examples (2/3). Lottery, waitlist and draw notice examples."><br><b>Owner notification examples (2/3)</b><br><sub>Lottery, waitlist and draw notice examples.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-NOTIFS-ALL-3.png" width="160" alt="Campsite Owner — Owner notification examples (3/3). Booking changes and moderation notice examples."><br><b>Owner notification examples (3/3)</b><br><sub>Booking changes and moderation notice examples.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-CHAT-KB.png" width="160" alt="Campsite Owner — Typing an owner message (Wow factor). The keyboard is open for an owner reply."><br><b>Typing an owner message (Wow factor)</b><br><sub>The keyboard is open for an owner reply.</sub></td>
</tr>
</table>

### Profile & devices

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-PROFILE.png" width="160" alt="Campsite Owner — Owner profile. Owner profile, opened from the Profile tab."><br><b>Owner profile</b><br><sub>Owner profile, opened from the Profile tab.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/owner/O-LOGOUT-ALL.png" width="160" alt="Campsite Owner — Log out of owner devices. Confirm signing out on every device."><br><b>Log out of owner devices</b><br><sub>Confirm signing out on every device.</sub></td>
<td></td>
<td></td>
</tr>
</table>

## Administrator

### Campsites

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-CAMPSITES.png" width="160" alt="Administrator — Browse campsites. All campsites with search and filters."><br><b>Browse campsites</b><br><sub>All campsites with search and filters.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-CAMPSITES-SEARCH-KB.png" width="160" alt="Administrator — Typing search. Keyboard open while searching campsites."><br><b>Typing search</b><br><sub>Keyboard open while searching campsites.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-CAMPSITES-SEARCH.png" width="160" alt="Administrator — Campsite search results. Review listings that match the search query."><br><b>Campsite search results</b><br><sub>Review listings that match the search query.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-CAMPSITES-FLAGGED.png" width="160" alt="Administrator — Flagged campsites. Filter the campsite list to entries marked for review."><br><b>Flagged campsites</b><br><sub>Filter the campsite list to entries marked for review.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-CAMPSITES-LIVE.png" width="160" alt="Administrator — Live lotteries filter. Only campsites with an active lottery."><br><b>Live lotteries filter</b><br><sub>Only campsites with an active lottery.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-CAMPSITE-DETAIL.png" width="160" alt="Administrator — Campsite moderation. Review the campsite, owner, activity and ratings."><br><b>Campsite moderation</b><br><sub>Review the campsite, owner, activity and ratings.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-CAMPSITE-FLAGGED.png" width="160" alt="Administrator — Campsite flagged. Flagged for review; can be unflagged or removed."><br><b>Campsite flagged</b><br><sub>Flagged for review; can be unflagged or removed.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-CAMPSITES-REMOVED.png" width="160" alt="Administrator — Campsite removed. Campsite gone from the list with a confirmation."><br><b>Campsite removed</b><br><sub>Campsite gone from the list with a confirmation.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-CAMPSITES-REMOVED-OWNER.png" width="160" alt="Administrator — Campsite + owner removed. All of that owner&#x27;s campsites are gone."><br><b>Campsite + owner removed</b><br><sub>All of that owner&#x27;s campsites are gone.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-REMOVE.png" width="160" alt="Administrator — Remove a campsite. Review the removal consequences before confirming."><br><b>Remove a campsite</b><br><sub>Review the removal consequences before confirming.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-REMOVE-OWNER.png" width="160" alt="Administrator — Remove campsite + owner. Also remove the policy-violating owner."><br><b>Remove campsite + owner</b><br><sub>Also remove the policy-violating owner.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-REVIEW-REMOVE.png" width="160" alt="Administrator — Remove a rating and review. Confirm removing both the stars and written review and updating the campsite average."><br><b>Remove a rating and review</b><br><sub>Confirm removing both the stars and written review and updating the campsite average.</sub></td>
</tr>
</table>

### Profiles

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-PROFILES.png" width="160" alt="Administrator — Browse profiles. Review the profile directory and choose a role filter."><br><b>Browse profiles</b><br><sub>Review the profile directory and choose a role filter.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-PROFILES-ENTRANTS.png" width="160" alt="Administrator — Browse entrant profiles. Switch the profile list to entrants."><br><b>Browse entrant profiles</b><br><sub>Switch the profile list to entrants.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-PROFILES-SEARCH-KB.png" width="160" alt="Administrator — Typing search. Keyboard open while searching profiles."><br><b>Typing search</b><br><sub>Keyboard open while searching profiles.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-PROFILES-SEARCH.png" width="160" alt="Administrator — Profile search results. Review profiles that match the query."><br><b>Profile search results</b><br><sub>Review profiles that match the query.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-PROFILES-EMPTY.png" width="160" alt="Administrator — No profiles yet. The moderation list shows an empty state."><br><b>No profiles yet</b><br><sub>The moderation list shows an empty state.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-PROFILE-DETAIL.png" width="160" alt="Administrator — Owner profile. Owner activity and campsites; warn or remove."><br><b>Owner profile</b><br><sub>Owner activity and campsites; warn or remove.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-ENTRANT-DETAIL.png" width="160" alt="Administrator — Entrant profile. Activity (cancellations, no-shows) and reservations."><br><b>Entrant profile</b><br><sub>Activity (cancellations, no-shows) and reservations.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-REMOVE-PROFILE.png" width="160" alt="Administrator — Remove profile?. Confirm removing the entrant profile."><br><b>Remove profile?</b><br><sub>Confirm removing the entrant profile.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-REMOVE-PROFILE-BLOCK.png" width="160" alt="Administrator — Remove + block device. Also block the device from signing up again."><br><b>Remove + block device</b><br><sub>Also block the device from signing up again.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-ENTRANT-WARNED.png" width="160" alt="Administrator — Entrant warning sent. The profile detail confirms sending the warning."><br><b>Entrant warning sent</b><br><sub>The profile detail confirms sending the warning.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-PROFILE-WARNED.png" width="160" alt="Administrator — Owner warning sent. The owner profile shows feedback after sending a warning."><br><b>Owner warning sent</b><br><sub>The owner profile shows feedback after sending a warning.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-PROFILES-ENTRANTS-REMOVED.png" width="160" alt="Administrator — Profile removed. Entrant gone from the list with a confirmation."><br><b>Profile removed</b><br><sub>Entrant gone from the list with a confirmation.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-PROFILES-ENTRANTS-BLOCKED.png" width="160" alt="Administrator — Removed + device blocked. Confirmation that the device is blocked."><br><b>Removed + device blocked</b><br><sub>Confirmation that the device is blocked.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-REMOVE-OWNER-PROFILE.png" width="160" alt="Administrator — Remove owner?. Confirm removing the owner and their campsites."><br><b>Remove owner?</b><br><sub>Confirm removing the owner and their campsites.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-PROFILES-OWNER-REMOVED.png" width="160" alt="Administrator — Owner removed. The administrator sees confirmation after owner moderation."><br><b>Owner removed</b><br><sub>The administrator sees confirmation after owner moderation.</sub></td>
<td></td>
</tr>
</table>

### Images

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-IMAGES.png" width="160" alt="Administrator — Browse uploaded images. Select campsite or profile images for moderation."><br><b>Browse uploaded images</b><br><sub>Select campsite or profile images for moderation.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-IMAGES-FOLDER.png" width="160" alt="Administrator — Campsite image group. Open the images associated with the selected campsite in the design."><br><b>Campsite image group</b><br><sub>Open the images associated with the selected campsite in the design.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-IMAGES-FOLDER-REMOVED.png" width="160" alt="Administrator — Campsite image removed. The image group reflects the removal."><br><b>Campsite image removed</b><br><sub>The image group reflects the removal.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-IMAGES-PROFILE.png" width="160" alt="Administrator — Browse profile photos. Switch the image browser to profile photos."><br><b>Browse profile photos</b><br><sub>Switch the image browser to profile photos.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-IMAGES-PROFILE-REMOVED.png" width="160" alt="Administrator — Profile photo removed. Review the details before confirming."><br><b>Profile photo removed</b><br><sub>Review the details before confirming.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-IMAGES-EMPTY.png" width="160" alt="Administrator — No uploaded images. The image moderation screen shows an empty state."><br><b>No uploaded images</b><br><sub>The image moderation screen shows an empty state.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-IMAGE-DETAIL.png" width="160" alt="Administrator — Image details. Who uploaded the image and when; remove."><br><b>Image details</b><br><sub>Who uploaded the image and when; remove.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-IMAGE-REMOVE.png" width="160" alt="Administrator — Remove campsite image. Confirm removal of the selected listing image."><br><b>Remove campsite image</b><br><sub>Confirm removal of the selected listing image.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-IMAGE-PROFILE-DETAIL.png" width="160" alt="Administrator — Profile photo detail. Review the selected photo and the associated profile."><br><b>Profile photo detail</b><br><sub>Review the selected photo and the associated profile.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-IMAGE-PROFILE-REMOVE.png" width="160" alt="Administrator — Remove profile image?. Confirm removing the profile image."><br><b>Remove profile image?</b><br><sub>Confirm removing the profile image.</sub></td>
<td></td>
<td></td>
</tr>
</table>

### Logs & messages

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-LOGS.png" width="160" alt="Administrator — Notification logs. Review notifications for the selected owner and date range."><br><b>Notification logs</b><br><sub>Review notifications for the selected owner and date range.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-LOGS-DATES.png" width="160" alt="Administrator — Log date range. Choose the period covered by the logs in the design."><br><b>Log date range</b><br><sub>Choose the period covered by the logs in the design.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-LOGS-DATES-14.png" width="160" alt="Administrator — Select the last 14 days. Set the date filter before viewing results."><br><b>Select the last 14 days</b><br><sub>Set the date filter before viewing results.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-LOGS-14.png" width="160" alt="Administrator — Logs for the last 14 days. Review activity for the selected time window."><br><b>Logs for the last 14 days</b><br><sub>Review activity for the selected time window.</sub></td>
</tr>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-LOGS-EMPTY.png" width="160" alt="Administrator — Nothing sent. No log entries match the current view."><br><b>Nothing sent</b><br><sub>No log entries match the current view.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-MESSAGES.png" width="160" alt="Administrator — Message log. Preview read-only owner–entrant conversations."><br><b>Message log</b><br><sub>Preview read-only owner–entrant conversations.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-MESSAGES-FLAGGED.png" width="160" alt="Administrator — Flagged-message mockup. The design shows a filtered moderation queue for conversations."><br><b>Flagged-message mockup</b><br><sub>The design shows a filtered moderation queue for conversations.</sub></td>
<td></td>
</tr>
</table>

### Account

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-ACCOUNT.png" width="160" alt="Administrator — Admin account. Admin profile with the role switch."><br><b>Admin account</b><br><sub>Admin profile with the role switch.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-VIEW-ENTRANT.png" width="160" alt="Administrator — Administrator viewing as entrant. The same administrator account opens the entrant navigation."><br><b>Administrator viewing as entrant</b><br><sub>The same administrator account opens the entrant navigation.</sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/CMPUT301F26carbon/carbon-events/images/part4/images/ui/admin/A-VIEW-OWNER.png" width="160" alt="Administrator — Admin as campsite owner. Admin using the owner role, with the owner&#x27;s bottom bar."><br><b>Admin as campsite owner</b><br><sub>Admin using the owner role, with the owner&#x27;s bottom bar.</sub></td>
<td></td>
</tr>
</table>
