To update Sanguity, take a backup, read what changed, then start the new version. The app upgrades its own database as it starts.

> **Sanguity is in beta: take a backup before every upgrade.** Things may change between versions, and going back to an older version isn't supported. If an upgrade goes wrong, you restore the backup you took before it.

## Before you update

1. **Take a backup.** In the app: **Settings → Install → Backups → Back up now**. Or on the server:

   ```sh
   docker compose exec app python -m server.manage backup
   ```

2. **Copy the backup and the key off the machine.** The backup is in `BACKUP_DIR` (default `./backups`). It can't be read without the encryption key (`auth/data_key`), and the key is never in a backup: keep a copy of it on its own.
3. **Read the Upgrade notes** in [`CHANGELOG.md`](https://github.com/sanguity/sanguity/blob/main/CHANGELOG.md) for every release between yours and the new one.

To see which version you run, open **Settings → Install → About**. To have the app tell you when a new one is out, turn on **Check for new versions** under **Settings → Install → General → This server** (off by default; it then asks api.github.com once a day, sending nothing about your server).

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
- `SANGUITY_VERSION` in `.env` picks another, for example `SANGUITY_VERSION=0.2.1`. While it's set, it wins over the compose file's own version, so to upgrade, change it there and run `docker compose pull && docker compose up -d`.
- The image is `ghcr.io/sanguity/sanguity`. Each release is tagged with its full version (`0.2.1`) and, unless it's a pre-release, with its minor version (`0.2`) and `latest`.

## To update a checkout install

Run the update command at least once a month, and soon after a security fix is announced (watch the repository's releases):

```sh
git pull && docker compose pull --ignore-buildable && docker compose build --pull && docker compose up -d
```

Besides the code, it pulls the newest nginx image and rebuilds the app on the newest Python base image, so the operating system and Python get their security patches. `docker compose up -d --build` alone keeps the images of the day you installed. It needs Docker Compose 2.15 or later (`docker compose version`).

To follow releases rather than `main`, check out a tag, for example `git fetch --tags && git checkout v0.2.1`.

## To update a NAS template

Take a backup first (**Settings → Install → Backups → Back up now**), then:

- **Unraid:** the template uses the `latest` image, so it follows releases.
- **CasaOS:** the file names a fixed version (`ghcr.io/sanguity/sanguity:0.2.1`). Change the version in every service's `image:` to the new one and redeploy.
- **TrueNAS (installed via YAML):** the image is whatever you put in place of `${SANGUITY_VERSION:-latest}` (in the `x-image:` line at the top, which every service uses). If you gave a version, change it there to the new one. If you kept `latest`, have TrueNAS pull the image again.

See [[NAS Templates]].

## What the upgrade does

- **The database is upgraded as the app starts.** Every schema step not yet applied runs in order, each in a transaction. There is no separate migrate command.
- **Other changes to stored data** a release makes happen the same way, on its first start.
- **Settings once read from `.env`** (or a template's variables) are copied into the app once, on the first start of a version that keeps them in the app. **Install activity** says which. After that, a change to one in `.env` is ignored, with a warning in the app's log naming it; take those lines out at your leisure.
- **Going back isn't supported.** To return to an older version, restore the backup you took before upgrading.

## To move a checkout install onto a release

This keeps the data, the key and the settings:

1. Back up: `docker compose exec app python -m server.manage backup`.
2. Stop it: `docker compose down`.
3. In the checkout folder, move your configuration into `./config`:
   `mkdir -p config && for f in sources.json settings.json corrections.json; do [ -f "$f" ] && mv "$f" config/; done`.
   `auth/`, `data/`, `backups/`, `watch-data/` and `records/` stay where they are (or wherever `.env` points).
4. Download the release's compose file into the same folder and start it:
   `curl -fsSL -O https://github.com/sanguity/sanguity/releases/latest/download/compose.release.yaml`, then
   `docker compose -f compose.release.yaml up -d`. `.env` is read as before, and the new containers replace the old ones.

Documents kept in an older install's `www/files*/` (sources.json `"files"`) are only served by a checkout install; stay on `compose.yaml` until they're imported.

## Upgrading from a version without accounts

- The old single login (`auth/htpasswd`) no longer works. After updating, `docker compose logs app` shows a setup code; the account you create with it owns your existing records.
- The default ports changed from 8080 and 8081 to **8730** (web) and **8731** (phone uploads). To keep the old ones, add `WEB_PORT=8080` and `RECEIVER_PORT=8081` to `.env`. Otherwise update your bookmarks, your reverse proxy and the upload address in the phone app, or watch data quietly stops arriving.

**More detail:** [Updating](https://github.com/sanguity/sanguity/blob/main/README.md#updating), [Upgrading to a release](https://github.com/sanguity/sanguity/blob/main/README.md#upgrading-to-a-release), [The server's settings](https://github.com/sanguity/sanguity/blob/main/README.md#the-servers-settings), [Backup and restore](https://github.com/sanguity/sanguity/blob/main/README.md#backup-and-restore), [CHANGELOG.md](https://github.com/sanguity/sanguity/blob/main/CHANGELOG.md)
