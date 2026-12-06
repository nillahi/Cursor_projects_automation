# Project handoff — Personal assistant setup

## Last updated

2026-12-05 20:39 Europe/Berlin

## Current status

First real briefing delivered in chat and emailed to ilahi.nader@hotmail.fr. Awaiting owner feedback on prioritization. Wednesday automation still unverified.

## Completed work and actual files

- Employee roster (2026-12-06): Brief / Catalog / Launch Desk / Studio / Ledger (`Finance-Compliance-Admin.md`: cost analysis active now against the Plan B baseline of about €1,750/month; compliance starts after registration)
- `Employees/Chief-of-Staff.md`, `KDP-Quality-Editor.md`, `OKDeal-Launch-Manager.md`, `OKDeal-Studio-Director.md`
- `Employees/My-AI-Personal-Assistant.md` → stub pointing to Chief of Staff
- Context files + Employees README
- First briefing 2026-12-05 (books + launch + email watch + campaign gaps)
- Briefing email sent to hotmail (Gmail send verified this run)

## Decisions and relevant feedback

See BRIEF.md. Feedback on first briefing: pending.

## Pending work and blockers

- Create/verify Wednesday 07:00 Europe/Berlin Cursor Automation
- Confirm UG vs GmbH with notary
- BLDC figure quality pass (highest review risk)
- Driver-recruitment video script #1
- Owner feedback to refine assistant instructions
- Offline requirement (2026-12-06): all employees must run while the Mac is off. The app and business plan are already on GitHub (`myOkDeal/myokApp`, private). Books (`~/Documents/Books_Amazon`) are still local-only
- Security (2026-12-06): `myokApp` tracks `ADMIN_Dashboard/.env.local` (Firebase service-account key, Stripe, PayPal, Maps keys) and `voip_key_base64.txt`. Untracked and pushed on the feature branch (2026-12-06). Key rotation 2026-12-06, new keys created and local files updated (backup in `packetup/secrets/rotation-backup-2026-12-06/`):
  - Firebase service account: new key `e2b6c239…`; old leaked key `35253fad…` to delete after the Bluehost dashboard `.env` is updated. Leave key `369f1900…` (used elsewhere)
  - Gemini, OKDeal project (`assets/.env`): new key uid `1abce71f…`; old `c34e3ad4…` to delete after a new app build is released
  - Gemini, n8n project (`.env`, `lib/config/api_keys.dart`): new key uid `ee5ada62…`; old `1f07fc2a…` to delete after n8n workflows are checked
  - New `ADMIN_DASHBOARD_SECRET` and `PHARMACY_EMAIL_WEBHOOK_SECRET` locally; server `.env` and the pharmacy webhook sender still use the old values
  - Owner still to do in web dashboards: Stripe (test key), PayPal (sandbox), Apple VoIP key
- 2026-12-06 security done: `main` of myokApp has no secret files (PR #16 merged 13:11). Deleted the old Firebase SA key `35253fad…` and the old Gemini keys (OKDeal `c34e3ad4…`; n8n `1f07fc2a…` already deleted 2026-11-07). Stripe/PayPal/Apple VoIP: owner later (test/sandbox)
- Books agents (2026-12-06, option B): **5 parallel book quality agents + 1 market analyst** on the Mac via Cursor CLI. Config `_book_agent/agents.json`. Full-chapter passes. Models remapped 2026-12-06 after Cursor usage limits on Opus/Sonnet/Sol/Codex: BLDC Fable-thinking-high; STM32 Luna-high; HW Grok-4.7-high; SecureFW Grok-4.6-high; TinyML Composer-2.5; Ideas Grok-4.7-high (with automatic fallbacks). Problem emails now explain the issue in plain language (no log paths). Starters live in `~/.local/share/nader-books-agent/` (launchd cannot execute scripts inside Documents). Manual start: `open -a Terminal ~/.local/share/nader-books-agent/start_now.command`. Weekly Sunday 02:30 launchd. Full parallel pass **started 2026-12-06 ~22:56** in Terminal — leave Mac on. Emails + HTML reports to Hotmail when each book finishes.
- Ideas = expert market analyst (`grok-4.7-xhigh`), free scan, not sequels.
- Cloud GitHub Automations: deferred (owner chose Mac parallel for now).
- Tracked in `OKDeal_PreLaunch_Opening_Tasks.xlsx` (2026-12-06): L-55 Bluehost exit plan (Launch Desk + Ledger, after registration), L-56 admin outage (Launch Desk, Blocked, Critical). Pending from owner: the "when adding a parcel" task (sentence unfinished)
- admin.innovyce.com down (found 2026-12-06): Bluehost now returns 403 for the `.htaccess` proxy rule `[P]` to the Node app on port 3008. The app itself runs fine, and plain rewrites still work. cPanel has no Node.js app manager (Passenger feature off). Fix needs Bluehost support to re-enable proxying, or moving the dashboard to another host
- Ledger cost access: owner will provide billing access later (Firebase/GCP, Agora, Twilio, Stripe); confirm whether Google Cloud budget alerts exist (Firebase is on Blaze, no spending cap)

## Resolved

- 2026-12-05: Cursor/Stripe payment — owner fixed; dashboard shows **Paid · 60.00 USD · 05 Dec 2026** (earlier failure emails remain historical only)

## Next step

Ask what was missing/wrong in the first briefing; then proceed to BLDC review, notary form, or payment fix as owner chooses.

## Access and verification

- Brain folder: writable
- Gmail send to hotmail: verified 2026-12-05
- Amazon public listings: verified
- packetup checklist: read
- Cloud Automations: pending
