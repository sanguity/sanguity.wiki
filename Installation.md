Sanguity runs in Docker on a machine you control: a home server, a NAS or a Raspberry Pi. This page covers installing it with Docker Compose, from a release or from a git checkout, and running the image as a single container. For TrueNAS, Unraid and CasaOS, see [[NAS Templates]].

> **Sanguity is in beta.** Keep your original exports: Sanguity shouldn't be your only copy of your records.

## What you need

- **Docker with Compose 2.24 or later.** Check with `docker compose version`.
- **A 64-bit or 32-bit machine:** x86-64, 64-bit ARM (arm64) or 32-bit ARM (arm v7). The released image is built for all three.
- A Raspberry Pi 3, 4 or 5 works. On a 32-bit OS, installing from a git checkout compiles some packages the first time, which can take an hour or more (a Pi with 1 GB of memory may need swap). The released image needs no build.

## Choose how to install

| Way | For | How it updates |
|---|---|---|
| **From a release** (`compose.release.yaml`) | Most installs. Nothing to build, no git checkout. | You pick a newer version |
| **From a git checkout** (`compose.yaml`) | Following `dev` (the next release, unreleased) or trying a branch. `main` is the latest release | `git pull` and a rebuild |
| **The all-in-one image** | Hosts that run one container per app | You pull a newer image |
| **A NAS template** | TrueNAS, Unraid, CasaOS | See [[NAS Templates]] |

Both compose files use the same folders and ports. In both, every container drops all Linux capabilities and can't gain one. In a release install the web server (nginx) is given only the data folder's `web/` folder, read-only, and never the database or the profiles' files. Only setup, which runs as root, adds back the three it needs to hand files to `PUID:PGID`. `.env` holds only those (ports, folders, time zone, your user ID and, for a release, the version); every other setting is changed in the app, under **Settings → Install**.

## To install from a release

In an empty folder:

```sh
curl -fsSL -o compose.yaml https://github.com/sanguity/sanguity/releases/latest/download/compose.release.yaml
curl -fsSL -o .env https://raw.githubusercontent.com/sanguity/sanguity/main/.env.example   # optional: ports, folders, time zone, your user id
docker compose up -d
docker compose logs app         # shows the one-time setup code
```

The downloaded compose file starts the version it came from. To pin or change the version, set `SANGUITY_VERSION` in `.env` (see [[Updating]]).

**Pick a user that isn't root.** Set `PUID` and `PGID` in `.env` to the user that should own the data folders. Setup refuses `PUID=0` and says so in its log; if you had it, set `PUID` and `PGID` to a user and `chown -R` the data, backups, watch and auth folders to that user.

A release install keeps `sources.json`, `settings.json` and `corrections.json` in `./config` (`CONFIG_DIR`), and the encryption key in `./auth` (`AUTH_DIR`), apart from the data.

## To install from a git checkout

```sh
git clone https://github.com/sanguity/sanguity.git && cd sanguity
cp .env.example .env            # optional: ports (default 8730 web, 8731 phone uploads), folders, time zone, your user id
docker compose up -d --build
docker compose logs app         # shows the one-time setup code
```

The image is built on your machine and the code is mounted from the checkout. On x86-64 and 64-bit ARM the first build takes a minute or two.

## To run the all-in-one image

The published image, `ghcr.io/sanguity/sanguity`, runs everything (setup, the app, the web server and the phone receiver) in one container when started without a command. This is what the Unraid template does. The README gives no `docker run` line for it; the one below uses the same settings as the Unraid template, with example folders under `/srv`:

