# Creature Clash

A goofy 3D creature-building battle game in the browser: build cute forest spirits and defend your side of the Enchanted Forest. Optional accounts and cloud saves.

- `public/` is the game and the account, parent, privacy, rules and 404 pages (static files).
- `api/` is the server: Vercel functions for sign-in, saves, matches, the part shop, account deletion, and anonymous stats and error reports.
- `lib/` holds the server code those functions share. `db/schema.sql` is the database, and `db/reports.sql` has ready-made stats and error queries.

Guests can play without an account; their progress stays in the browser. Signed-in players' DNA, XP, levels and parts are kept and awarded by the server.

## Play locally

No install needed. Open `public/index.html` in Chrome, Edge, Firefox or Safari (double-click it) and play as a guest. For the smoothest start (and so the browser can't block anything), you can also serve the folder:

```
python3 -m http.server 8080 --directory public   # then open http://localhost:8080
```

### Art direction

Creatures and the forest share one low-poly look, inspired by Animal Crossing and Pikmin: matte, flat-shaded, chunky shapes with soft two-tone lighting. Only the eyes stay glossy. The shared helpers live in `core.js` (`lpSph`, `lpCyl`, `windify`), `creature.js` (`lowpolyfy`) and `world.js` (`buildTrees`, `buildGarden`, `nearFade`). Trees, grass, flowers, bushes and pebbles are instanced and sway in the wind, and trees fade out when the camera gets close so they never hide your spirit.

Lighting (`core.js`, `makeLitPass`): the scene renders with 4x anti-aliasing into a target that keeps its depth, then a half-resolution SSAO pass adds soft contact shading, a composite blurs it along depth edges, tints creases cool and adds a sun glow into the haze, and the final pass applies a filmic grade (cool shadows, warm highlights). A golden-hour sun gives long shadows. Ambient occlusion can be turned off in Settings.

### Remaster graphics (branch `realistic-remaster`)

This version aims for the look of the Unreal Engine 5 Ocarina of Time fan remakes (Lumen lighting, Nanite-dense rocks, scanned materials, volumetric fog), rebuilt for WebGL in `js/realism.js`:

- **Scanned-style materials, generated at load:** tileable granite, moss, bark, grass and soil textures (albedo + normal) are painted from noise in about half a second. A triplanar shader (`tpMat`) wraps them onto any shape without UVs and grows moss on upward faces.
- **Real rocks:** creatures, boulders, flagstones, nest pads and standing stones use displaced high-detail rock geometry (`rockGeo`) with split faces, ridges and fine relief.
- **Foliage cards:** trees and bushes are clouds of alpha-tested leaf cards with dappled shadows; grass is crossed-card clumps and ferns are arched fronds, all swaying in the wind.
- **Lighting** (`core.js`, `makeLitPass`): 4x MSAA scene render, SSAO, ground-tinted bounce light in place of Lumen GI, exponential haze with sun glow, volumetric light shafts ray-marched through the sun's shadow map, soft background blur and a filmic grade.
- **Auto quality:** if frames stay slow, the game lowers resolution, then turns off volumetric light, then ambient occlusion. Ambient occlusion can also be turned off in Settings.

## Deploy on Vercel (one-time setup)

> Not in use right now: Creature Clash runs locally as a guest game (see *Play locally*). Opened from a file or a plain local server, the menu simply says progress saves in this browser. These steps are kept for reference in case it is ever hosted with accounts.

1. **Import the repo.** In Vercel, choose *Add New → Project*, pick this GitHub repo, and deploy with the default settings. The first deploy works as a guest-only game until the steps below are done.
2. **Add a database.** In the project, open *Storage → Create Database → Neon (Postgres)* and connect it to the project. This adds `DATABASE_URL` automatically.
3. **Create the tables.** In Vercel, open *Storage*, click your database, then *Open in Neon*. In Neon, open *SQL Editor*, paste the whole contents of `db/schema.sql`, and click *Run*. Check *Tables* shows `users`, `sessions`, `user_codes`, `rate_limits`, `saves`, `matches`, `daily_stats` and `error_reports`. Running it again is harmless.
   (Prefer a terminal? `npm install`, then `DATABASE_URL="..." npm run migrate` does the same.)
4. **Set up email.** Create a free account at [resend.com](https://resend.com) (or add Resend from Vercel's Marketplace), verify a domain you own, and create an API key.
5. **Add environment variables** in *Settings → Environment Variables* (Production and Preview). See `.env.example`:
   - `APP_SECRET`: 32+ random characters. Generate with `node -e "console.log(require('crypto').randomBytes(32).toString('base64url'))"`
   - `RESEND_API_KEY`: from Resend
   - `MAIL_FROM`: for example `Creature Clash <noreply@yourdomain.com>`
   - `SITE_URL`: your site's address, for example `https://creature-clash.vercel.app`
6. **Fill in your contact email** in `public/privacy.html` and `public/terms.html` (search for `YOUR-DOMAIN`). A real contact address is required for the children's privacy rules.
7. **Redeploy** (*Deployments → … → Redeploy*) so the new settings take effect.

## Backups

Every day a GitHub Action copies the whole database, encrypts it, and keeps it for 30 days. Neon also keeps its own short restore history (how long depends on your Neon plan), which is the fastest way to undo a mistake from the last few hours.

**Set it up once:**

1. In Vercel, open *Storage*, click your database, and copy the `DATABASE_URL` connection string (the *.env.local* tab shows it).
2. Make a long passphrase and keep it somewhere safe, like a password manager. Without it, the backups can't be opened. One way: `node -e "console.log(require('crypto').randomBytes(24).toString('base64url'))"`
3. On GitHub, open this repo's *Settings → Secrets and variables → Actions* and add two repository secrets: `DATABASE_URL` and `BACKUP_PASSPHRASE`.
4. Open the *Actions* tab, pick *Daily database backup*, and click *Run workflow* once. When it turns green, the backup is listed at the bottom of the run's page under *Artifacts*. After that it runs by itself every night.

GitHub pauses scheduled workflows in a repo with no commits for 60 days. If that happens, the *Actions* tab shows a button to turn it back on.

**Restore a backup:**

1. Download the backup from the run's *Artifacts* section and unzip it. You get a `.dump.gpg` file.
2. Decrypt it: `gpg --decrypt creature-clash-DATE.dump.gpg > backup.dump` (it asks for the passphrase).
3. In Neon, create a new branch or database to restore into, so you never overwrite live data by accident, and copy its connection string.
4. Restore: `pg_restore --no-owner --no-privileges -d "NEW_CONNECTION_STRING" backup.dump`
5. Check the data, then point Vercel's `DATABASE_URL` at the restored database and redeploy.

Try a restore once before launch, so you know it works when you need it.

## Stats and error reports

The game counts a few anonymous daily totals and reports crashes to its own server. There are no cookies, no player IDs and no outside analytics or error service, which keeps it simple for a game kids play. Browsers that send Do Not Track or Global Privacy Control are not counted, and nothing is sent from `localhost` or when the page is opened with `#dev`.

- **Counted each day:** page views, visitors (each browser once a day), battles and challenges started, and minutes played.
- **Errors:** game crashes and unexpected server errors, scrubbed of emails, codes and tokens, grouped so one bug is one row with a count. Server errors include a request ID you can search for in Vercel's logs. Reports are deleted after 90 days.

To read them, open Neon's *SQL Editor* and run a query from `db/reports.sql`: the last 30 days, all-time totals, account counts, and the latest errors.

## Before launching to kids

- Have the privacy policy and rules read by someone who knows COPPA. They're a careful draft, not legal advice.
- Set up the daily backup above and test a restore once.

## Developing

```
npm install
npm test        # needs a local Postgres; set TEST_PG, e.g. TEST_PG="-h localhost -p 5432 -U postgres"
```

After changing part prices, unlock levels or rewards in `public/js/parts.js`, `core.js` or `campaign.js`, run `npm run catalog` so the server's copy matches. A test fails if you forget.

The developer console in the game (Ctrl+Shift+C) only works when the page is opened with `#dev` at the end of the address, and it never changes a signed-in player's server progress.

## Launch checklist

| Item | Where it lives |
| --- | --- |
| Real sign-in and sign-out | `/signin`; sign-out revokes the session on the server |
| Password reset | `/forgot-password`: an emailed 8-digit code, then a new password; signs out other devices |
| Email verification | `/verify-email`: an 8-digit code that lasts 20 minutes, with resend. Under-13 accounts need a parent's approval instead |
| Loading states | A loading screen while the game first loads, "Checking your account…" on the menu and account page, and "Please wait…" on every form button |
| Empty states | Empty Workshop slots, mystery pods for locked parts, and the guest or offline account messages |
| Clear error messages | Every form shows a readable alert; the server never shows internal errors |
| Form validation | Checked in the page for quick feedback and again on the server |
| Rate limiting | Sign-in, sign-up, codes, resets, parent links, saves, matches, the shop, stats and error reports |
| Database backups | Daily encrypted backup kept 30 days (see *Backups*) plus Neon's own restore history |
| Row level security | On for every table. The game connects as the table owner; any other role sees nothing |
| API keys off the frontend | Database, email and app secrets only exist as Vercel environment variables |
| Mobile layout | Phone-sized layouts and touch controls (joystick and buttons) |
| Custom 404 page | `public/404.html` |
| Analytics | Anonymous first-party daily counts (see *Stats and error reports*) |
| Error tracking | First-party, scrubbed, grouped error reports from the game and the API |
| Privacy policy | `/privacy` |
| Terms | `/terms` (the game rules) |
| Delete account | Account page: password plus typing DELETE |
| Onboarding | Intro cutscene, the comfort-settings welcome, How to play, and the campaign, which is the tutorial |

## Security notes

- Passwords are hashed with scrypt; sessions are random tokens in HttpOnly, Secure, SameSite=Lax cookies, stored hashed and revocable.
- Every database query uses bound parameters. Every input is checked on the server.
- State-changing requests need a custom header and a same-site Origin (CSRF protection).
- Sign-in, sign-up, codes and resets are rate limited in the database.
- Under-13 accounts stay locked until a parent approves by email; unapproved requests are deleted after 7 days.
- Matches run in the player's browser, so the server can't watch them. It checks every report (kills against team size and time, one payout per match, drops only for real kills) but a determined cheater can still claim plausible results. True anti-cheat needs server-run matches.
