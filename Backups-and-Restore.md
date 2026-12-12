Health records are worth more than uptime: keep copies off this machine. Sanguity is a beta, so also keep your
original exports; Sanguity shouldn't be your only copy.

The commands on this page are run in the folder that holds your compose file. If it isn't named `compose.yaml`
(for example you kept the release's as `compose.release.yaml`), add `-f` and its name after `docker compose`.

## What to back up

| What | Where | How |
|---|---|---|
| Accounts, profiles, records as loaded, the server's settings, and the phone and watch data | `DATA_DIR` (default `./data`) and `WATCH_DIR` (default `./watch-data`) | a Sanguity backup (below) |
| Your original exports | `RECORDS_DIR` | copy them; Sanguity only reads them |
| Secrets and configuration | `auth/`, `.env`, `sources.json`, `corrections.json` (the app's own settings are in the backup) | copy them yourself |

A backup does **not** hold your original exports, the encryption key, or `.env` and `sources.json`. On a release
install the key folder is `./auth` (`AUTH_DIR`) and `sources.json` is in `./config` (`CONFIG_DIR`).

## Making a backup

**In the app** (admins): **Settings → Install → Backups**.

- **Back up now** makes one in the background. The update notice (see [[Updating]]) has the same button, with when the last backup was taken.
- **Schedule**: off, daily or weekly. The app makes one when the newest is a day or a week old, and keeps the
  newest N, deleting older `sanguity-backup-*.tar.gz` files from the folder and nothing else.
- The page shows when the newest backup was made, its size and the folder it went to, and warns when it's late
  (also beside **Backups** in the sidebar and beside **Settings** in your menu).

**From the command line:**

```sh
docker compose exec app python -m server.manage backup
```

This writes one checked archive to `BACKUP_DIR`. It is safe while the app runs and phones upload. Add `--keep 14`
to keep only the newest 14.

**The phone and watch data** is in every backup: for each profile, the receiver's database (`watch.db`, still encrypted) and every upload it archived (`raw/`). Its summaries and `keys/` aren't copied: they're made again. **Settings → Install → Backups** says what the next backup takes, and when the receiver last saved.

**From cron on the host** (on TrueNAS: **System > Advanced > Cron Jobs**). Settings → Install → Backups shows these
backups too, and warns when the newest is over a week old:

```sh
0 3 * * * cd /path/to/sanguity && docker compose exec -T app python -m server.manage backup --keep 14
```

**ZFS snapshots** of these folders are fine too: SQLite recovers from a snapshot as from a power cut. The archive is
still worth having, since it can be checked and copied anywhere.

## Where backups go

To `BACKUP_DIR`, `./backups` by default (set in `.env`). Copy that folder off this machine too. **Settings → Install →
Backups → Folder and key** says where this server keeps its backups and its key.

A backup can't be rewritten: anything deleted later (cycle records included) stays in the backups made before, until
those backups are deleted.

## The encryption key

Sanguity encrypts the records, documents, uploaded files, sensitive settings and the phone and watch data it keeps with the key in `auth/data_key` (account and profile names aren't covered: see [[Privacy and Data]]), and **the key is never in a backup**.

- **Back up the key file on its own**, for example in a password manager or on a USB stick in a drawer. Without it
  the data and every backup are unreadable, nobody can recover them, and nobody can sign in.
- **Keep the key and the backups apart.** With the key, a stolen backup is as readable as one without encryption.
- **Restoring on another machine** needs the `auth/data_key` the backup was made with: put it in place first.

See [[Privacy and Data]] for what the key covers, and the README for rotating it.

## Checking a backup

**In the app:** **Settings → Install → Backups → Check a backup**. It restores a backup into a temporary folder
beside it, compares it with what its manifest says it holds (every file's checksum, the database's row counts, that
this install's key opens it, that every journal photo, uploaded file and document the database names is in it),
says whether it's good, and deletes the copy. The live data isn't touched.

**From the command line** (in the app container, like the other `server.manage` commands; `/backups` is the backups
folder there):

- `python -m server.manage verify FILE` checks a backup is complete and undamaged.
- `python -m server.manage check FILE` restores it into a temporary folder, as Check a backup does.

For example:

```sh
docker compose exec app python -m server.manage verify /backups/sanguity-backup-YYYYMMDD-HHMMSS.tar.gz
```

A backup made where the key file couldn't be read (a cron job without it) is written without its sealed row counts;
it says so, and Check a backup reports it.

## Restoring

Restoring replaces the live records, so it's done on the server with the app stopped, never from the page. This is a
beta: before you start, take a backup of what's there now (`docker compose exec app python -m server.manage backup`)
and make sure you have a copy of the key file.

```sh
docker compose stop app web receiver
docker compose run --rm --no-deps app python -m server.manage restore /backups/sanguity-backup-YYYYMMDD-HHMMSS.tar.gz
docker compose up -d
```

A restore checks the backup opens with the key before replacing anything. The image starts as root; a `server.manage` command run as root becomes the data folder's owner (`PUID:PGID`) first, and says so, so what it writes is the app's to open.

On the all-in-one container (Unraid), stop it, run the restore in a container of its own with the same folders, and start it again (Unraid's default folders; the backup must be readable by the app's user, as its own backups are):

```sh
docker stop Sanguity
docker run --rm -it -v /mnt/user/appdata/sanguity/data:/data -v /mnt/user/appdata/sanguity-key:/run/secrets/sanguity \
  -v /mnt/user/appdata/sanguity/backups:/backups -v /mnt/user/appdata/sanguity/watch:/watch ghcr.io/sanguity/sanguity \
  python3 -m server.manage restore /backups/sanguity-backup-YYYYMMDD-HHMMSS.tar.gz
docker start Sanguity
```

**What a restore brings back: records only.** Who may get in stays as it is now:

- Accounts and their passwords, passkeys and two-factor sign-in, who may see each profile, share links, calendar
  feeds and phone upload secrets all stay as they are now. A link revoked, a member
  removed or a password changed after the backup was made stays so.
- Each profile's cycle tracking stays as it is now, on or off.
- The server's own settings saved in the app stay as they are now too: those on **Settings → Install → General**, any other install-wide setting, the backup schedule and how many backups it keeps, those that need a restart (`server-settings.json`) and built-in HTTPS's certificate and key.
- Everyone is signed out.
- A profile deleted since comes back with nobody given access to it: an admin gives it an owner under **Settings →
  Install → Accounts and sign-in** (Profiles without an owner). A profile made since isn't in the backup. The restore
  names both.
- A backup from an older version is upgraded when the app starts.

**On a new machine** (no database to replace, or one that can't be read, or one of another install), everything comes from the backup as it was then, the server's settings included, and the restore says so. Check the accounts and each profile's sharing before you share the address again. On a new machine, start the container once before the restore (its setup makes the folders and hands them to `PUID:PGID`), then stop it: with a data folder that's root's or not there yet, the restore runs as root, says so, and leaves files the app can't open.

**What a restore replaced** is moved to `DATA_DIR/before-restore-<time>/`. It may hold profiles deleted since, so the
app deletes it 30 days after the restore; **Settings → Install → Backups** lists it, with **Delete now**. No backup
includes it.

**The phone and watch data** in a backup goes to `WATCH_DIR/keys/restore/`, and the receiver puts it back when it starts, moving what it had to `WATCH_DIR/before-restore-<time>/`, which it deletes 30 days later. If the receiver was left running:

```sh
docker compose restart receiver
```

## Before an upgrade

Always back up first:

```sh
docker compose exec app python -m server.manage backup
```

Going back to an older version isn't supported: restore the backup you took before upgrading instead. The steps for
upgrading are on [[Updating]]. Read the
**Upgrade notes** in [CHANGELOG.md](https://github.com/sanguity/sanguity/blob/main/CHANGELOG.md) for every release since
yours first.

---

More detail: [README: Backup and restore](https://github.com/sanguity/sanguity/blob/main/README.md#backup-and-restore),
[Encryption at rest](https://github.com/sanguity/sanguity/blob/main/README.md#encryption-at-rest),
[Updating](https://github.com/sanguity/sanguity/blob/main/README.md#updating)
