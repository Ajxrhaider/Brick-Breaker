# Voix Networks — end-of-year handover email (FINAL — send-ready)

Prepared 2026-12-15. Fill only the [square-bracket] slots (names, dates, and the passwords in section 3 and 4) right before sending. Do not save the filled-in copy to Drive or Dropbox.

Scope: **the end-of-year project with Voix Networks** — the Voix ERP, the website (voix-networks.net), and the operations trackers and tools built during the year.

> **About passwords in this e-mail:** you have chosen to put the account passwords in the handover e-mail. They are left as `[password]` placeholders below, so fill them in from your password manager at send time — do not save the filled-in version to Drive or Dropbox. Because e-mail is not as private as a password manager, ask every person to sign in and **change their password immediately** after the handover, and send the details to a named recipient only (not a group list). A separate password-manager share or a phone call is still the safer route if you change your mind.

---

## Part 1 — Handover cover e-mail (to management / the incoming owner)

**Subject:** Voix Networks end-of-year handover — Voix ERP, website and operations tools

Dear [Name],

As my year with Voix Networks closes, I am handing over the work I did under the end-of-year project. Below is what has been delivered, where it is kept, the access details, and what still needs attention.

**1. What the end-of-year project covered**

| Area | What was delivered |
|---|---|
| **Voix ERP** (github.com/Ajxrhaider/voix-erp) | Custom ERP for ISP and network operations, replacing the Excel and Word files: role dashboards (HR, Inventory, GM, Accounting, NOC, Fiber, Dev, Customer Service, Sales, Management), customer profiles, sales pipeline → deployments → provisioning, tickets / queries → NOC dispatch → work orders, fiber team formations and restoration reports, technician KPI, inventory and requisitions with approvals, accounting day book, invoices and receipts, service levels, notifications and an audit trail. This handover adds the complete documentation: README guide, a header on every source file, and a comment on every function, route and test helper. |
| **Website — voix-networks.net** | WordPress/Elementor updates during the year (Voix Talk page, favicon, Botpress assistant) and the **full Company Profile launched as a self-contained WordPress plugin**: the whole profile (cover, who we are, vision & mission, services, design approach, our work, clients, our team, strategic goals, contact) now displays on the Our Team page https://voix-networks.net/?page_id=964 — no Elementor build needed. A second plugin (`voix-team-section`) carries the stand-alone "THE PEOPLE BEHIND VOIX" section. |
| **VOIX NETWORKS QUERY master incident tracker** | The master outage/query log — VNQ-1151 to VNQ-1478, kept in step with the live Google Sheet (`VOIX NETWORKS QUERY`, sheet id `1l4SmIIaiwzvQ2pvMEX8JG9wRrnnCYEzIYRAHYbpe-jg`) — continued from UptimeRobot alerts and WhatsApp exports through 14 December 2026. |
| **Google Sheets automations** | Apps Script automations for expiring and past-due subscriptions, inactive customer tabs and customer records across the numbered sheets. |
| **Subscriber Agreement Form** | Digitised into Google Forms and Google Sheets (August–October 2026). |
| **Operations tools** | WhatsApp batch-messaging mini-program that notified more than 100 clients of the customer-care line change (October 2026); batch/PowerShell and C# ping and packet-loss monitoring for 44 client gateways and IP blocks. |

**2. Voix ERP — what has been delivered this month**

- **Repository documentation.** `README.md` is now a full guide — quick start, repository map, request lifecycle, sign-in and roles, the API (18 routers, 117 endpoints), the database (37 tables), scheduled jobs, each module, environment variables, tests, deployment on Vercel and Render, legacy spreadsheet import, security notes and troubleshooting. The original README notes are kept at the end. Every source file has its own header comment, and every function, route handler and test helper has a one-line explanation.
- **Changelog entry:** `server/data/changelog/handover-documentation-pass.json`.
- **Verification after the edits:** server/utility tests 444/444, UI tests 339/339, the script, lockfile and dependency checks pass, and the production build succeeds. No application behaviour was changed.
- **Where the code stands:** commit `aecc7661` on branch `arena/7c4e9b2a-voix-erp` — "Handover documentation: complete README guide, file headers, and comments on every function, route and test helper". The push to GitHub was blocked by a permissions problem (403), so the change is exported as `voix-erp-documentation-pass.patch` (apply with `git am`) until the branch can be pushed and a pull request opened. A stray test issue, **#141 "probe"**, was created while troubleshooting and should be closed.

**3. Accounts and passwords**

> **Before sending, fill in the password column** (`[password]`) from your password manager — do not save the filled copy anywhere. Each person changes password the first time they sign in.

