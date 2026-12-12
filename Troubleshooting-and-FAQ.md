Commands on this page are run in the folder that holds your compose file. If it isn't named `compose.yaml` (for example
you kept the release's as `compose.release.yaml`), add `-f` and its name after `docker compose`.

## Which version is this, and a bug report

Your menu (top of the sidebar, or the phone's **Your menu**) shows the version this server runs, to everyone signed in. **Copy details for a bug report** copies the version, browser, system, screen, light or dark and text size. It is copied and sent nowhere, and it works over plain HTTP too. Paste it into the [bug report](https://github.com/sanguity/sanguity/issues/new?template=bug-report.yml) form, and add what you did and what you expected. Never paste real records into an issue.

On the server, `docker compose exec app python -m server.manage version` prints the same version (a checkout names its last release, `-dev` and the commit where the server can read the checkout; a compose checkout install's app container can't, and says "a checkout").

## Where the logs are

- **Docker Compose:** `docker compose logs app` (the phone receiver's: `docker compose logs receiver`).
- **TrueNAS:** Apps, Sanguity, then the Logs of its app container.
- **Unraid:** Docker, Sanguity's icon, then Logs.
- **CasaOS:** `docker logs sanguity-app` on the CasaOS machine.

**Settings → Install → Logs and activity → Logging** says where this install's logs are read, and sets the log level
(it applies after a restart). The logs hold no health data: no access log, no file names, no record contents.
Sign-ins and refusals are there; who viewed what is in each profile's activity (Profile → Sharing → Activity).

## The setup code

To create the first account you need the one-time setup code.

- It's in the app's log: `docker compose logs app` shows it.
- It's also written to `setup-code.txt` in the data folder (`./data` by default), readable only by the app's user.
- A new code is made each time the app starts until the first account exists, so use the newest one. "That setup
  code is wrong" means it's an older one: look in the log again.
- Once the first account exists, the code is gone. Someone locked out of an existing account needs
  `docker compose exec app python -m server.manage reset-password NAME` instead.

## A port is already in use

Sanguity publishes **8730** for the web app and **8731** for phone uploads. If Docker says a port is already
allocated or in use, another app has it: set free ports in `.env` (copy `.env.example` if you have none), where the
lines are:

```sh
WEB_PORT=8730
RECEIVER_PORT=8731
```

Change the numbers, then `docker compose up -d`, and open Sanguity at the new web port. If you change `RECEIVER_PORT`, update the upload address in the phone app too, or watch
data quietly stops arriving. (Upgrading from a version without accounts? The old defaults were 8080 and 8081; see the
README's upgrade notes.) For a second copy on the same machine, also give it its own `COMPOSE_PROJECT_NAME` in its
`.env`.

## The app doesn't start

Look at the end of `docker compose logs app`: the app says why it stopped and what to do. The common cases:

- **The key is missing.** "This install's records are encrypted, and can't be read without the key they were written
  with." Put that key file back at `auth/data_key` (on a release install, in `./auth`, `AUTH_DIR`). Without it nobody
  can read the data; see [[Backups and Restore]].
- **The key is the wrong one.** "The key file … isn't the one this install's records were encrypted with." You've put
  a different install's key, or a new one, in its place. Put back the key the data was written with.
- **Profile folders a new database never made.** "… holds N profile folders this database never made …": the
  database (`sanguity.db`) was deleted, removed when it was damaged, or another one put in its place. The app stops
  before changing anything, so those folders and their uploads, documents and photos are safe. With the app stopped,
  put back the very `sanguity.db` they were made with (not an older copy), or restore the backup they belong with
  ([[Backups and Restore]]). To start afresh without them, on purpose, move the `profiles/` folder out of the data
  folder and start again.
- **The password pepper is missing.** Restore the database from a backup.
- **Setup refuses to run as root.** `PUID` 0 is refused, and the log says so. Set `PUID` and `PGID` to a user and `chown -R` the data, backups, watch and auth folders to that user (see [[Installation]]).
- **`server-settings.json` can't be read** (damaged, or owned by another user after a `PUID` change). The server stops at start-up and says why in its log, rather than run on the defaults. Give the file back to the app's user (`chown PUID:PGID` on `DATA_DIR/server-settings.json`), restore it from a backup, or start over with `docker compose run --rm app python -m server.manage config reset --all`: see [[Settings and Configuration]].
- **The all-in-one container stops before writing anything** because `/data` or `/run/secrets/sanguity` isn't a folder mounted from the machine. Mount them (`-v <folder>:/data`).
- **A setting saved in the app keeps it from working.** A setting that needs a restart and fails goes back to the last
  values that worked by itself, and the bar over Settings → Install says why. For one that locks everyone out, use
  `server.manage config reset` or `SANGUITY_SAVED_SETTINGS=off`: see [[Settings and Configuration]].

## Can't sign in, or the page refuses the address

- **"Request refused (cross-site check)"**: add the address you open Sanguity at to the public addresses
  (**Settings → Install → General → Host**).
- **"This address isn't one of this server's"**: with a public address set, Sanguity answers only at its own names
  (and IP addresses, `localhost` and home-network names like `.local` or `.lan`). Add the address, as you type it in
  the browser (`https://nas.example.com:8443`), to the public addresses.
- **Signed out with unsaved words?** Two minutes before a sign-in ends the page says so, and what you've written and not saved is kept: save it after signing in again, in a new tab. Signing in again takes you back to the page you asked for.
- **Locked out entirely**: see [[Settings and Configuration]] for `server.manage config` and
  `SANGUITY_SAVED_SETTINGS=off`. Lost your phone and recovery codes? On the server, run
  `docker compose exec app python -m server.manage disable-2fa NAME`.
- **Passkeys aren't offered**: they need HTTPS (or `http://localhost`) and a name, not an IP address. See
  [HTTPS and Remote Access](HTTPS-and-Remote-Access) and [Sign-in and Security](Sign-in-and-Security).

## Phone uploads don't show

- **Sources → Phone and watch** says when the phone last sent something. If it says "The receiver got an upload, but this app can't see it", the app and the receiver use different watch folders: give both the same `WATCH_DIR` (the same Watch Data folder on TrueNAS, Unraid or CasaOS) and restart them. See [[Phone and Watch]].
- Scan the **pairing code** with Life Dashboard's own scanner, not the phone's camera.

## Offline, and the phone app

- **Installing to the home screen** (Add to Home Screen on iPhone, Install app on Android) needs HTTPS, or
  `http://localhost`.
- **The installed app opens offline but shows no records.** That's the default: the app's pages are kept on the
  phone, its records aren't. To read the last profile you opened offline, turn on **Settings → You → This device →
  Offline records on this device**. That copy is outside Sanguity's encryption; leave it off on a shared phone.

## An export doesn't import

This is a beta: keep your original exports whatever happens.

- **Too big?** Uploads have limits (Settings → Install → General → Uploads and Health Links). While an import reads an
  upload, a decrypted copy sits in the app container's `/tmp`, in memory, so it needs room for the largest upload you
  import. An upload that won't fit is refused, saying how much it needs. In the TrueNAS app, raise **Memory** under
  Resources.
- **PDF lab reports** (Quest or Labcorp) are Experimental: check each value against the PDF before adding. A file named `.zip` that isn't a zip says so.
- **The format isn't read?** Open a
  [portal-support issue](https://github.com/sanguity/sanguity/issues/new?template=portal-export.yml) with an
  **anonymised** sample. Never attach real records to an issue: issues are public and stay online.

To make the sample, download `tools/anonymise.py` (one file, Python 3.12 or later, no dependencies, never connects to
anything) and run it on the export as you downloaded it:

```sh
python3 anonymise.py ~/Downloads/MyChart.zip                  # writes MyChart-anonymised.zip beside it
```

It changes names, identifiers, addresses, dates and notes, and keeps the shape Sanguity reads. **It is a first pass,
not a guarantee.** Read its report, read the copy, and search it for your name, birth date, address and record
numbers before you share it. If you're not sure it's clean, don't attach it: describe the files in the issue instead.
See [[Contributing]], and [Getting Records In](Getting-Records-In) for the formats Sanguity reads.

## FAQ

**Is Sanguity a cloud service?**
No. You run it yourself, on a computer, NAS or Raspberry Pi you control. There is no Sanguity account, no hosted
version, and the app makes no connections you haven't set up.

**Does it give medical advice?**
No. Sanguity shows what your records say. It doesn't diagnose, interpret results or recommend treatment. Highlighted
values are flagged against the reference ranges in your own lab reports; your care team interprets them in context.

**What does it cost?**
Nothing. It's free and open source under the GNU AGPL v3.

**Can my family use it?**
Yes. Each person signs in with their own account, and each person whose health is tracked has a profile. One account
can look after several profiles, and a profile can be shared with several accounts as owner, editor or viewer.

**Can I look around before adding my own records?**
Yes. Tick **Also add a demo profile** as you create the first account, or add it later under **Settings → Install →
General → Demo profile**: a separate profile of fictional records. **Remove demo** there deletes it and nothing else.

**What hardware do I need?**
Anything that runs Docker. The released image is built for x86-64, 64-bit ARM and 32-bit ARM, a Raspberry Pi among
them.

**Is it ready to rely on?**
It's a public beta that a few people now use and test. Keep your original exports, take a backup before upgrading, and check your emergency card
against your records before relying on it.

---

More detail: [README: Install (Docker)](https://github.com/sanguity/sanguity/blob/main/README.md#install-docker),
[What beta means](https://github.com/sanguity/sanguity/blob/main/README.md#what-beta-means),
[Install as a phone app](https://github.com/sanguity/sanguity/blob/main/README.md#install-as-a-phone-app),
[Uploading records in the app](https://github.com/sanguity/sanguity/blob/main/README.md#uploading-records-in-the-app),
[docs/anonymising-exports.md](https://github.com/sanguity/sanguity/blob/main/docs/anonymising-exports.md)
