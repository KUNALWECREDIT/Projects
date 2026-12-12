# Marketplace.GT — WhatsApp (Pinbot) + Email (SMTP) campaigns on Cloudflare

One Cloudflare Worker and one Android app that run **both** channels from the same dark "Golden Light Loops" workspace (same look and feel as the previous MARKETPLACE app, MP logo):

| Channel | What it does |
| --- | --- |
| **WhatsApp** (Pinnacle / Pinbot API v3) | Templates (create, edit, delete, sync status), template builder + agent, media library, contact lists (CSV / paste), campaigns with 1–80 msgs/s and 1–20 workers, scheduling, tracked links + clickers, delivery / read / reply webhooks, Inbox, Quick send, Notes + Schedule, Reports (Excel / CSV), Utility auto-fix, optional Smartflo IVR follow-up, Demo mode. |
| **Email** (your own SMTP server) | `{{name}}` / `{{company\|your team}}` variables (every CSV column is a variable), HTML or plain text, live preview, test email, send now or schedule, pause / resume / cancel, change speed while sending, retry failed, duplicate, CSV report, unsubscribe link + `List-Unsubscribe`, unsubscribe list, optional daily limit. |

- **Google sign-in only.** Nobody can sign in unless an admin has added their Google account (the old username/password login is gone).
- **Two roles: Admin and Co-admin.** Only they can sign in, create and send. Anyone else is blocked.
- **Android app** `Marketplace.GT.apk` (package `app.marketplace.gt`, logo **MP**), served from the site at `/download/Marketplace.GT.apk`.

Everything runs in one Worker plus two SQLite-backed Durable Objects (`WaEngine` for WhatsApp, `MailEngine` for email and the team list). There is no KV or D1 to create.

## Live site

`https://marketplace-gt.kunal-sharma.workers.dev`

## Who can do what

| | Admin | Co-admin |
| --- | :---: | :---: |
| Create / edit / send WhatsApp campaigns, templates, lists, media, notes, Quick send, Inbox, Reports | ✔ | ✔ |
| Create / edit / send email campaigns, test emails, exports | ✔ | ✔ |
| See WhatsApp + SMTP settings | ✔ | read-only (no secrets) |
| Change the **Pinbot connection** (API key, WABA id, phone number id, demo mode), register / rotate the **webhook** | ✔ | – |
| Change the **SMTP server**, remove addresses from the unsubscribe list | ✔ | – |
| **Team**: add / remove people, change roles | ✔ | – |

The first admin(s) come from `ADMIN_EMAIL` in `wrangler.jsonc` (comma-separated for several owners; owners cannot be removed from the app). They add everyone else on **Account → Team**. Role changes and removals take effect within about 15 seconds.

All admins and co-admins share one workspace: the same Pinbot connection, templates, lists, campaigns and notes.

## One-time setup

### 1. Google sign-in (required — nobody can sign in until this is done)

The OAuth client belongs to your Google account, so only you can create it.

1. Open <https://console.cloud.google.com/apis/credentials> and pick (or create) a project.
2. **OAuth consent screen**: choose *Internal* if everyone uses your Google Workspace, otherwise *External* and add every admin and co-admin under *Test users* (or publish the app).
3. **Create credentials → OAuth client ID → Web application.**
   - Authorized redirect URI: `https://marketplace-gt.kunal-sharma.workers.dev/auth/callback`
4. Put the **Client ID** and **Client secret** into the Worker, either in the Cloudflare dashboard (*Workers & Pages → marketplace-gt → Settings → Variables and Secrets → add as Secret*) or with:

```bash
npx wrangler secret put GOOGLE_CLIENT_ID
npx wrangler secret put GOOGLE_CLIENT_SECRET
```

### 2. WhatsApp (Pinbot)

1. Sign in as admin → **Account → Settings → API connection**: enter the Pinbot **API key**, **WABA id** and **Phone number id**, then *Save* and *Test connection*. The key is stored encrypted and is never sent back to the browser.
2. **Webhook** (needed for delivered / read / failed / replies and for the Inbox): on the same page press *Register with Pinbot*, or paste the receiver URL `https://marketplace-gt.kunal-sharma.workers.dev/webhook/<secret>` into your Pinbot dashboard. The URL is only visible to admins; *New secret* rotates it.
3. No credentials yet? Tick **Demo mode** to try everything with simulated sending (nothing is sent). Untick it for real sending.
4. Optional — Smartflo IVR follow-up for a campaign: set the Worker secret `SMARTFLO_TOKEN` (`npx wrangler secret put SMARTFLO_TOKEN`).

WhatsApp data (campaign recipients, clicks, failures, old lists) is cleaned automatically after 30 days; templates, notes and settings are kept.

