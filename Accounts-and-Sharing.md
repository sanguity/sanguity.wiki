Sanguity keeps two things apart:

- An **account** is a person who signs in. Each has their own username, password and settings (units, theme, date format).
- A **profile** is a person whose health is tracked. It holds their records.

One account can look after several profiles (a parent and a child), and a profile can be shared with several accounts (a caregiver), each as **owner**, **editor** or **viewer**. Being an **admin** is separate: it lets someone manage accounts and the install, and doesn't show them anyone's records.

## Roles on a profile

Roles are per profile: the same person can be an owner of one profile and a viewer of another.

| | Viewer | Editor | Owner |
|---|---|---|---|
| See the records, documents and the visit summary | Yes | Yes | Yes |
| Make a calendar feed for themself | Yes | Yes | Yes |
| Add, correct and import records; change the profile's settings | No | Yes | Yes |
| Export everything | No | Yes (without the activity log) | Yes |
| Share the profile, change roles, make share links | No | No | Yes |
| See the profile's activity log; rename or delete it | No | No | Yes |

An admin who isn't a member of a profile can't see it at all.

## Add an account for someone

Admins add accounts under **Settings → Install → Accounts and sign-in → People**:

1. Under **Create an account**, type a username. Tick **Admin** only if they should manage the install too.
2. Press **Create account**. A one-time password is shown, once.
3. Give it to them privately. It works for 7 days by default (**A one-time password works for (days)** under **Sign-in rules**). They choose their own password when they first sign in with it.

Once the server has more than one account, an admin needs an authenticator app or a passkey on their own account to use anything under **Settings → Install**. See [[Sign-in and Security]].

## Manage an account

Each account's **⋯** menu (**Manage** *name*) under **Settings → Install → Accounts and sign-in → People** has:

- **Make admin…** or **Remove admin…**
- **Reset password…**: their password stops working at once, they're signed out everywhere, and you get a one-time password to give them.
- **Turn off two-factor sign-in…**: for someone who lost their phone and recovery codes. It removes their authenticator app and every passkey.
- **Disable…** (they're signed out and can't sign in; their profiles and records stay as they are) and **Enable**.
- **Link a … identity…**, when a sign-in provider is set up (see [[Sign-in and Security]]).
- **Remove account…**: deletes the account for good. Profiles only it owned go to another account you choose.

Each change but Enable is asked first. Making an admin, resetting a password and turning off two-factor sign-in also ask you to confirm it's you (see [[Sign-in and Security]]). On the server, some of the same can be done from the command line:

| Command | What it does |
|---|---|
| `docker compose exec app python -m server.manage list` | Accounts, profiles and who has which role |
| `docker compose exec app python -m server.manage reset-password NAME` | One-time password for a locked-out account |
| `docker compose exec app python -m server.manage remove-user NAME --hand-to OTHER` | Delete an account for good (also under **Settings → Install → Accounts and sign-in**); profiles only it owned go to OTHER |

## Create a profile

To keep records for someone else (a child, a parent), open the profile menu (top left) and choose **New profile**. Give it the person's name. You become its owner.

By default anyone signed in can create profiles. An admin can change that under **Settings → Install → Accounts and sign-in → Sign-in rules → Who may create profiles** (**Everyone signed in** or **Admins only**). With **Admins only**, others ask an admin, who makes the profile and shares it with them.

To switch between profiles, pick one in the profile menu: it switches on every page. (Closing a panel, switching profile or reloading with words typed and unsaved asks first.)

## Share a profile with another account

A profile's settings and sharing are on its own page: open the profile menu and choose *name*'s profile, the first item. It has three parts: **About** (About this person, insurance cards, the emergency card, milestones, renaming or deleting it), **Dashboard and labs** and **Sharing**. In this wiki that page is called **Profile**.

To share it (owners only):

1. Make sure the other person has an account on this server (see above).
2. Open the profile's page, then **Sharing → People**.
3. Under **Share with someone**, type their username, pick a role, and press **Share**.

In the same list, an owner can change anyone's role or press **Remove**. Making someone an owner, taking owner away, or changing your own role is asked first, since only another owner can undo it. Anyone can **Leave** a profile shared with them, except its only owner: make someone else an owner first.

