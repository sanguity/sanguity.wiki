Sanguity is configured the way Sonarr and Radarr are: **every server setting is changed in the app**, under
**Settings → Install** (admins only), and kept in the data folder. `.env` holds only what the container itself needs.

## Three kinds of settings

| Whose | Where | Who changes them |
|---|---|---|
| Yours | **Settings → You**: Sign-in and security, This device, Notifications, Display (theme, units, date format, time zone). Your menu's **Settings** opens here | each person, for themself |
| A profile's | the profile's own page ("<name>'s profile", first in the profile menu): **About** (About this person, insurance cards, the emergency card, milestones, renaming or deleting it), **Dashboard and labs** (key-lab tiles, tabs, Labs views, nicknames, reference ranges) and **Sharing** | the profile's owners and editors; someone who can only view it sees them as they are |
| The server's | **Settings → Install** | admins |

Settings is one page with a sidebar in two parts, **You** and **Install** (only admins see Install, with the admins' notices over it), one group shown at a time. **Find in Settings** searches every group. The old Account and Admin pages' addresses (`account.html`, `admin.html` and their `#sections`), and Settings' old **This person** group (`settings.html#about`, `#dashboard`…), open their part of Settings or the profile's page.

## The server's settings

Every server setting is saved in the app and kept in the data folder: in the database, and in
`server-settings.json` for those that need a restart. That's the public addresses, the phone upload address, sign-in
lengths and idle sign-out, password and sign-in limits, the Secure sign-in cookie, how long the activity log keeps
entries, upload and Health Link limits, trusted proxies, the URL base, built-in HTTPS, the log
level, the outbound proxy, the phone receiver's time zone and days, and how long it waits for other servers. Each
one's value is the one saved in the app, else its default.

Where to find them under **Settings → Install**:

| Group | What's there |
|---|---|
| **General** | This server (its name, **Check for new versions**, defaults for new people), Host (public addresses, trusted proxies, URL base, built-in HTTPS), Phone receiver, Notifications, Uploads and Health Links, Text recognition, Demo profile |
| **Accounts and sign-in** | People (accounts), Sign-in rules, Sign-in provider (OIDC) |
| **Backups** | Back up and restore, Folder and key (see [[Backups and Restore]]) |
| **Logs and activity** | Logging (how long activity is kept, the log level, where the logs are read), Install activity |
| **Outside connections** | Every host the install may contact, with a switch for each kind (see [[Privacy and Data]]) |
| **About** | This server's version, how it's deployed, its folders and its limits |

**Connected sources** (experimental) have a group here only on an install where they're on. They're hidden by default, and only the command line turns them on (see [docs/connected-sources.md](https://github.com/sanguity/sanguity/blob/main/docs/connected-sources.md)).

Every change asks the admin to confirm it's them (the password, a code or a passkey, unless they did within the last
few minutes), and goes in the install's activity log with who made it and its old and new value.

**Checking for new versions** (General → This server) is off by default. With it on, the update notice offers **Back up now** and the release's Upgrade notes (see [[Updating]]).

## What `.env` still holds

`.env` (and the TrueNAS, Unraid and CasaOS templates' variables) holds only what the container itself needs:

- the user and group IDs (`PUID`, `PGID`);
- the folders (`RECORDS_DIR`, `DATA_DIR`, `BACKUP_DIR`, `WATCH_DIR`, and on a release install `AUTH_DIR` and
  `CONFIG_DIR`);
- the published ports (`WEB_PORT`, `RECEIVER_PORT`, and for a release's built-in HTTPS `HTTPS_PUBLISHED_PORT`);
- the containers' clock (`TZ`);
- for a release, the image's tag (`SANGUITY_VERSION`, which picks the image; **Settings → Install → About** shows the version the image itself carries).

Setup refuses `PUID=0` (root); pick a user and set `PUID` and `PGID` to it.

Every value has a default, so `.env` is optional. `.env.example` describes each line.

**Kept in the environment on purpose (optional).** The sign-in provider's fields (`OIDC_ISSUER`, `OIDC_CLIENT_ID`,
`OIDC_CLIENT_SECRET`, `OIDC_SCOPES`, `OIDC_BUTTON`, `OIDC_ACR`, `OIDC_ONLY`), the notification token (`NOTIFY_TOKEN`)
and the outbound proxy's password (`OUTBOUND_PROXY_PASSWORD`) may be kept in the environment, for example by an
install that manages its identity provider as code. While one is set it wins, and the app shows its row locked,
**Managed by the environment**. Each may instead be `NAME_FILE`, the path of a file holding it (a Docker secret).
Take it out and the app's own value is used again.

- **A sign-in file that can't be read never lets passwords back in.** `OIDC_ONLY_FILE` (or an `OIDC_ONLY` value it doesn't take, like a typo) keeps **Sign in with OIDC only** on; `OIDC_ISSUER_FILE` or `OIDC_CLIENT_ID_FILE` keeps the value last read from it (none read yet: signing in with the provider is off). An empty file counts as one that can't be read, and the app's log says which variable.
- **The environment's secrets go only where they were first sent.** The environment's client secret and proxy password go only to the issuer or proxy (its scheme, host and port) they were first sent to, so an admin who points the app elsewhere doesn't receive them. After moving the provider or the proxy on purpose, run `docker compose exec app python -m server.manage secrets-rebind`, which clears both; each goes to the one in force at its next use.

**Upgrading from a version that read settings from `.env`:** on the first start of the new version, each setting
still set in the environment is copied into the app once. Install activity says which. From then on a change to it
in `.env` is ignored, with a warning in the app's log naming it; take those lines out at your leisure. The TrueNAS
and Unraid templates keep their Public Origins and Secure Cookie fields for now, marked legacy: clear them after the
upgrade.

## Settings that need a restart

Some settings are read only as the server starts (the upload and Health Link limits, the password checks at once, the trusted proxies, the phone receiver's time zone and days, how long what a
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
| `docker compose exec app python -m server.manage config reset SETTING` | Takes away the value saved in the app for one (its variable, like `PUBLIC_ORIGINS`, or a key like `security.sessionDays`); the running app uses the default within seconds |
| `docker compose exec app python -m server.manage config reset --all` | The same for every one |
| `docker compose exec app python -m server.manage config set SETTING VALUE` | Saves a value for one, checked as the page checks it (one that needs a restart: at the next start) |

For a setting that needs a restart, `config reset` puts the default back for the next start; then run
`docker compose restart app`.

## When a settings file can't be read

Settings that can't be read never quietly fall back to the defaults.

- **`server-settings.json` can't be read** (damaged, or not readable by the app's user, for example after a `PUID` change). A running server keeps the values it has and refuses changes and **Restart now** until it can. A server starting without a good copy **refuses to start** and says why in its log, rather than drop the outbound proxy or raise the upload limits.
- **To fix it:** give the file back to the app's user (`chown PUID:PGID` on `DATA_DIR/server-settings.json`) or restore it from a backup; or start with the defaults by moving it aside, or with `docker compose run --rm app python -m server.manage config reset --all` (which also resets the settings saved in the app). Where there's no `docker compose` (TrueNAS, Unraid, CasaOS), move the file aside; on Unraid you can run `docker exec -u 99:100 Sanguity python3 -m server.manage config reset --all` with the container started.
- A saved setting that can't be read back is named once in the log. A sign-in length that can't be read ends no sign-in, and the daily activity clean-up deletes nothing while how many days to keep can't be read.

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
