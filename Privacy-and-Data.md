Sanguity is self-hosted only. Your data stays on your server; Sanguity makes no outside requests and has no telemetry.
Outside contact happens only for features you turn on.

## Encryption at rest

Records, documents, settings and the sensitive database fields are encrypted (AES-256-GCM) with the key in
`auth/data_key`, so a copied data folder or backup gives nothing away without the key. The setup service makes the
key on first start. The watch receiver encrypts what it keeps in `WATCH_DIR` with the same key. The key is never in
`DATA_DIR`, `WATCH_DIR` or a backup.

- **Back up the key file on its own** (a password manager, a USB stick in a drawer). Without it the data and every
  backup are unreadable, nobody can recover them, and nobody can sign in. Keep it apart from the backups: with it, a
  stolen backup is readable. See [[Backups and Restore]].
- **Not covered by the encryption:** account and profile names; your original exports in `RECORDS_DIR` (only read,
  never copied in plaintext); downloads from **Export everything** (portable on purpose); a backup's
  `manifest.json`, which lists its files and their checksums in plain text.
- **For a stolen disk or server,** also encrypt the disk: an encrypted ZFS dataset (TrueNAS), LUKS (Linux),
  FileVault (macOS) or BitLocker (Windows). The key file sits in the Sanguity folder, so on a disk that isn't
  encrypted it is next to the data.
- **Offline records on a phone** (Settings → You → This device → Offline records on this device, off by default) are
  outside Sanguity's encryption: anyone who can use the phone unlocked could read them. Leave it off on a shared
  phone.

## What never leaves the server

- No telemetry, and no Sanguity account: nothing is sent to the project.
- **Logs hold no health data.** Neither nginx nor the app keeps an access log, so the names of uploaded files,
  searches and links aren't written anywhere. An error is logged with where it happened, not with what it was
  reading.
- **Failed sign-ins** are throttled and logged, and admins see a notice over Settings → Install. Nothing is sent
  outside the server.
- **Photos on a journal entry** are stored with their location data taken out, and a JPEG's embedded thumbnail, which can hold the picture as it was before a crop, is removed too.
- **Admins manage accounts, not records:** being an admin doesn't show anyone's records.
- **Settings that can't be read fail closed.** If a server settings file can't be read, a running server keeps the values it has and refuses changes, and one starting without a good copy refuses to start, rather than quietly run on defaults that drop the outbound proxy or raise the upload limits (see [[Settings and Configuration]]).
- **Tight containers.** Every container drops all Linux capabilities, in a release install the web container sees only its own folder, read-only, and setup refuses to run as root (`PUID` 0).
- A **"What is this test?"** link beside a lab is opened by your browser, in a new tab, only when you follow it. It
  is the page's own address alone: nothing about the result or the person goes with it.

## Outside connections and their controls

Each of these happens only once someone turns it on or asks for it:

| Feature | Who is contacted | When |
|---|---|---|
| **Check for new versions** (Settings → Install → General → This server; off by default) | api.github.com | once a day, with nothing about the server or anyone on it sent |
| **Sign-in provider** (OIDC) | that provider | as someone signs in with it, or an admin tests it |
| **Notifications** (your own ntfy server) | that server | for the notifications people turn on; a notification says only which profile and what kind |
| **Text recognition languages** | raw.githubusercontent.com | for a language file an admin asks for, once downloading them is turned on |
| **SMART Health Links** (Experimental) | the link's host, and any other server the link names | only after you confirm each one; HTTPS only |

**Connected sources** (portals and health plans) are experimental and hidden, off unless turned on from the command line. While they're off, nobody is contacted for them and Outside connections doesn't list them.

**To see and control them:** **Settings → Install → Outside connections** (admins) lists every host the install may
contact, grouped by purpose, with when each was last contacted. There an admin can:

- turn each kind of outside contact off with its switch, or every one at once with **No outside connections at all**
  (then every feature that would contact a host says why it doesn't);
- block a host;
- check one with **Test** (it looks up the name, connects and checks the HTTPS certificate, sending nothing more);
- set an outbound proxy;
- read and clear the history of contacts.

Every outbound request goes through one gateway that refuses any host not listed there, and disconnecting a source
stops all contact with it. Each host contacted is also in the profile's activity log.

**Data you send out yourself:**

- **Share links** (Profile → Sharing → Share links, owners): a read-only, expiring link to the sections, labs and dates
  you choose. The form says what anyone holding the link will see. Revoke it any time; every view is logged.
- **Calendar feeds** (Profile → Sharing → Calendar feed; see [[Accounts and Sharing]]): events say only "Appointment" or "Labs expected" unless you
  choose full details, since calendars often sync to a phone maker's or email provider's cloud. Results and diagnoses
  are never included.

## The activity log

- **A profile's activity** (Profile → Sharing → Activity, for its owners): who opened its records and documents, who
  shared, renamed or changed it, and when; every share-link view; each host contacted for it.
- **Install activity** (Settings → Install → Logs and activity, for admins): account changes and changes to the
  server's settings. It never shows anyone's records.

Entries are kept for a year, or what an admin sets under **Logs and activity → Logging** (30 days to 10 years).
Choosing fewer days asks first, with the count of entries the next daily clean-up deletes.

## Export everything

To take a profile with you, open **Profile → Sharing → Export everything** (owners and editors). It downloads one zip:
records as imported with the corrections made to them, the journal and its photos, the medication log and reminders,
documents, settings, watch data and uploaded files; the activity log only in an owner's export.

- Load it into another Sanguity by uploading it on a profile's import page (Sources → Upload files), or with
  `server.manage create-profile` and `import`. The corrections come back undoable.
- Or export as **FHIR R4**: a standard bundle other health apps can read, of the kinds of records ticked, with the
  documents' files beside it.

The download is not encrypted (it's portable on purpose): store it like any other copy of your records.

## Deleting a profile

To delete a profile and everything in it, for everyone it's shared with, an owner opens **Profile → Rename or
delete**, chooses **Delete profile…** and types the profile's name. It can't be undone. Its records, documents,
settings, activity log and sharing go, and so does the watch receiver's copy of its phone data. The page offers
**Export everything first**.

What isn't deleted: your original exports, and older backups. A backup can't be rewritten, so the profile stays in
the backups made before until those backups are deleted. Export the profile first if you might want it back.

## Signing in safely

- Passwords are hashed with Argon2id, at least 12 characters (8 with two-factor sign-in on); passwords found in
  public breaches are refused, checked against a list on your server.
- Turn on two-factor sign-in or add a passkey under **Settings → You → Sign-in and security**, where you can also see
  and sign out your sessions.
- **Put Sanguity behind HTTPS** (a reverse proxy, Tailscale or similar) before using it outside your home network.
  Sanguity itself serves plain HTTP on `WEB_PORT`.

---

More detail: [README: Privacy and security](https://github.com/sanguity/sanguity/blob/main/README.md#privacy-and-security),
[Encryption at rest](https://github.com/sanguity/sanguity/blob/main/README.md#encryption-at-rest),
[Share links](https://github.com/sanguity/sanguity/blob/main/README.md#share-links),
[docs/security-review.md](https://github.com/sanguity/sanguity/blob/main/docs/security-review.md),
[docs/fhir-export.md](https://github.com/sanguity/sanguity/blob/main/docs/fhir-export.md)
