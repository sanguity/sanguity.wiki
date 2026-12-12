Everything about how you sign in is under **Settings → You → Sign-in and security** (your menu → **Settings**): your password, two-factor sign-in, passkeys, a sign-in provider if your install has one, and where you're signed in. The install-wide rules are an admin's, under **Settings → Install → Accounts and sign-in → Sign-in rules**.

## Passwords

- A password must be at least 12 characters, or at least 8 once two-factor sign-in is on. (It was 15 before 0.3.0; passwords already set keep working.) A few unrelated words work well. Admins can raise these minimums, never lower them.
- Passwords found in public breaches are refused, checked against a list kept on your server: nothing is sent anywhere.

**To change your password**, open **Password → Change your password**, type the current one and the new one twice, and press **Change password**. This signs out every other device, turns off your calendar feeds (make new ones under **Profile → Sharing → Calendar feed**) and gives you a new notification topic (subscribe to it again under **Settings → You → Notifications**). It also makes the server forget your other known browsers and cancel any sign-in still in flight, and a sign-in being checked as your password changes is refused.

**If you've forgotten it**, ask an admin to use **Reset password…** on your account. You get a one-time password, and choose a new one when you sign in with it. An admin locked out of their own account can get one on the server:

```sh
docker compose exec app python -m server.manage reset-password NAME
```

## Turn on two-factor sign-in

With two-factor sign-in on, Sanguity asks for a code from an authenticator app (Google Authenticator, Microsoft Authenticator, 1Password, Bitwarden and others) after your password, so a stolen password alone can't open your records.

1. Under **Two-factor sign-in → Authenticator app**, type your password and press **Turn on**.
2. Scan the QR code with the app, or type the key it shows.
3. Enter the code the app shows and press **Confirm**. A code typed in full-width or Arabic-Indic digits is read as its ordinary digits.
4. Save the **recovery codes** somewhere safe, away from your phone (**Download** saves them as a file). Each signs you in once if you lose your phone. They aren't shown again. Press **I've saved them**.

The card says how many recovery codes you have left; **Make new recovery codes** (with a code from the app) replaces them. **Turn off** asks for your password and signs out every other device.

**If you lose your phone:** at sign-in, enter one of your recovery codes instead of a code from the app. With no recovery codes left, an admin can use **Turn off two-factor sign-in…** on your account, which removes your authenticator app and every passkey. On the server:

```sh
docker compose exec app python -m server.manage disable-2fa NAME
```

If too many wrong codes are entered, codes from the app stop working, since someone may know your password. Change your password, then sign in once with a recovery code to use codes again, or ask an admin to reset your two-factor sign-in.

**To require it for everyone**, an admin turns on **Require two-factor sign-in for everyone** under **Settings → Install → Accounts and sign-in → Sign-in rules**. An account without an authenticator app or a passkey then can't open any records until it sets one up.

Admins need a second factor of their own: once the server has more than one account, an admin needs an authenticator app or a passkey to use anything under **Settings → Install**. A one-person install is exempt.

## Use a passkey

A passkey (Face ID, Touch ID, Windows Hello, a phone or a security key) signs you in on its own, or as the step after your password. Your password keeps working too.

**To add one**, under **Passkeys**, give it a name (like "My phone"), type your password and press **Add a passkey**. Then use **Sign in with a passkey** on the sign-in page.

A passkey belongs to the name you open Sanguity at, so it works only:

- **over HTTPS** (or at `http://localhost`): browsers don't offer passkeys to a plain-HTTP address;
- **at a name, not an IP address**: `https://health.example.com` or a Tailscale name works, `http://192.168.1.20:8730` doesn't. An admin adds that address to the public addresses under **Settings → Install → General → Host**;
- **at the name it was added at**: the list under **Passkeys** shows where each one works.

Removing a passkey asks for your password and, as changing your password does, signs out every other device, turns off your calendar feeds, gives you a new notification topic and makes the server forget your other known browsers. Where an admin requires two-factor sign-in, your last second step (the only passkey, with no authenticator app) can't be removed, so you can't lock yourself out.

## Sign in with a sign-in provider (OIDC)

An install can have one OpenID Connect provider (Authentik, Keycloak, Authelia, Google…). The sign-in page then has a **Sign in with** button for it; its name is the admin's choice (**single sign-on** by default).

**An admin sets it up** under **Settings → Install → Accounts and sign-in → Sign-in provider**:

1. At the provider, make an app (a client) for Sanguity. Its redirect URI is your Sanguity's sign-in page, exactly as the Sign-in provider card shows it: `https://health.example.com/login.html`.
2. In Sanguity, give the **issuer** (exactly as the provider shows it), the **client ID** and the **client secret**, and press **Test connection**. The secret is kept encrypted and never shown again.