```sh
docker run -d --name sanguity --read-only --tmpfs /tmp --restart unless-stopped \
  -p 8730:8080 -p 8731:8081 \
  -e PUID=1000 -e PGID=1000 -e TZ=UTC -e RECEIVER_PORT=8731 \
  -v /srv/sanguity/data:/data \
  -v /srv/sanguity-key:/run/secrets/sanguity \
  -v /srv/sanguity/backups:/backups \
  -v /srv/sanguity/watch:/watch \
  --cap-drop ALL --cap-add CHOWN --cap-add DAC_OVERRIDE --cap-add FOWNER --cap-add SETUID --cap-add SETGID --cap-add KILL \
  --security-opt no-new-privileges \
  ghcr.io/sanguity/sanguity:0.3.7
```

- Don't use `--user`: the container starts as root to hand its files to `PUID:PGID`, then runs everything as that user. Setup refuses `PUID` 0 (root) and says so in its log; `PGID` 0 still works.
- The `--cap-drop` and `--cap-add` lines are the Unraid template's: every capability dropped except what that root start-up needs, and none can be gained back.
- It stops before writing anything when `/data` or `/run/secrets/sanguity` isn't a folder mounted from the machine, and says what to mount (`-v <folder>:/data`).
- Inside the container the web app listens on 8080 and the phone receiver on 8081. `RECEIVER_PORT` repeats the receiver's published port, so the app gives phones the right upload address: change both together.
- Keep the key folder (`/run/secrets/sanguity`) outside the data folder, so a copy of the data doesn't carry the key.
- Optional, read-only: `/srv/records` for record exports described in `sources.json`, and `/config` for `sources.json`, `settings.json` and `corrections.json`.
- Built-in HTTPS is the container's port 8443; publish it once a certificate is set (see [[HTTPS and Remote Access]]).

## To sign in the first time

1. Open `http://<this machine>:8730`.
2. Enter the setup code from `docker compose logs app` (all-in-one container: `docker logs sanguity`). It's also in `setup-code.txt` in the data folder. It works with or without its dashes.
3. Create the first account (a password of at least 12 characters) and say whose records you'll keep. This account is the admin.

A fresh install starts empty, and the **Getting started** guide opens to help you bring in your first records. To look around first, tick **Also add a demo profile** as you create the account (or, later, **Settings → Install → General → Demo profile**). It adds **Demo (fictional)**, a separate profile with two years of made-up records. **Remove demo** deletes it and nothing else.

To add accounts for other people, go to **Settings → Install → Accounts and sign-in**.

## Where your data is kept

| Folder (`.env` variable) | Default | What's in it |
|---|---|---|
| `DATA_DIR` | `./data` | The database and each profile's files, encrypted |
| `AUTH_DIR` (release) | `./auth` | The encryption key and the phone receiver's secret |
| `BACKUP_DIR` | `./backups` | Backups Sanguity makes |
| `WATCH_DIR` | `./watch-data` | Watch and scale data from phones |
| `RECORDS_DIR` | `./records` | Optional: your record exports, read-only |
| `CONFIG_DIR` (release) | `./config` | Optional: `sources.json`, `settings.json`, `corrections.json` |

A checkout install keeps its key in `./auth` and its configuration files next to `compose.yaml`.

**Back up the key file on its own** (a password manager, a USB stick in a drawer), away from the backups. Without it the data and every backup are unreadable, and nobody can recover them.

## Next

- To reach Sanguity from outside your home, use passkeys or install it as a phone app: [[HTTPS and Remote Access]].
- To move to a newer version: [[Updating]].
- To see which version this is, open your menu: it shows the version the server runs, with **Copy details for a bug report** (see [[Troubleshooting and FAQ]]).

**More detail:** [Install (Docker)](https://github.com/sanguity/sanguity/blob/main/README.md#install-docker), [The server's settings](https://github.com/sanguity/sanguity/blob/main/README.md#the-servers-settings), [Encryption at rest](https://github.com/sanguity/sanguity/blob/main/README.md#encryption-at-rest), [deploy/unraid/README.md](https://github.com/sanguity/sanguity/blob/main/deploy/unraid/README.md) (the all-in-one container), [Updating](https://github.com/sanguity/sanguity/blob/main/README.md#updating)