Voix ERP accounts are created in the app under **HR Directory**. The table below lists the accounts being handed over. Everyone should sign in at https://voix-erp.vercel.app and change their password right away (bottom-left menu → **My account → Change password**; at least 12 characters, not reused from another site).

| Name | Role | Username | Password |
|---|---|---|---|
| [Name] | [e.g. General Manager / Management / Dev — full access] | `[username]` | `[password]` |
| [Name] | [e.g. HR] | `[username]` | `[password]` |
| [Name] | [e.g. Accounting] | `[username]` | `[password]` |
| [Name] | [e.g. Customer Service / NOC / Fiber / Sales / Inventory] | `[username]` | `[password]` |
| [Name] | [e.g. Admin] | `[username]` | `[password]` |

- At least two people should hold **GM / Management / Dev** so the system is never locked to one account.
- Do **not** use the old published default (`admin` / `admin123`). On the production server, `INITIAL_ADMIN_PASSWORD` and `JWT_SECRET` are set before the first start; those values belong in the server's secret settings, not in this e-mail.
- Sessions sign out after 10 minutes without activity — this is normal; just sign in again.
- HR can reset a password from the staff list; the reset is audited and signs the person out on every device.

**4. Website — voix-networks.net**

- The **Company Profile is LIVE** on the Our Team page: https://voix-networks.net/?page_id=964 — cover, contents, who we are, vision & mission, our services, design approach, what we have done, clients, the team, strategic goals and contact, all in one page.
- It runs on a self-contained WordPress plugin, **voix-company-profile** (version 1.0.2, in the Google Drive folder "Voix — Meet the team" as `voix-company-profile.zip`): HTML, CSS, fonts and photos are all inside the plugin — **no Elementor build is needed** and there is nothing left to publish.
- The stand-alone "THE PEOPLE BEHIND VOIX" section (logo band, title plate, three team cards, Our Culture) is also available as the **voix-team-section** plugin (`voix-team-section.zip`, v1.0.0) for any other page — the team cards are also section 7 of the full profile.
- Team cards: **Engr. Emeka Onyeama** (CEO), **Dr. Elaoje Sophie Oto** (Director, Admin & Finance), **Uzoma Stanley Nnadi** (Project Manager). Photos were cleaned (watermark cropped out).
- Website admin access: WordPress admin for voix-networks.net is held by [name / role]. WordPress login below.

Website admin logins:

| Site | Username | Password |
|---|---|---|
| voix-networks.net (WordPress admin) | `[username]` | `[password]` |

**5. Deployment and settings (for whoever maintains the system)**

- **Frontend:** Vercel, output folder `dist`, environment `VITE_API_URL` = the API address (`https://voix-erp.onrender.com` by default).
- **API:** Render, build `npm ci`, start `npm start`. Set `NODE_ENV=production`, a strong unique `JWT_SECRET`, `FRONTEND_URL` = the Vercel address, `DB_PATH` on a persistent disk, `TRUST_PROXY_HOPS` to match the proxy chain, and `INITIAL_ADMIN_PASSWORD` for the first start only.
- **Important — data persistence:** SQLite is a file on the server. The Render service is currently on the **free** plan, whose storage is ephemeral — data is lost on restart, redeploy or after 15 minutes idle. A free service cannot attach a disk. To keep data, the API service must be moved to a paid instance (cheapest: 0.5c-512mb / Starter, $7/month) and a persistent disk attached at `/var/data` with `DB_PATH=/var/data/voix_erp_production.db` ($0.25/GB per month, 1 GB is enough to start — about $7.25/month in total). The full step-by-step is in `render-persistence-steps.md` in the handover folder. Do this before any real customer or payment data goes in.
- Set `BACKUP_DIR=/var/data/backups` and `BACKUP_ENCRYPTION_KEY` once the disk is in place; the app then writes an encrypted snapshot daily, and copies should be taken off Render. Keep the key separate from the backups.
- Turn off the test-data reset on any real instance: `ENABLE_TEST_DATA_RESET=false` or `APP_ENV=production`.
- Keep keys (`JWT_SECRET`, `NIN_ENCRYPTION_KEY`, `BACKUP_ENCRYPTION_KEY`, SMTP password, payment webhook secret) in the server's secret settings only — never in the front-end or in Git.
- After any deploy, `GET /health` and `GET /health/ready` should both return 200.

**6. Operations trackers and tools**

