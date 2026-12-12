The first time you open Sanguity, you create the first account with a one-time setup code, choose whose records the install keeps, and, if you like, add a demo profile to look around. Then the **Getting started** guide walks you through bringing in the first records.

This page assumes the containers are already running (`docker compose up -d`; see [[Installation]]). Sanguity is a beta: keep your original exports, and don't make it your only copy of anything.

## Find the setup code

On its first start, while no account exists, the app prints a one-time setup code to its log. To see it:

```sh
docker compose logs app
```

It looks like `XXXX-XXXX-XXXX`, and works without its dashes. It's also in `setup-code.txt` in the data folder, readable only by the app's user (useful on TrueNAS, or when running from source).

A new code is made each time the app starts until the first account exists, so after a restart use the newest one. Once the first account is made, the code is gone and can't be used again.

No code, and the containers stop at once? Setup refuses to run as root: if `PUID` is 0 in `.env`, its log says so. Set `PUID` and `PGID` to a user that isn't root (see [[Installation]]).

## Create the first account

1. Open `http://<this machine>:8730` (or the address and port you set in `.env`). With no account yet, Sanguity opens **Set up Sanguity**.
2. Enter the **Setup code**.
3. Choose **Your username** and a **Password**: at least 12 characters (8 once two-factor sign-in is on). A few unrelated words work well.
4. **Whose records will you keep here?** (optional): the name of the first profile, yours or someone you look after. Left empty, it's your username. You can change it later.
5. To look around with made-up records first, tick **Also add a demo profile to look around** (see below).
6. Press **Create account**.

This account becomes the admin. If records are already on the server (from a `docker compose run --rm setup` build before you created the account), it also owns them.

Being the admin lets you manage accounts and the install; it doesn't by itself show anyone's records. See [[Accounts and Sharing]].

## Look around with the demo profile

The demo profile, **Demo (fictional)**, is a separate profile with about two years of made-up records. It sits beside your own profile, never in it, and it's named so in the profile menu and under its records. The screenshots in the README use the same fictional data.

- **To add it** at setup, tick **Also add a demo profile to look around**. To add it later, an admin opens **Settings → Install → General → Demo profile** and presses **Add a demo profile**.
- **To switch to it**, pick it in the profile menu (top left).
- **To remove it**, an admin presses **Remove demo** in the same place. That deletes the demo profile and everything in it, including anything added to it since, for everyone it's shared with. No other profile is touched.

Don't put real records in the demo profile: Remove demo deletes them with it.

## Follow the Getting started guide

A fresh install starts empty. With no records on the server yet, the **Getting started** guide opens after you create the account. Each step is ticked as it's done, every step can be skipped (**Skip this step**, or **Skip the guide**), and the guide stays in your menu under **Getting started**.

1. **Whose records will this profile hold?** Already done if you gave a name at setup.
2. **Bring in the first records.** Upload the export a patient portal or app gave you, or **Type them in** from paper. **Where do I get an export?** lists common ones (MyChart, Apple Health, Blue Button, insurers' claims, payment spreadsheets). Connecting a portal or health plan is **Experimental** and hidden: it's offered here only on an install where it has been turned on from the command line.
3. **Connect a phone** (optional): watch, sleep and smart-scale data through Life Dashboard, on an iPhone or an Android phone (see [[Phone and Watch]]).
4. **Turn on two-factor sign-in** (recommended, and skippable): an authenticator app or a passkey for your own account. With it on, a password needs only 8 characters.
5. **Keep a copy of the key, and turn backups on** (admins only). Without the encryption key, neither the records nor their backups can be read. **Settings → Install → Backups → Folder and key** names the key's file: keep a copy somewhere other than the server, such as a password manager. Then turn on daily or weekly backups under **Settings → Install → Backups**.
6. **All set**: **Open the Overview**.

For the kinds of exports Sanguity reads, see [[Getting Records In]]; for phones and watches, [[Phone and Watch]]; for backups, [[Backups and Restore]].

Every import is previewed before it's saved and can be undone from the import history. Still, keep the original files you upload, and take a backup before big imports.

## Before you use it for real

- **Keep the key safe.** Step 5 above isn't optional in practice: lose the key and every backup is unreadable.
- **Put Sanguity behind HTTPS** (a reverse proxy, Tailscale, or Sanguity's built-in HTTPS) before using it outside your home network. On `WEB_PORT`, Sanguity serves plain HTTP. Passkeys and installing it as a phone app need HTTPS too. See [[HTTPS and Remote Access]].
- **Add a second factor to your own account** (step 4 above). Once the server has more than one account, an admin needs an authenticator app or a passkey to use anything under **Settings → Install**. See [[Sign-in and Security]].
- **Add the other people** who will sign in, and share profiles with them. See [[Accounts and Sharing]].

More detail: [Install (Docker)](https://github.com/sanguity/sanguity/blob/main/README.md#install-docker), [What beta means](https://github.com/sanguity/sanguity/blob/main/README.md#what-beta-means), [Backup and restore](https://github.com/sanguity/sanguity/blob/main/README.md#backup-and-restore)
