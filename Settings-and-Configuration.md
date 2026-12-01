Sanguity is configured the way Sonarr and Radarr are: **every server setting is changed in the app**, under
**Settings → Install** (admins only), and kept in the data folder. `.env` holds only what the container itself needs.

## Three kinds of settings

| Whose | Where | Who changes them |
|---|---|---|
| Yours | **Settings → You**: Sign-in and security, This device, Notifications, Display (theme, units, date format, time zone) | each person, for themself |
| A profile's | the profile's own page (first in the profile menu): About, **Dashboard and labs** (key-lab tiles, tabs, Labs views, nicknames, reference ranges) | the profile's owners and editors |
| The server's | **Settings → Install** | admins |

**Find in Settings** searches every group.

## The server's settings

Every server setting is saved in the app and kept in the data folder: in the database, and in
`server-settings.json` for those that need a restart. That's the public addresses, the phone upload address, sign-in
lengths and idle sign-out, password and sign-in limits, the Secure sign-in cookie, how long the activity log keeps
entries, connected sources, upload and Health Link limits, trusted proxies, the URL base, built-in HTTPS, the log
level, the outbound proxy, the phone receiver's time zone and days, and how long it waits for other servers. Each
one's value is the one saved in the app, else its default.

Where to find them under **Settings → Install**:

| Group | What's there |
|---|---|
| **General** | This server (its name, **Check for new versions**, defaults for new people), Host (public addresses, trusted proxies, URL base, built-in HTTPS), Phone receiver, Notifications, Uploads and Health Links, Text recognition, Demo profile |
| **Accounts and sign-in** | People (accounts), Sign-in rules, Sign-in provider (OIDC) |
| **Backups** | Back up and restore, Folder and key (see [[Backups and Restore]]) |
| **Logs and activity** | Logging (how long activity is kept, the log level, where the logs are read), Install activity |
| **Connected sources (experimental)** | Off by default. On or off, Set up a source, Sync defaults, Provider directory |
| **Outside connections** | Every host the install may contact, with a switch for each kind (see [[Privacy and Data]]) |
| **About** | This server's version, how it's deployed, its folders and its limits |

Every change asks the admin to confirm it's them (the password, a code or a passkey, unless they did within the last
few minutes), and goes in the install's activity log with who made it and its old and new value.

## What `.env` still holds

`.env` (and the TrueNAS, Unraid and CasaOS templates' variables) holds only what the container itself needs:

- the user and group IDs (`PUID`, `PGID`);
- the folders (`RECORDS_DIR`, `DATA_DIR`, `BACKUP_DIR`, `WATCH_DIR`, and on a release install `AUTH_DIR` and
  `CONFIG_DIR`);
- the published ports (`WEB_PORT`, `RECEIVER_PORT`, and for a release's built-in HTTPS `HTTPS_PUBLISHED_PORT`);
- the containers' clock (`TZ`);
- for a release, the image's tag (`SANGUITY_VERSION`).

Every value has a default, so `.env` is optional. `.env.example` describes each line.

**Kept in the environment on purpose (optional).** The sign-in provider's fields (`OIDC_ISSUER`, `OIDC_CLIENT_ID`,
`OIDC_CLIENT_SECRET`, `OIDC_SCOPES`, `OIDC_BUTTON`, `OIDC_ACR`, `OIDC_ONLY`), the notification token (`NOTIFY_TOKEN`)
and the outbound proxy's password (`OUTBOUND_PROXY_PASSWORD`) may be kept in the environment, for example by an
install that manages its identity provider as code. While one is set it wins, and the app shows its row locked,
**Managed by the environment**. Each may instead be `NAME_FILE`, the path of a file holding it (a Docker secret).
Take it out and the app's own value is used again.

**Upgrading from a version that read settings from `.env`:** on the first start of the new version, each setting
still set in the environment is copied into the app once. Install activity says which. From then on a change to it
in `.env` is ignored, with a warning in the app's log naming it; take those lines out at your leisure. The TrueNAS
and Unraid templates keep their Public Origins and Secure Cookie fields for now, marked legacy: clear them after the
upgrade.

## Settings that need a restart

Some settings are read only as the server starts (the upload and Health Link limits, connected sources' sync
limits, the password checks at once, the trusted proxies, the phone receiver's time zone and days, how long what a
restore replaced is kept, the URL base, built-in HTTPS, the log level and the outbound proxy). Each such row says
**Applies after a restart**.

To change one:

1. Change it on its page under Settings → Install and save.
2. Sanguity asks whether to **Restart now** or **Later**.
3. If you choose Later, a bar over Install says which changes are waiting, with **Restart now**.

Restarting stops the app, and Docker's restart policy (`unless-stopped`, in every template) starts it again. A new
value never leaves the server unable to start: it's kept once the server has been up and serving for 30 seconds. If
the server stops before that, or isn't healthy within 3 minutes, the next start goes back to the last values that
worked, and the bar over Install says why.

## The command line: `server.manage config`

If a value saved in the app locks everyone out (public addresses that leave out the one people open it at, a sign-in
that ends at once), there are two ways back in without the page.

**1. The `config` commands:**

| Command | What it does |
|---|---|
| `docker compose exec app python -m server.manage config show` | Each setting's value, and whether it was saved in the app or it's the default |
| `docker compose exec app python -m server.manage config reset SETTING` | Takes away the value saved in the app for one (its variable, like `PUBLIC_ORIGINS`, or a key like `sync.staleDays`); the running app uses the default within seconds |
| `docker compose exec app python -m server.manage config reset --all` | The same for every one |
| `docker compose exec app python -m server.manage config set SETTING VALUE` | Saves a value for one, checked as the page checks it (one that needs a restart: at the next start) |

For a setting that needs a restart, `config reset` puts the default back for the next start; then run
`docker compose restart app`.

**2. Start without the saved values.** Add `SANGUITY_SAVED_SETTINGS=off` to `.env` (TrueNAS: Additional Environment
Variables; Unraid: add the variable) and start the app. Every value saved in the app is left out, each setting at its
default. Sign in, put the setting right in the app, then take the line out and run `docker compose up -d`.

## Other files

- **`settings.json`** (see `settings.example.json`) only gives a new profile linked to the build its first dashboard
  settings. A rebuild never changes settings made in the app.
- **`sources.json`** describes the exports in `RECORDS_DIR` for the setup build (see `sources.example.json`).
- **`corrections.json`** is no longer needed: corrections are made in the app.

On a release install these files go in `./config` (`CONFIG_DIR`); on a checkout install, next to `compose.yaml`.

---

More detail: [README: The server's settings](https://github.com/sanguity/sanguity/blob/main/README.md#the-servers-settings),
[Install (Docker)](https://github.com/sanguity/sanguity/blob/main/README.md#install-docker)