- **VOIX NETWORKS QUERY** master incident tracker: the live Google Sheet is shared with [accounts]. The working conventions (how Guzape multi-PON outages, MainOne outages, High Power entries and Los Angeles Mall/Jahi entries are logged) are recorded in the tracker; keep one row per incident group and log both the uplink and each downstream UptimeRobot monitor.
- **Google Sheets automations** (subscriptions, inactive customer tabs) live in the numbered sheets — ownership is [Google account]; no change is needed while that account remains active.
- **Subscriber Agreement Form** — responses sit in the linked Google Form/Sheet (`Voix KYC Form (Responses)` if that is the one in use); transfer or share the form with [account] before my account access ends.
- **Monitoring and messaging tools** — the C#/PowerShell ping monitor and the WhatsApp notifier were run from my laptop; they are not on a server. If they are still needed, they should be rebuilt or moved to a shared machine — list of what to keep: [confirm].

**7. What is still open**

- Push the documentation branch / open the pull request (blocked on GitHub permissions) and close issue #141.
- Move the Render API service off the free plan and attach a persistent disk before real data — see section 5 and `render-persistence-steps.md`.
- Every account holder changes their password on first sign-in (see section 3).
- Website: done — profile live on https://voix-networks.net/?page_id=964 (voix-company-profile v1.0.2 plugin). Keep `voix-company-profile.zip` and `voix-team-section.zip` in the handover folder in case the plugins need to be reinstalled.
- Hand over or transfer the Google Forms/Sheets and tracker ownership to a Voix account.
- Rotate the tokens, Git credentials and any secrets used during the build before the handover is considered complete.

**8. Files in this handover**

- Repository: the new `README.md`, the commented source files, and `server/data/changelog/handover-documentation-pass.json` (commit `aecc7661`); plus `voix-erp-documentation-pass.patch`.
- Google Drive folder **"Voix — Meet the team"**: `voix-company-profile.zip` (v1.0.2 — the Company Profile plugin, live on page 964), `voix-team-section.zip` (v1.0.0 — the team section plugin), `voix-company-profile-install-steps.md`, `voix-company-profile-preview.png`, `voix-team-section-install-steps.md`, `voix-team-section-preview.png`, `voix-handover-email-final.md` (this document), `voix-handover-email-short.md` (one-page summary), `render-persistence-steps.md`, `elementor-meet-the-team-guide.md`, `voix-logo.png`, `team-photo-1-CEO.png`, `team-photo-2-Director-WATERMARK.png`, `team-photo-3-PM-WATERMARK.png`, `slide-9-team-reference.png`.
- Operations: the live `VOIX NETWORKS QUERY` sheet and its continuation exports, the subscription automation sheets, and the Subscriber Agreement Form.

I am available until [date] to walk through anything — the ERP, the NOC and Customer Care processes, or the website.

Kind regards,

Inimfon-Abasi Ekpenyong
[role] · Voix Networks Ltd
[phone] · [e-mail]

---

## Part 2 — Staff access notice (send with the username and password, or send the password separately)

**Subject:** Voix ERP access — how to sign in

Hello [First name],

Your Voix ERP account is ready. Please sign in at https://voix-erp.vercel.app with the username `[username]` and your one-time password `[password]`.

1. As soon as you are in, open the user menu (bottom left) → **My account → Change password**. Choose at least 12 characters you do not use on any other site, so only you know your password.
2. Your role is [role]. The sections you can open are: [list pages]. Tell [name] if something you need every day is missing.
3. The system signs you out after 10 minutes without activity. This is normal — just sign in again.
4. Customer and payment information is confidential. Do not share your login or export customer data to personal devices or e-mail.
5. If you need a password reset, contact [HR / admin contact]. You will set a new password yourself when you next sign in.

We will run a short walkthrough for your team on [date]. Please sign in once before then so any access issue can be fixed early.

Thank you,
Inimfon-Abasi Ekpenyong · Voix Networks Ltd · [phone]

---

## Sending checklist

- [ ] Recipient name, role and date filled in for Part 1
- [ ] Account table filled in: Name / Role / Username / Password for every ERP account
- [ ] Website admin login filled in (section 4) — or left blank if the admin stays in the company
- [ ] Sent to the named recipient(s) only, not a group list
- [ ] Everyone asked to change their password immediately after sign-in
- [ ] Usernames and roles confirmed in HR Directory (sign in once as each role)
- [ ] GitHub permissions restored, branch pushed / PR opened, issue #141 closed
- [ ] Render service upgraded and persistent disk attached (see `render-persistence-steps.md`)
- [ ] `BACKUP_DIR` + `BACKUP_ENCRYPTION_KEY` set, key stored off Render
- [x] Company Profile live on page 964 (voix-company-profile v1.0.2)
- [ ] Google Forms/Sheets and tracker ownership transferred to a Voix account
- [ ] The filled-in copy of this e-mail is not saved to Drive, Dropbox or Git
