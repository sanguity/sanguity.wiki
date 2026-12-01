Sanguity doesn't connect to Garmin, Fitbit, Withings or other watch and scale makers directly. Instead, a phone app
sends what your phone's health store holds to Sanguity's **receiver**, a service of its own that listens on port 8731
by default (`RECEIVER_PORT`):

- **Android:** Health Connect, sent by the **Life Dashboard** app (formerly Life Dashboard Companion).
- **iPhone:** Apple Health, sent by the **Health Auto Export** app.

Turn on your watch's or scale's own app's sync to Health Connect (Android) or Apple Health (iPhone), and the phone app
passes the readings on.

## Before you start

The phone has to reach the upload address. **Sources → Phone and watch** shows it: each public address on the
receiver's port, for example `http://nas.example.com:8731/ingest`. Copy it from the page rather than typing it.

If the page says the address isn't known, or names this computer itself, an admin sets the address the phone can
reach under **Settings → Install → General → Host**. If the receiver is behind your own HTTPS reverse proxy, set the
upload address under **Settings → Install → General → Phone receiver** instead. See [[HTTPS and Remote Access]].

## Connect a phone

Each profile has its own secret, so each person's phone uploads to their own profile. Owners and editors of the
profile do this; viewers don't see the section.

1. Choose the profile in the top bar, then open **Sources → Phone and watch**.
2. Choose **Make a secret**. It's shown only now: copy it into the phone app. The address and the secret each have a Copy button and a QR code to scan with the phone's camera.
3. Set up the phone app (below) with the upload address and the secret.
4. Start a sync in the phone app. The section turns to "Received … ago" when the first upload arrives.

The section walks you through the same steps for each phone.

### Android: Life Dashboard

1. Install [Life Dashboard from F-Droid](https://f-droid.org/packages/com.owen282000.lifedashboard/).
2. In Health Connect, let it read what you'd like sent, such as steps, heart rate, sleep, weight, blood pressure and
   glucose.
3. In the app, set the upload address and the secret. It signs each upload with the secret.

### iPhone: Health Auto Export

Sending to a server needs the app's Premium subscription or its trial.

1. Add a REST API automation with the upload address as its URL, a header `Authorization` with the value
   `Bearer <the secret>`, data type Health Metrics in JSON (steps, distance, active energy, heart rate, resting heart
   rate, HRV, blood oxygen, respiratory rate, VO2 max, weight, body fat, lean mass, sleep, blood pressure, body
   temperature), time grouping by hours, and a schedule (hourly or daily, since the last sync). Keep the time
   grouping once set: changing it later sends the same steps again in other intervals.
2. Add the others you need, each with the same address and header:
   - **Workouts**, with their heart rate data (for heart rate zones).
   - For a glucose meter or a CGM, **Blood Glucose** alone, with no time grouping, so each reading comes on its own.
   - For a watch's ECGs, one with the data type **ECG** and one with **Heart Rate Notifications**, synced daily (a
     recording is about 1 MB as the app sends it).
   - For medication doses logged in Apple Health's Medications (iOS 26 and later), its medications automation.

Repeated and overlapping uploads count once.

## A new phone, or a lost secret

The secret is shown only when it's made. To set up another phone, or if you lost it, choose **Make a new secret…**
and give the new one to the phone app. The old one stops working, so any phone still using it stops
uploading until it gets the new one.

A secret also stops working when the person who made it can no longer change the profile (removed, made a viewer, or
their account disabled). Someone who can change the profile then makes a new one.

## What arrives, and where it shows

| Data | Where |
|---|---|
| Steps, heart rate, HRV, sleep stages, workouts, weight and body composition, blood pressure (with its pulse when the cuff gives one), body temperature, blood oxygen, respiratory rate, cardio fitness (VO2 max) | **Body and activity** |
| Blood glucose, from a meter or a continuous glucose monitor (CGM) | **Body and activity**: a meter's readings as they are, a CGM's days summarised with time in the standard ranges |
| Heart rate zones on workouts | **Body and activity**, from a maximum heart rate typed in **About this person**, or else estimated from the age (a convention, labelled so, not advice) |
| ECG recordings and irregular rhythm notifications (Apple Watch only; Health Connect has no ECG type) | **Timeline** ("ECG & rhythm"): what the watch said, word for word. Sanguity doesn't read or judge the trace |
| Medication doses marked Taken or Skipped in Apple Health (iPhone only) | The medication's log, said to be from Apple Health |

Readings are split into days in the phone's own time zone. Choose mg/dL or mmol/L for glucose under **Settings →
You → Display → Units**.

You can also upload an Apple Health export (Export All Health Data) under **Sources → Upload files**; a reading that
comes both ways counts once. See [[Getting Records In]].

## Cycle tracking and privacy

Menstrual cycle tracking is **off for every profile** until one of its owners turns it on under **Sources → Phone and
watch → Cycle tracking**. It covers periods, flow, ovulation tests, cervical mucus and spotting, from either phone
app.

- **Off:** the receiver takes cycle records out of each upload before keeping anything, so they're never stored. An
  Apple Health export uploaded while it's off is kept without them.
- **Sexual activity is never kept**, on or off.
- **On:** only owners and editors see them (a Timeline lane and, when ticked, under the Labs charts). Viewers don't,
  and aren't told cycle tracking is on. They're never in a share link; an export or a visit summary has them only when
  you tick them in, each time.
- **Nothing predicts periods or fertile days.**

To send them: on Android, let Life Dashboard read cycle tracking in Health Connect. On iPhone, add a Health Auto Export
REST API automation like the others, with Cycle Tracking's menstrual flow, ovulation test result, cervical mucus
quality and spotting (intermenstrual bleeding), and no time grouping.

**Delete all cycle data…** (or turning tracking off) deletes the receiver's copy, every archived upload's, and what
uploaded Apple Health exports brought. It can't reach backups made before, files already downloaded, or your phone;
the section lists these before you delete.

## What the receiver keeps

A profile's phone data stays in the receiver's folder (`WATCH_DIR`) while the profile exists, and goes when the
profile is deleted. It's in every backup. Phone data that no profile reads and no secret uploads to (left behind by a profile deleted with an older version) is deleted a week after the receiver first finds it. An admin can change the week under **Settings → Install → General → Phone receiver**.

## If uploads stop

- Check **Sources → Phone and watch**: it says when the phone last sent something.
- If you made a new secret, give it to the phone app.
- Upgrading from a version without accounts: the default receiver port changed from port 8081 to 8731. Add
  `RECEIVER_PORT=8081` to `.env`, or update the upload address in the phone app. Otherwise watch data quietly stops
  arriving.

---

**More detail:** README:
[Connecting a phone (watch and scale data)](https://github.com/sanguity/sanguity/blob/main/README.md#connecting-a-phone-watch-and-scale-data),
[Supported sources today](https://github.com/sanguity/sanguity/blob/main/README.md#supported-sources-today),
[The server's settings](https://github.com/sanguity/sanguity/blob/main/README.md#the-servers-settings),
[Upgrading to a release](https://github.com/sanguity/sanguity/blob/main/README.md#upgrading-to-a-release),
[Backup and restore](https://github.com/sanguity/sanguity/blob/main/README.md#backup-and-restore).
