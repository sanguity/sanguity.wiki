To update Sanguity, take a backup, read what changed, then start the new version. The app upgrades its own database as it starts.

> **Sanguity is in beta: take a backup before every upgrade.** Things may change between versions, and going back to an older version isn't supported. If an upgrade goes wrong, you restore the backup you took before it.

## Before you update

1. **Take a backup.** In the app: **Settings → Install → Backups → Back up now**. Or on the server:

   ```sh
   docker compose exec app python -m server.manage backup
   ```

2. **Copy the backup and the key off the machine.** The backup is in `BACKUP_DIR` (default `./backups`). It can't be read without the encryption key (`auth/data_key`), and the key is never in a backup: keep a copy of it on its own.
3. **Read the Upgrade notes** in [`CHANGELOG.md`](https://github.com/sanguity/sanguity/blob/main/CHANGELOG.md) for every release between yours and the new one.

To see which version you run, open your menu: it shows the version the server runs (everyone signed in sees it), and `docker compose exec app python -m server.manage version` prints the same. **Settings → Install → About** says how the server is deployed and which version the image itself carries.

### The update notice in the app

To have the app tell you when a new release is out, an admin turns on **Check for new versions** under **Settings → Install → General → This server** (off by default; it then asks api.github.com once a day, sending nothing about your server). With it on, a newer release comes with:

- its **Upgrade notes**, shown as plain text (the notes of any release between yours and it are on the releases page);
- **Back up now**, the same backup as under Settings → Install → Backups, with when the last one was taken;
- how to update the way this server runs, or all the ways where it can't tell.

After an update, an admin's next page says **Updated to** the new version once, with a link to its notes, until an admin dismisses it. That needs no check, so it shows with the check off too. A fresh install says nothing.

## To update a release install

Back up, then pick the new version and start it:

```sh
docker compose exec app python -m server.manage backup
curl -fsSL -o compose.yaml https://github.com/sanguity/sanguity/releases/latest/download/compose.release.yaml   # or set SANGUITY_VERSION in .env
docker compose pull && docker compose up -d
```

Each release image is built on the Python and Alpine images of its day, so upgrading also brings their security patches.

### Choosing the version: SANGUITY_VERSION and image tags

- The compose file you download from a release starts that release's version.
- `SANGUITY_VERSION` in `.env` picks another, for example `SANGUITY_VERSION=0.3.7`. While it's set, it wins over the compose file's own version, so to upgrade, change it there and run `docker compose pull && docker compose up -d`.
- The image is `ghcr.io/sanguity/sanguity`. Each release is tagged with its full version (`0.3.7`) and, unless it's a pre-release, with its minor version (`0.3`) and `latest`.

## To update a checkout install

Run the update command at least once a month, and soon after a security fix is announced (watch the repository's releases):

```sh
git pull && docker compose pull --ignore-buildable && docker compose build --pull && docker compose up -d
```

Besides the code, it pulls the newest nginx image and rebuilds the app on the newest Python base image, so the operating system and Python get their security patches. `docker compose up -d --build` alone keeps the images of the day you installed. It needs Docker Compose 2.15 or later (`docker compose version`).

To follow a fixed release rather than `main`, check out a tag, for example `git fetch --tags && git checkout v0.3.7`. `main` is the latest release; `dev` is the next one, unreleased.

## To update a NAS template

Take a backup first (**Settings → Install → Backups → Back up now**), then:

- **Unraid:** back up, then on Unraid's Docker tab choose **Check for Updates**, then apply the update beside Sanguity. The template uses the `latest` image, so it follows releases. An update keeps the container's own ExtraParams, so the template's newer safety flags reach only new installs (see [[NAS Templates]]).
- **CasaOS:** in CasaOS, Sanguity's menu on the dashboard, then **Check then update**. The file names a fixed version (`ghcr.io/sanguity/sanguity:0.3.7`); if you installed it by hand, change the version in every service's `image:` to the new one and redeploy.
- **TrueNAS (installed via YAML):** the image is whatever you put in place of `${SANGUITY_VERSION:-0.3.7}` (in the `x-image:` line at the top, which every service uses; the downloaded file names its own version). Change it there to the new one, or, if you put `latest`, have TrueNAS pull the image again. The TrueNAS app from the catalog, once it's there: **Apps**, Sanguity, then **Update**.
- **The all-in-one container, run by itself:** pull the new image (`docker pull ghcr.io/sanguity/sanguity:latest`, or the version you pin), then remove the container and run it again with the same `docker run` options.

See [[NAS Templates]].

## What the upgrade does

- **The database is upgraded as the app starts.** Every schema step not yet applied runs in order, each in a transaction. There is no separate migrate command.
- **Other changes to stored data** a release makes happen the same way, on its first start.
- **Settings once read from `.env`** (or a template's variables) are copied into the app once, on the first start of a version that keeps them in the app. **Install activity** says which. After that, a change to one in `.env` is ignored, with a warning in the app's log naming it; take those lines out at your leisure.
- **Going back isn't supported.** To return to an older version, restore the backup you took before upgrading. From 0.3.0 on, a version that finds a database written by a newer one stops without writing anything, and says so; 0.2.x doesn't check.

## If you're upgrading from 0.2.1 or 0.3.0 to 0.3.7

There were no 0.3.1 to 0.3.6 releases: 0.3.7 is the next release after 0.3.0. Read the **Upgrade notes** in the changelog's [0.3.0](https://github.com/sanguity/sanguity/blob/main/CHANGELOG.md) and 0.3.7 sections. The ones that matter most:

- **Take a backup first, and keep it.** Going back to 0.2.x after upgrading means restoring it.
- **The first start can take a few minutes** from 0.2.x with large Apple Health exports.
- **Make your emergency card's lock-screen image again** if you put the QR code on it: one made before 0.3.0 still holds the whole card's QR code (**Emergency card → Lock-screen image → Download image**).
- **A compose file from 0.3.0 or earlier keeps working.** To give its web container only what it needs, change its data mount from `- ${DATA_DIR:-./data}:/data:ro` to `- ${DATA_DIR:-./data}/web:/data/web:ro`, and add `cap_drop: [ALL]` and `security_opt: ["no-new-privileges:true"]` to each service, with `cap_add: [CHOWN, DAC_OVERRIDE, FOWNER]` on setup (as the release's `compose.release.yaml` does).
- **`PUID` 0 (root) is refused** by setup. Set `PUID` and `PGID` to a user and `chown -R` the data, backups, watch and auth folders to it.
- **Unraid keeps your container's ExtraParams**, so the new safety flags reach only new installs; copy the template's ExtraParams into the container's settings to have them.
- **If the sign-in provider or the outbound proxy moved to another origin**, the environment's `OIDC_CLIENT_SECRET` or `OUTBOUND_PROXY_PASSWORD` isn't sent to the new one (and a client secret saved in the app is removed) until you run `docker compose exec app python -m server.manage secrets-rebind`.
- **A `server-settings.json` the app can't read** (damaged, or owned by another user after a `PUID` change) now stops the server at start-up, with the reason in its log: see [[Settings and Configuration]].
- **Passwords:** the shortest is now 12 characters (8 with two-factor sign-in on). Passwords already set keep working.
- **Payments files:** a payee or memo that says only "premium" is now filed as medical spending, not a health insurance premium.
- **Connected sources** (portals and health plans) are hidden. An install that had them on keeps them.

## To move a checkout install onto a release

This keeps the data, the key and the settings:

1. Back up: `docker compose exec app python -m server.manage backup`.
2. Stop it: `docker compose down`.
3. In the checkout folder, move your configuration into `./config`:
   `mkdir -p config && for f in sources.json settings.json corrections.json; do [ -f "$f" ] && mv "$f" config/; done`.
   `auth/`, `data/`, `backups/`, `watch-data/` and `records/` stay where they are (or wherever `.env` points).
4. Download the release's compose file into the same folder and start it:
   `curl -fsSL -O https://github.com/sanguity/sanguity/releases/latest/download/compose.release.yaml`, then make it
   the folder's compose file, so every plain `docker compose` command after this (restore, updating) uses the
   release and not the checkout's build:
   `mv compose.yaml compose.checkout.yaml && mv compose.release.yaml compose.yaml`, and `docker compose up -d`.
   The old file is kept as `compose.checkout.yaml`. `.env` is read as before, and the new containers replace the old ones.

The folder is a release install's from here: update it as for a release, not with `git pull`. To keep a checkout too, use a separate folder.

Documents kept in an older install's `www/files*/` (sources.json `"files"`) are only served by a checkout install; stay on the checkout's `compose.yaml` (skip step 4) until they're imported.

## Upgrading from a version without accounts

- The old single login (`auth/htpasswd`) no longer works. After updating, `docker compose logs app` shows a setup code; the account you create with it owns your existing records.
- The default ports changed from 8080 and 8081 to **8730** (web) and **8731** (phone uploads). To keep the old ones, add `WEB_PORT=8080` and `RECEIVER_PORT=8081` to `.env`. Otherwise update your bookmarks, your reverse proxy and the upload address in the phone app, or watch data quietly stops arriving.

**More detail:** [Updating](https://github.com/sanguity/sanguity/blob/main/README.md#updating), [Upgrading to a release](https://github.com/sanguity/sanguity/blob/main/README.md#upgrading-to-a-release), [The server's settings](https://github.com/sanguity/sanguity/blob/main/README.md#the-servers-settings), [Backup and restore](https://github.com/sanguity/sanguity/blob/main/README.md#backup-and-restore), [CHANGELOG.md](https://github.com/sanguity/sanguity/blob/main/CHANGELOG.md)
