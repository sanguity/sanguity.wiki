Sanguity can put appointments, expected lab draws and medication reminders in your own calendar app, and send
notifications to a server you run yourself. Both are off until you set them up. Notifications are one of the newest
parts of Sanguity and have had the least use.

## Calendar feeds

A calendar feed is a private address your calendar app (iPhone or Mac Calendar, Google Calendar, Outlook) subscribes
to. Your calendar app fetches it every few hours; nothing is sent from Sanguity.

It lists the profile's:

- upcoming appointments, imported or typed in;
- expected lab draws: where a lab panel has been drawn at a steady rhythm, the next one as a tentative all-day event
  marked "expected, not scheduled". It's a guess from past draws, never an order or a booking;
- medication reminders (below);
- your follow-ups with a date, and the response dates of your records requests.

To make one:

1. Open the profile menu → "<name>'s profile" → **Sharing → Calendar feed**.
2. Choose **What each event says**:
   - **Minimal**: "Appointment", "Labs expected" or "Medication", the time and a link back to Sanguity.
   - **Full**: the visit's title, where and with whom, which lab panels, the source it came from, and a medication's
     name and instructions.
3. Leave on or turn off **expected lab draws** and **medication reminders**.
4. Choose **Create my calendar feed**, copy the address and subscribe to it:
   - **iPhone or iPad:** Settings → Apps → Calendar → Calendar Accounts → Add Account → Other → Add Subscribed Calendar.
   - **Mac (Calendar):** File → New Calendar Subscription; set Auto-refresh to every hour or day.
   - **Google Calendar:** on the web, Other calendars → + → From URL.
   - **Outlook:** Add calendar → Subscribe from web.

Calendars often sync to your phone maker's or email provider's cloud, which is why Minimal is the default. Neither
setting ever includes results or diagnoses. A follow-up says only "Sanguity follow-up", and a records request
"Sanguity records request", unless you tick to show its words (or who it went to) on it; then only your own feed shows
them.

**Keep the address private.** It's the only credential and it's shown once. Anyone with it sees what the feed shows. If
it gets out, choose **Get a new address** (the old one stops working); **Turn off my feed** stops it in every calendar
app.

Good to know:

- Anyone who can view a profile can make a feed of it for themself. Owners see everyone's feeds of the profile and can
  turn any off.
- A feed stops for good when your access to the profile ends, when you change your password, remove a passkey, sign
  out all other devices, sign in with a recovery code, or an admin resets your password or two-factor sign-in. Make a
  new one then.
- Google Calendar and Outlook on the web fetch from their own servers, so they need Sanguity reachable over HTTPS from
  the internet. A phone on your home network or tailnet works without that.
- With a public address set (**Settings → Install → General → Host → Public addresses**), feed addresses are made from
  its first `https://` address, whatever address you opened Sanguity at.

## Medication reminders

To have your calendar remind you of a medication:

1. Make a calendar feed first (above), with medication reminders on.
2. Open the medication on the **Medications** tab (or the Timeline); in its details, owners and editors choose **Add a schedule**: times
   of day with the amount at each, which days, from and (optionally) until. A schedule runs from the medication's start, so one that starts later gives no reminders or missed doses before it.
3. Leave **Remind me in my calendar** on.

The feed lists each as a repeating event in the time zone it was set in. A reminder ends on its until day, or on the
day the records say the medication stopped. Turn **Remind me** off on a schedule line to take it out of the feed. As
needed and paused lines don't remind. Your calendar app does the reminding.

## Notifications on your own terms

Notifications are off by default. Nothing is sent until an admin sets up a notification server **you run yourself**
(a self-hosted [ntfy](https://ntfy.sh) server) and you turn them on.

**What a notification says.** Only which profile and what kind:

- "Sanguity: a dose is due for Ben"

Never a result, a medication, an amount or anything else of the records. Tapping one opens Sanguity, where you sign in
to see what it is (once a public address is set under **Settings → Install → General → Host**).

**What they're for:** **Dose reminders**, at the times of the medication schedules with Remind me on, in the time zone they were set in. Paused and as-needed lines don't remind. (A **New results** kind, for a connected portal's sync, appears only on an install where connected sources are turned on; they're hidden and **Experimental**, and uploads never send it.)

### For an admin: set the server

1. Open **Settings → Install → General → Notifications**.
2. Type the **Notification server**'s address, like `https://ntfy.example.com` (https only, unless the server is on
   your local network).
3. If your ntfy server needs one, type its **Access token**. It's saved encrypted and never shown again, and sent
   only to the server it's for. It can be set as `NOTIFY_TOKEN` in the server's environment instead.
4. Save, then **Send a test**.

### For everyone: turn them on

1. Open **Settings → You → Notifications** (it appears once an admin has set the server).
2. In the ntfy app on your phone, subscribe to the address shown under **Your topic** (Subscribe to topic, Use another
   server). **Send a test** checks it arrives.
3. For each profile you can see, tick **Dose reminders**.

Your topic is yours alone and can't be guessed; keep its address to yourself, since whoever subscribes to it sees what's
sent there. If someone else has seen it, choose **Make a new topic** and subscribe again on each device. It's also made
new for you when you change your password, remove a passkey or sign out all other devices (a lost phone's ntfy app
holds the old one): the page says so, and you subscribe to the new one.

A profile's notifications go only to the people who turned them on and can still see it. Each is sent once, tried
again a few times if the server doesn't answer; one that never goes through is listed in Install activity, without its
words.

More detail: [README: Calendar reminders](https://github.com/sanguity/sanguity/blob/main/README.md#calendar-reminders),
[Notifications](https://github.com/sanguity/sanguity/blob/main/README.md#notifications),
[Share links](https://github.com/sanguity/sanguity/blob/main/README.md#share-links) (the address links are given at)
