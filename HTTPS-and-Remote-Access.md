Sanguity serves plain HTTP on its web port (8730) out of the box. That's fine on your home network, but put it behind HTTPS before you use it from anywhere else.

## Why HTTPS matters

- **Passkeys need it.** Browsers only offer passkeys over HTTPS (or at `http://localhost`), at a name rather than an IP address. `https://health.example.com` or a Tailscale name works; `http://192.168.1.20:8730` doesn't.
- **Installing Sanguity as a phone app needs it.** Browsers don't install from, or run the offline part at, a plain-HTTP address.
- **Your sign-in travels encrypted.** Over plain HTTP, anyone on the network between can read it. The sign-in and Settings pages warn when they're opened over plain HTTP from outside the home network or a tailnet.
- **Some things need HTTPS from the internet:** a share link opened by a clinician outside your network, and Google Calendar or Outlook on the web fetching your calendar feed. A phone on your home network or tailnet works without that.

There are three ways to get HTTPS: a reverse proxy, Tailscale, or Sanguity's built-in HTTPS.

## To use a reverse proxy

Put a reverse proxy with a certificate (Caddy, Nginx Proxy Manager, Traefik) in front of the web port, at a name of its own such as `health.example.com`. Then, in Sanguity:

1. **Add the address to the public addresses:** **Settings → Install → General → Host → Public addresses**, one a line, like `https://health.example.com`.
2. **Set the Secure sign-in cookie to Always:** **Settings → Install → Accounts and sign-in → Sign-in rules → Secure sign-in cookie**. The default, Automatic, relies on the proxy sending `X-Forwarded-Proto: https`.
3. **Turn on HSTS at the proxy** (`Strict-Transport-Security: max-age=31536000`), so browsers refuse plain HTTP to that name. Sanguity's own HSTS setting is for built-in HTTPS only.

If sign-in says "Request refused (cross-site check)", the address you opened it at is missing from the public addresses.

**Phones uploading through your proxy:** if the phone receiver (port 8731) is behind your own HTTPS proxy too, give its address under **Settings → Install → General → Phone receiver → Upload address**, like `https://health.example.com/ingest`, and name the proxy there too, under **Receiver's trusted proxies** (applies after a restart).

