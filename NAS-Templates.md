Sanguity has install templates for TrueNAS, Unraid and CasaOS (also ZimaOS) in the repository's [`deploy/`](https://github.com/sanguity/sanguity/tree/main/deploy) folder. Each runs the published image, `ghcr.io/sanguity/sanguity`, with the same folders and ports as the Docker Compose install ([[Installation]]).

> **None of them is in its app catalog yet.** Until they are, install them by hand, as below. Each runs the 0.3.7 image (Unraid's follows `latest`).

> **Sanguity is in beta.** Keep your original exports: Sanguity shouldn't be your only copy of your records.

## What every template gives you

- The web app on port **8730** and the phone uploads on port **8731**.
- Folders for the data, the backups, the watch and scale data, and (optional, read-only) record exports and configuration files.
- **A separate folder for the encryption key**, apart from the data and its backups.
- Your time zone, and the user and group the app runs as. The user can't be root: setup refuses `PUID` 0.
- Tight limits on every container: all Linux capabilities dropped, none gained back, and the web container given only the data folder's `web/` folder, read-only.
- Built-in HTTPS on the app's port 8443, not published until you turn it on (see [[HTTPS and Remote Access]]).

Every other setting is changed in the app, under **Settings → Install**.

## Keep the key apart, and back it up

The encryption key is what makes your records readable. Each template keeps it in its own folder so that a backup of the data doesn't carry the key along:

| Template | Key folder (default) |
|---|---|
| TrueNAS | The **Encryption Key** storage (its own dataset) |
| Unraid | `/mnt/user/appdata/sanguity-key` (not inside `appdata/sanguity`) |
| CasaOS | `/DATA/AppData/sanguity/key` |

To keep it safe, copy the key file somewhere other than the data and the backups (a password manager, a USB stick in a drawer). Without it the data and every backup are unreadable, and nobody can recover them. With it, a stolen backup is readable, so keep the two apart.

Sanguity writes its backups to the backups folder on the schedule set under **Settings → Install → Backups**. Copy that folder off the NAS too.

## TrueNAS

**What the app gives you** (once it's in the catalog): the four services of the compose install (`setup`, `app`, `web`, `receiver`), for TrueNAS 24.10 and later, all running as the chosen user (568, `apps`, by default), with an install form for the time zone, user and group, the ports, and six storage locations, each an ixVolume or a host path:

| Storage | Mounted at | Note |
|---|---|---|
| Data | `/data` | The database and each profile's files |
| Encryption Key | `/run/secrets/sanguity` | Apart from the data. Keep a copy elsewhere |
| Backups | `/backups` | Copy them off this machine too |
| Watch Data | `/watch` | Watch and scale data from phones |
| Record Exports | `/srv/records` | Read-only; for `sources.json`; can stay empty |
| Config | `/config` | Read-only; `sources.json`, `settings.json`, `corrections.json`; can stay empty |

**To install it today:** the app in `deploy/truenas/` is for the catalog. Until it's there, install `compose.release.yaml` as a custom app:

1. In TrueNAS, go to **Apps → Discover → ⋮ → Install via YAML**.
2. Paste the release's compose file, [`compose.release.yaml`](https://github.com/sanguity/sanguity/releases/latest/download/compose.release.yaml) (it names that release's version).
3. Replace each `${...}` with its value, or with the default after `:-`, and use absolute host paths. Point the key folder (`AUTH_DIR`) at a dataset outside the data's. Keep the version in the image line (for example `ghcr.io/sanguity/sanguity:0.3.7`; the downloaded file already names its own) rather than `latest`, so you choose when to upgrade (see [[Updating]]).
4. After installing, the setup code is in the logs of the app container (**Apps → Sanguity → Workloads → app → logs**).

**Memory (catalog app):** an import reads its upload in memory. The app's `/tmp` is half its memory limit (1 GiB of the 2 GiB default). To import an upload larger than that (an Apple Health export unpacks to several times its zip), raise **Memory** under Resources.

## Unraid

**What it gives you:** one container running the image's default command, which starts setup, then the app, the web server and the phone receiver together. Its root filesystem is read-only and it restarts unless stopped. It drops every capability and can't gain one, adding back only what its root start-up needs (`--cap-drop ALL`, `--cap-add CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `SETUID`, `SETGID` and `KILL`, `--security-opt no-new-privileges`); these are the template's **ExtraParams**.

| Setting | Container | Default on the server |
|---|---|---|
| Web UI port | 8080 | 8730 |
| Watch receiver port | 8081 | 8731 |
| Watch receiver port, for the upload address | `RECEIVER_PORT` | 8731 (the same number again: change both together) |
| Data | `/data` | `/mnt/user/appdata/sanguity/data` |
| Encryption key | `/run/secrets/sanguity` | `/mnt/user/appdata/sanguity-key` |
| Backups | `/backups` | `/mnt/user/appdata/sanguity/backups` |
| Watch data | `/watch` | `/mnt/user/appdata/sanguity/watch` |
| Record exports (advanced, read-only) | `/srv/records` | `/mnt/user/appdata/sanguity/records` |
| Config files (advanced, read-only) | `/config` | `/mnt/user/appdata/sanguity/config` |
| Time zone | `TZ` | `UTC` |
| PUID / PGID (advanced) | | 99 / 100 |

**To install it today:**

1. Copy [`sanguity.xml`](https://github.com/sanguity/sanguity/blob/main/deploy/unraid/sanguity.xml) to `/boot/config/plugins/dockerMan/templates-user/my-Sanguity.xml` on the server.
2. Go to **Docker → Add Container**, pick **Sanguity** under Template, check the paths and click **Apply**.
3. The setup code is in the container's log, and in `data/setup-code.txt`.

The template uses the `latest` image, so it follows releases.

**An existing Unraid container keeps its own ExtraParams.** Updating the container doesn't rewrite them, so the template's capability and `no-new-privileges` flags above reach only new installs. To have them on an existing one, copy the template's ExtraParams into the container's settings (its **Extra Parameters**). `PUID` can't be 0 here either; the default is 99 (`nobody`) and `PGID` 100 (`users`).

**Commands** from the README run with `docker exec` as the app's user, for example:

```sh
docker exec -u 99:100 Sanguity python3 -m server.manage list
```

A rebuild of `sources.json` data runs as root: `docker exec Sanguity python3 -I /app/docker/setup.py rebuild`.

If you back up `appdata/sanguity` (for example with the Appdata Backup plugin), the key isn't in it, because it has its own `sanguity-key` folder. Keep a copy of the key somewhere else.

## CasaOS and ZimaOS

**What it gives you:** the four services of the compose install, on the published image. CasaOS fills in the app's ID, user, group and time zone, and opens the web app at port 8730.

| Folder on the device | Mounted at |
|---|---|
| `/DATA/AppData/sanguity/data` | `/data` |
| `/DATA/AppData/sanguity/key` | `/run/secrets/sanguity` (the encryption key, apart from the data) |
| `/DATA/AppData/sanguity/backups` | `/backups` (copy them off the device too) |
| `/DATA/AppData/sanguity/watch` | `/watch` |
| `/DATA/AppData/sanguity/records` | `/srv/records`, read-only |
| `/DATA/AppData/sanguity/config` | `/config`, read-only (`sources.json`, `settings.json`, `corrections.json`) |

**To install it today:**

1. In CasaOS, go to **App Store → Custom Install → Import**.
2. Paste [`deploy/casaos/Sanguity/docker-compose.yml`](https://github.com/sanguity/sanguity/blob/main/deploy/casaos/Sanguity/docker-compose.yml) and install.
3. The setup code is in the logs of `sanguity-app`, and in `/DATA/AppData/sanguity/data/setup-code.txt`.

The CasaOS file names a fixed version (`0.3.7` today). To update, see [[Updating]].

## After installing

Open the Web UI, enter the setup code and create the first account (see [[Installation]]). Then:

- Set a backup schedule under **Settings → Install → Backups**, and copy the key file somewhere safe.
- To use passkeys or install Sanguity as a phone app, put it behind HTTPS: [[HTTPS and Remote Access]].

**More detail:** [deploy/README.md](https://github.com/sanguity/sanguity/blob/main/deploy/README.md), [deploy/truenas/README.md](https://github.com/sanguity/sanguity/blob/main/deploy/truenas/README.md), [deploy/unraid/README.md](https://github.com/sanguity/sanguity/blob/main/deploy/unraid/README.md), [deploy/casaos/README.md](https://github.com/sanguity/sanguity/blob/main/deploy/casaos/README.md), [Encryption at rest](https://github.com/sanguity/sanguity/blob/main/README.md#encryption-at-rest)