When someone is removed or made a viewer, a phone upload secret they made stops working (the Remove button says so first): someone who can change the profile makes a new one under **Sources → Phone and watch**.

## A family on one install

A common setup:

- **An account for each adult who signs in**, made by the admin.
- **A profile for each person whose records you keep**, including children who don't sign in.
- **A child's profile owned by a parent** and shared with the other parent as **owner** or **editor**.
- **A relative or caregiver who only needs to look** shares as **viewer**.

Each person's own settings (units, theme, date format, notifications, under **Settings → You**) stay theirs. A profile's settings (Overview tiles, tabs, milestones, ranges) are the profile's, for everyone it's shared with.

For a child, set the birth date and sex under **Profile → About this person**: Body and activity then shows growth charts.

## Share part of a profile with someone without an account

A **share link** is a read-only, expiring link to chosen parts of a profile, for a clinician or a relative. Owners make them under **Profile → Sharing → Share links**:

1. Press **New share link**.
2. Give it a name, so you know which link it is (only owners see it).
3. Under **What it shows**, tick the sections: for example Visits and hospital stays, Lab results, Medications, Procedures, imaging and reports, Upcoming appointments, Journal (and, ticked on its own, its photos), Costs and claims. With Lab results, you can pick **Which labs**.
4. Choose the dates (**Records from**, **to**) and when it **Stops working after**: from 1 hour to 90 days.
5. Read what the form says anyone holding the link will see, then press **Make the link**.
6. Copy the link now, or show its QR code: it's shown only this once.

A share link never shows documents, report text, settings or other profiles, and nothing can be changed through it. The shared page takes the link's token out of its address once it has read it, so a printout doesn't carry a working link. It stops working when it expires, when any owner presses **Revoke**, or when the owner who made it stops being an owner (for good). Each time it's opened is logged in **Profile → Sharing → Activity**, with the address it came from.

The person you send it to has to reach your Sanguity: outside your home network or tailnet, that means HTTPS from the internet. If an admin has set a public address (**Settings → Install → General → Host**), links are made from it, whatever address you opened Sanguity at.

## Put appointments in your calendar

The **calendar feed** gives your own calendar app (iPhone or Mac Calendar, Google Calendar, Outlook) a private address to subscribe to. Anyone who can view a profile can make one for themself, under **Profile → Sharing → Calendar feed**:

1. Choose **What each event says**: **Minimal** ("Appointment", "Labs expected" or "Medication", the time and a link back) or **Full** (titles, places, panels, medication names). Calendars often sync to a phone maker's or email provider's cloud, so Minimal is the default. Neither ever includes results or diagnoses.
2. Choose whether to also show expected lab draws and medication reminders (the times from a medication schedule's **Remind me**).
3. Press **Create my calendar feed** and copy the address: it's shown only once. The page lists the steps for each calendar app.

It lists the profile's upcoming appointments and, where a lab panel has been drawn at a steady rhythm, the next expected draw as a tentative all-day event marked "expected, not scheduled". Nothing is sent: your calendar app fetches the feed every few hours. Google Calendar and Outlook on the web fetch from their own servers, so they need Sanguity reachable over HTTPS from the internet; a phone on your home network or tailnet works without that.

The address is the only credential. **Get a new address** if it gets out; **Turn off my feed** stops it everywhere. A feed also stops for good when your access to the profile ends, you change your password, remove a passkey, sign out all other devices or sign in with a recovery code, or an admin resets your password or two-factor sign-in: make a new one then. Owners see everyone's feeds of the profile and can turn any off.

More detail: [What you get](https://github.com/sanguity/sanguity/blob/main/README.md#what-you-get) (Sharing and taking it with you), [Share links](https://github.com/sanguity/sanguity/blob/main/README.md#share-links), [Calendar reminders](https://github.com/sanguity/sanguity/blob/main/README.md#calendar-reminders), [Privacy and security](https://github.com/sanguity/sanguity/blob/main/README.md#privacy-and-security), [Who can reach what](https://github.com/sanguity/sanguity/blob/main/docs/security-review.md#who-can-reach-what)