**Sign-in and plain HTTP:** the sign-in and Settings pages warn when they're opened over plain HTTP from outside the home network or a tailnet. If your proxy sends another name than the one in the browser, that name must be in the public addresses too. To see visitors' real addresses on the device list, trust your proxy in `nginx.conf` (see the comment there; on a release install, mount your own copy over the image's: the README's [Changing nginx's settings on a release install](https://github.com/sanguity/sanguity/blob/main/README.md#changing-nginxs-settings-on-a-release-install)).

**One app per host name is recommended.** Pages of other apps on the same host share Sanguity's origin, so a host name of its own keeps them apart.

## To use Tailscale

Tailscale gives each machine a name on your tailnet, and Tailscale Serve can put HTTPS in front of the web port, so passkeys and installing the app work at that name. Phones and computers on the tailnet reach Sanguity without opening it to the internet.

If you've set any public addresses, add the Tailscale address too (**Settings → Install → General → Host → Public addresses**), as you type it in the browser. Otherwise Sanguity refuses that name (see below).

## To use built-in HTTPS

Sanguity can serve HTTPS itself on the app's port 8443, without a reverse proxy. Use a certificate for the name you open Sanguity at.

1. Put the certificate (PEM, with its chain) and its private key (PEM, without a passphrase) in the data folder, for example `tls/cert.pem` and `tls/key.pem`.
2. Go to **Settings → Install → General → Host**, under **Built-in HTTPS**, and give the **Certificate file** and **Key file** paths, relative to the data folder. Each row says **Applies after a restart**; choose **Restart now**.
3. Publish the port:
   - **Release install:** uncomment the app's two `ports:` lines in `compose.release.yaml`, then `docker compose up -d`. `HTTPS_PUBLISHED_PORT` in `.env` picks this machine's port (8443 by default).
   - **TrueNAS:** the **Built-in HTTPS Port** field (once the app is in the catalog; on a YAML install, uncomment the same lines).
   - **Unraid:** the **Built-in HTTPS port** setting (advanced).
   - **CasaOS:** uncomment the app's `ports:` lines in `docker-compose.yml`, or add the port in CasaOS's settings for the app.
   - **All-in-one container:** add `-p 8443:8443`.
4. Add the address, with its port, to the public addresses, for example `https://nas.example.com:8443`.

Notes:

- Nothing listens on 8443 until a certificate is set.
- The **HTTPS port** setting is the port inside the container (8443). If you change it, change the container side of the port mapping too. `HTTPS_PUBLISHED_PORT` is only this machine's side.
- A new value is tried at the next start and kept once the server has run healthy with it. If it fails, the next start goes back to the last values that worked, and a bar over **Settings → Install** says why.
- **HSTS** (off by default) makes the built-in HTTPS port send `Strict-Transport-Security: max-age=31536000`. A browser that has seen it then uses only HTTPS for the whole host name for a year, whatever the port, so the plain-HTTP web port on that name stops working there, and turning it off doesn't undo that.
- The certificate and key are in the data folder, so they're in your backups.
- Built-in HTTPS keeps nginx's limits: a connection's TLS handshake must finish within 60 seconds, a request's head must all arrive within 60 seconds, and its body may not stop arriving for 60 seconds, or the connection is closed; it holds at most 1,024 connections at once. Forwarding headers sent straight to it are dropped.

## Public addresses

The public addresses (**Settings → Install → General → Host → Public addresses**) are the addresses people open Sanguity at.

- **Links Sanguity gives out** use the first `https://` one: share links, calendar feeds and their QR codes, and the phone upload address. A link made on the home-network address still opens for the person you send it to.
- **Once any is set, Sanguity answers only at its own names**, so a web page elsewhere can't point a name of its own at your server. It always answers at an IP address, `localhost`, a name without a dot, and names ending `.local`, `.lan`, `.home`, `.home.arpa` or `.internal`. Any other name is refused with "This address isn't one of this server's", including a home-network name on a domain of your own (`nas.example.com`, by split DNS) and a Tailscale `*.ts.net` name. To open Sanguity at one, add its address as you type it in the browser, with its port if it has one.
- With none set, every name works, and each page uses the address it was opened at.

**Passkeys belong to the name they were added at.** One added at `https://health.example.com` isn't offered at another name for the same server. **Settings → You → Sign-in and security**, under Passkeys, shows where each one works. Your password keeps working alongside.

## Serving Sanguity under a path (URL base)

To serve Sanguity at a path such as `https://example.com/sanguity`, set **URL base** under **Settings → Install → General → Host** (for example `/sanguity`). It applies after a restart, and changing it signs everyone out.

What your reverse proxy forwards depends on the install:

- **Release install, TrueNAS, Unraid, CasaOS:** the image's nginx serves under the base, so forward the path as it is, or with the base taken off (a proxy that does sends `X-Forwarded-For` or `X-Forwarded-Prefix`, and most do).
- **Checkout install (`compose.yaml`):** take the base off, or every page is a 404.
- **Built-in HTTPS** serves under the base itself.

A host name of its own (`health.example.com`) is still recommended over a path, since pages of other apps on the same host share Sanguity's origin. Its cookies are named for the base, so changing it signs everyone out.

## If a setting locks everyone out

If public addresses leave out the one people open Sanguity at, or another saved value stops sign-in, fix it from the server:

```sh
docker compose exec app python -m server.manage config show
docker compose exec app python -m server.manage config reset SETTING
```

`config reset` takes away the value saved in the app for one setting (its variable, like `PUBLIC_ORIGINS`, or a key like `security.sessionDays`); the running app uses the default within seconds. Or start the app with `SANGUITY_SAVED_SETTINGS=off` in `.env` (TrueNAS: Additional Environment Variables; Unraid: add the variable): every value saved in the app is left out until you take the line out again. Sign in, put the setting right, then take the line out and `docker compose up -d`.

## To install Sanguity as a phone app

Once Sanguity is on HTTPS: on iPhone, **Add to Home Screen** in Safari's share menu; on Android, **Install app** in Chrome's menu. The app also offers an **Install app** button in the header where the browser can install it, and an **Install on this device** card under **Settings → You → This device**.

**More detail:** [Privacy and security](https://github.com/sanguity/sanguity/blob/main/README.md#privacy-and-security) (Put Sanguity behind HTTPS), [Passkeys](https://github.com/sanguity/sanguity/blob/main/README.md#passkeys), [Install as a phone app](https://github.com/sanguity/sanguity/blob/main/README.md#install-as-a-phone-app), [The server's settings](https://github.com/sanguity/sanguity/blob/main/README.md#the-servers-settings) (URL base, built-in HTTPS), [Share links](https://github.com/sanguity/sanguity/blob/main/README.md#share-links) (the address links are given at, the names it answers at), [Changing nginx's settings on a release install](https://github.com/sanguity/sanguity/blob/main/README.md#changing-nginxs-settings-on-a-release-install)