**Each person links their own identity** under **Settings → You → Sign-in and security → Sign-in provider**, or an admin links one from the account's **⋯** menu. No account is made automatically: an identity linked to no account is refused.

If the provider's ID token says two factors were used, that counts as two-factor sign-in. Otherwise Sanguity asks for the account's own code or passkey afterwards, where it has one.

Logging out of Sanguity doesn't log you out of the provider: its own sign-in stays until you log out there. So that the next person on a shared browser isn't sent straight back as you, once a browser has signed in to Sanguity, every **Sign in with** in it asks the provider to sign its person in again. On a shared device, log out at the provider as well.

**Sign in with OIDC only** turns off passwords, and passkeys on their own, for every account: everyone signs in with the provider. A provider setting kept in a file that can't be read never lets passwords back in while it's on (see [[Settings and Configuration]]). If the provider stops working, turn it back off on the server:

```sh
docker compose exec app python -m server.manage oidc-only off
```

The README has setup examples for Authentik, Keycloak, Authelia and Google.

## See where you're signed in

**Where you're signed in** lists each device signed in to your account, with its address, when it signed in and when it was last active. Press **Sign out** beside one you don't recognise, or **Sign out all other devices**.

A sign-in lasts 30 days on an account with a second factor (an authenticator app or a passkey) and 12 hours on one without. The card shows how long yours lasts on this server.

**Signing in takes you back to the page you asked for**, such as a profile's Sharing page you opened while signed out (only a page of the app, in the same tab, for the same account, and never after **Log out** or a sign-in that ended).

**You're warned before a sign-in ends.** Two minutes before, the page says so. With idle sign-out on, **Stay signed in** keeps it going. At the sign-in's own end (12 hours, or 30 days with a second factor) it says the time it ends and that what you've written and not saved is kept: save it after signing in again, in a new tab.

**Admins** can shorten these under **Settings → Install → Accounts and sign-in → Sign-in rules**, and turn on idle sign-out with **Sign out when unused for (minutes)**: 0 is off (the default), otherwise 5 to 1440. A sign-in left unused that long ends, and its open pages leave. These rules are never more lenient than the defaults, and a change that would end sign-ins says how many first.

## Confirm it's you

Before the most powerful changes, Sanguity asks you to **Confirm it's you** again, even though you're signed in: with your password, a code from your authenticator app, or a passkey. It then isn't asked again for 5 minutes.

It's asked before, for example:

- changing any server setting under **Settings → Install**, or restarting the server;
- making someone an admin, resetting someone's password, or turning off someone's two-factor sign-in;
- linking or unlinking a sign-in provider identity;
- turning off scheduled backups or keeping fewer.

Where Sign in with OIDC is the only way in, the password step becomes a code, a passkey or signing in again at the provider.

Signing in counts, so right after signing in you won't be asked. Admins can shorten the 5 minutes with **The fresh check lasts (minutes)** under **Sign-in rules**. The command line (`server.manage`) needs neither this nor a second factor, so it stays the way back in, for example after an admin loses their phone.

## Wrong passwords and lockouts

Failed sign-ins are throttled and logged. After 5 wrong tries at one account from one place, each further try waits longer, up to 15 minutes; admins can lower the number of free tries under **Sign-in rules**. Limits on password guessing hold however the guesses are sent. Admins see a notice over **Settings → Install** when one address or account fails 10 times in a day, or 30 failures pile up in all.

If a setting saved in the app locks everyone out (public addresses that leave out the one people open it at, say), the README's [The server's settings](https://github.com/sanguity/sanguity/blob/main/README.md#the-servers-settings) has the commands to put it right from the server.

## Use HTTPS outside your home network

On `WEB_PORT`, Sanguity serves plain HTTP, and the sign-in and Settings pages warn when they're opened that way from outside the home network or a tailnet. Before using it from outside, put it behind HTTPS: a reverse proxy, Tailscale, or Sanguity's built-in HTTPS. Behind your proxy, an admin sets **Secure sign-in cookie** to **Always** under **Settings → Install → Accounts and sign-in → Sign-in rules**, so the sign-in cookie is never sent over plain HTTP. Make that change from the HTTPS address: set over plain HTTP, it signs everyone out until Sanguity is reached over HTTPS. See [[HTTPS and Remote Access]].

If sign-in says "Request refused (cross-site check)", add the address you open Sanguity at to the public addresses under **Settings → Install → General → Host**.

More detail: [Privacy and security](https://github.com/sanguity/sanguity/blob/main/README.md#privacy-and-security), [Passkeys](https://github.com/sanguity/sanguity/blob/main/README.md#passkeys), [Sign in with OIDC](https://github.com/sanguity/sanguity/blob/main/README.md#sign-in-with-oidc), [The server's settings](https://github.com/sanguity/sanguity/blob/main/README.md#the-servers-settings), [Security review](https://github.com/sanguity/sanguity/blob/main/docs/security-review.md)
