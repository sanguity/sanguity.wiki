Sanguity doesn't connect to Garmin, Fitbit, Withings or other watch and scale makers directly. Instead, a phone app
sends what your phone's health store holds to Sanguity's **receiver**, a service of its own that listens on port 8731
by default (`RECEIVER_PORT`):

- **Android:** Health Connect, sent by the **Life Dashboard** app (formerly Life Dashboard Companion).
- **iPhone:** Apple Health, sent by **Life Dashboard for iPhone**, set up the same way as on Android. **Health Auto Export** is optional on an iPhone, for what Life Dashboard doesn't send.

One pairing code, shown with a new secret, holds both the upload address and the secret, for a phone and the watch or scale that feeds it: Life Dashboard's own scanner reads it.

Turn on your watch's or scale's own app's sync to Health Connect (Android) or Apple Health (iPhone), and the phone app
passes the readings on.

## Before you start

The phone has to reach the upload address. **Sources → Phone and watch** shows it: each public address on the
receiver's port, for example `http://nas.example.com:8731/ingest`. Copy it from the page rather than typing it. An iPhone sends to a plain `http://` address only on your home network (an IP address or a name ending in `.local`); anywhere else the address needs `https://`.

If the page says the address isn't known, or names this computer itself, an admin sets the address the phone can
reach under **Settings → Install → General → Host**. If the receiver is behind your own HTTPS reverse proxy, set the
upload address under **Settings → Install → General → Phone receiver** instead, and name that proxy there too, under **Receiver's trusted proxies** (it applies after a restart), so the receiver counts bad uploads by the address the proxy names and a stranger's hold up only the stranger. See [[HTTPS and Remote Access]].

## Connect a phone

Each profile has its own secret, so each person's phone uploads to their own profile. Owners and editors of the
profile do this; viewers don't see the section.

1. Choose the profile in the profile menu, then open **Sources → Phone and watch**.
2. Choose **Make a secret**. It's shown only now: copy it into the phone app. The address and the secret each have a Copy button.
3. Right after a secret is made, the section also shows one **pairing code**. Scan it with **Life Dashboard's own QR scanner**, not the phone's camera: it takes the upload address and the secret together. (Before 0.3.7 the section showed one code for each, which that scanner didn't read.) To pair by scanning later, make a new secret: the code is shown with it.
4. Or set up the phone app (below) by hand, with the upload address and the secret.
5. Start a sync in the phone app. The section turns to "Received … ago" when the first upload arrives.

The section walks you through the same steps for each phone. While its setup steps are open, it asks the server for a new upload every 5 seconds (every 30 seconds with them closed, and only while it's in view).

### Android: Life Dashboard

1. Install Life Dashboard from [Google Play](https://play.google.com/store/apps/details?id=com.owen282000.lifedashboard), where it's listed as **Health Data for Home Assistant** (a one-time fee), or free from [F-Droid](https://f-droid.org/packages/com.owen282000.lifedashboard/). Home Assistant isn't needed.
2. In Health Connect, let it read what you'd like sent, such as steps, heart rate, sleep, weight, blood pressure and
   glucose.
3. In the app, scan the pairing code, or set the upload address and the secret by hand. It signs each upload with the secret.

### iPhone: Life Dashboard

1. Install Life Dashboard for iPhone from the [App Store](https://apps.apple.com/app/id6824075761), where it's listed as **Health Data for Home Assistant** (US$5.99 once). Home Assistant isn't needed: where the app asks where your data should go, add a webhook destination.
2. Let it read what you'd like sent from Apple Health, such as steps, heart rate, sleep, weight, blood pressure and glucose.
3. Give it the upload address and the secret (or scan the pairing code), the secret as the webhook's signing secret. It signs each upload with the secret.
4. Tap **Send test** in the app, then **Sync Now**.

Its heart rate variability is Apple's SDNN, named so, on a line of its own beside an Android phone's RMSSD.

### iPhone, optional: Health Auto Export

Life Dashboard doesn't send a watch's ECG recordings, irregular rhythm notifications or Apple Health's Medications doses. Health Auto Export, a second app on the same iPhone, can, to the same profile with the same secret. Its REST API automations need the app's Premium subscription or its trial.

1. Add a REST API automation for each of these, with the upload address as its URL and a header `Authorization` with the value `Bearer <the secret>`, synced daily since the last sync:
   - A watch's ECGs: the data type **ECG** (a recording is about 1 MB as the app sends it).
   - Its irregular rhythm notifications: **Heart Rate Notifications**.
   - Medication doses logged in Apple Health's Medications (iOS 26 and later): its medications automation.
2. Health Auto Export setups from before, with Health Metrics and Workouts, keep working. Where both apps send a day's reading, Life Dashboard's is used.

Repeated and overlapping uploads count once, and the days are made the same way as for an uploaded Apple Health export, so both phones give the same Body and activity tab.

## A new phone, or a lost secret

The secret is shown only when it's made (afterwards only its last characters). To set up another phone, or if you lost it, choose **Make a new secret…**
and give the new one to the phone app (the pairing code comes with it). The old one stops working, so any phone still using it stops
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

**Delete all cycle data…** (or turning tracking off) deletes the receiver's copy (including a copy of its database that was set aside because it couldn't be opened), every archived upload's, and what
uploaded Apple Health exports brought. With tracking off, Apple Health's other reproductive records (pregnancy, contraception, lactation) aren't kept either. It can't reach backups made before, files already downloaded, or your phone;
the section lists these before you delete.

## What the receiver keeps

A profile's phone data stays in the receiver's folder (`WATCH_DIR`) while the profile exists, and goes when the
profile is deleted. It's in every backup. Phone data that no profile reads and no secret uploads to (left behind by a profile deleted with an older version) is deleted a week after the receiver first finds it. An admin can change the week under **Settings → Install → General → Phone receiver**. What a restore replaced is kept 30 days after the restore.

## If uploads stop

- Check **Sources → Phone and watch**: it says when the phone last sent something.
- If you made a new secret, give it to the phone app.
- **"The receiver got an upload, but this app can't see it."** The receiver notes when it last wrote each profile's summary. When that is more recent than the summary the app reads, or the app has none, the section says so, with when, in place of "Waiting for the first upload" or an old time: the app and the receiver use different watch folders, so the phone's uploads are taken but never shown. Give both the same `WATCH_DIR` (with compose, the app's watch volumes and the receiver's must come from the one folder; on TrueNAS, Unraid or CasaOS, the same Watch Data folder), then restart them.
- If the receiver can't read the file the app hands it its secrets in (damaged, or sealed with a key it doesn't have), it keeps the secrets it read last, or with none read yet refuses every upload, and says so in its log.
- Upgrading from a version without accounts: the default receiver port changed from port 8081 to 8731. Add
  `RECEIVER_PORT=8081` to `.env`, or update the upload address in the phone app. Otherwise watch data quietly stops
  arriving.

---

**More detail:** README:
[Connecting a phone (watch and scale data)](https://github.com/sanguity/sanguity/blob/main/README.md#connecting-a-phone-watch-and-scale-data),
[Supported sources today](https://github.com/sanguity/sanguity/blob/main/README.md#supported-sources-today),
[The server's settings](https://github.com/sanguity/sanguity/blob/main/README.md#the-servers-settings),
[Upgrading to a release](https://github.com/sanguity/sanguity/blob/main/README.md#upgrading-to-a-release) (the ports),
[Backup and restore](https://github.com/sanguity/sanguity/blob/main/README.md#backup-and-restore).