### 3. Email (SMTP)

1. Sign in as admin → **Email · SMTP → Email settings**: pick a provider (Gmail, Microsoft 365, Zoho, Brevo, SendGrid, Mailgun, SES or other), enter the credentials, then *Test connection* and *Send test email*.
2. **New email**: write the message, paste or upload the recipient CSV, send yourself a test, then *Start sending*.

SMTP notes
- Use port **587 (STARTTLS)** or **465 (SSL)**. Cloudflare Workers cannot connect on port 25.
- Gmail needs an *App Password* (limit about 500 emails a day; Google Workspace about 2,000). Set the **Daily limit** to stay under your provider's cap.
- The From address usually has to be a sender your provider has verified.
- A campaign holds up to 25,000 recipients.

CSV format
```
email,name,company
jane@example.com,Jane,Acme
raj@example.com,Raj,Globex
```
Use `Hi {{name|there}}` in the subject or body. If a cell is empty, the fallback after `|` is used. Built-ins: `{{email}}`, `{{unsubscribe_url}}`, `{{date}}`, `{{year}}`, `{{campaign_name}}`.

### Free-plan limits
The Durable Object free tier allows about 100,000 row writes a day. WhatsApp costs roughly 3–5 writes per message and email about 5 per email, so the free plan covers on the order of 20,000–30,000 messages a day across both channels. Workers Paid ($5/month) removes the cap.

## Deploy / update

```bash
npm install
npx wrangler deploy        # bundles public/ into src/static.js first (build step in wrangler.jsonc)
```

Secrets (Worker → Settings → Variables and Secrets): `APP_SECRET` (a long random string), `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, optional `SMARTFLO_TOKEN`.

```bash
npx wrangler secret put APP_SECRET
```

**Do not change `APP_SECRET` after the SMTP password or the Pinbot API key have been saved** — both are encrypted with keys derived from it, so after a change you would simply have to enter them again in Settings. Changing it also signs everybody out.

Local development: copy `.dev.vars.example` to `.dev.vars`, then `npm run dev`.

## Android app

The app is a full-screen window onto the site. Google blocks sign-in inside embedded web views, so *Continue with Google* opens the phone's browser and returns to the app through `marketplacegt://auth` with a one-time code. Excel / CSV exports from the Reports and Contacts pages are saved to the phone's **Downloads** folder.

Rebuild it (needs a JDK and the Android SDK build-tools 34.0.0 + platform android-34):
```bash
SDK=/path/to/android-sdk ./android/build.sh
```
The first build creates `signing/marketplace-gt.jks` and `signing/PASSWORD.txt`. **Back both up and keep them private.** An update of the app must be signed with the same key, otherwise Android will refuse to install it over the old one. The build writes `android/Marketplace.GT.apk`; run `npx wrangler deploy` afterwards so the site serves the new file.

If you ever host the Worker under another name or domain, change `BASE` and `HOST` at the top of `android/src/app/marketplace/gt/MainActivity.java` and rebuild.

## Layout

```
src/index.js        Worker: Google sign-in, sessions, API gateway (roles, CSRF), webhooks, tracked links, unsubscribe, APK download, cron
src/wa/             WhatsApp engine Durable Object (WaEngine): API, Pinbot client, sending engine, notes, utility auto-fix, IVR
src/mail/           Email engine Durable Object (MailEngine): team, SMTP settings, campaigns, alarm-driven queue, SMTP client, MIME
src/crypto.js       signed cookies, AES-GCM, HMAC helpers
public/             the web app (index.html, app.js, email.js, agent.js, notes.js, xlsx.js, bg.js, styles.css) - bundled by build-static.mjs
android/            the Android app source, icons and build.sh
```

API gateway: `/api/me`, `/api/team*` and `/api/email/*` go to `MailEngine`; every other `/api/*` goes to `WaEngine` with the caller's role attached by the Worker (the browser cannot supply it). `/webhook/<secret>` and `/r/<campaign>/<token>` (tracked links) are public by design; `/u/<token>` is the email unsubscribe page.

## Security notes
- Sessions are signed, HttpOnly, Secure, SameSite=Lax cookies that last 7 days. A person's role is looked up on every request (cached for 15 s).
- All writes need a custom header and a same-origin `Origin`, which blocks cross-site requests.
- Admin-only actions are enforced on the server, not just hidden in the UI.
- Email: variable values are HTML-escaped; CR/LF are stripped from subjects and names so recipients cannot inject mail headers; unsubscribe tokens are HMAC-signed and the unsubscribe page needs a POST (link scanners cannot unsubscribe people).
- The Content-Security-Policy allows no inline scripts.
- Webhook receipts that only say "sent" are answered at the edge without touching storage.
