# Voix Networks handover — passwords to gather before sending

Print this page or keep it open next to your password manager. Fill the password column
in the email **only at send time**; never save a filled copy to Drive, Dropbox or Git.

## 1. Voix ERP accounts (sign in at https://voix-erp.vercel.app)

Get these from the app: sign in as an admin → **HR Directory** → staff list (each account
shows its username; passwords are set there or reset by HR, which is audited).

| # | Name | Role | Username | Password (fill from password manager) | Checked |
|---|------|------|----------|----------------------------------------|---------|
| 1 | | General Manager / Management / Dev (full access) | | | ☐ |
| 2 | | General Manager / Management / Dev (second person) | | | ☐ |
| 3 | | HR | | | ☐ |
| 4 | | Accounting | | | ☐ |
| 5 | | Customer Service / NOC / Fiber / Sales / Inventory | | | ☐ |
| 6 | | Admin | | | ☐ |

Rules from the email:
- At least **two** people hold GM / Management / Dev.
- Never use the old default `admin` / `admin123`.
- Every person changes password on first sign-in (bottom-left menu → My account → Change password, 12+ chars).
- Sessions sign out after 10 minutes idle — normal.

## 2. Website admin (voix-networks.net)

| Site | Username | Password (fill from password manager) | Checked |
|------|----------|----------------------------------------|---------|
| voix-networks.net (WordPress admin) | | | ☐ |

WordPress admin user on file: **John** (john@voix-networks.net). Get the password from
your password manager; consider a fresh reset before sending.

## 3. Server / service secrets — do NOT put these in the email

Keep these in the server's secret settings (Render → Environment, Vercel → Environment):

- `JWT_SECRET`
- `NIN_ENCRYPTION_KEY`
- `BACKUP_ENCRYPTION_KEY`
- SMTP password
- payment webhook secret
- `INITIAL_ADMIN_PASSWORD` (first start only)

## 4. Other items to confirm while you gather passwords

- [ ] Named recipient for Part 1 (management / incoming owner) — fill `[Name]`, `[role]`, `[phone]`, `[e-mail]`, `[date]`
- [ ] Google account that owns the numbered sheets — fill `[Google account]`
- [ ] Accounts with access to the VOIX NETWORKS QUERY sheet — fill `[accounts]`
- [ ] Which form/sheet is the live Subscriber Agreement Form — fill `[account]`
- [ ] Which monitoring tools to keep — fill `[confirm]`
- [ ] First names, roles and page lists for the Part 2 staff notices (one per employee)

When all boxes are ticked: open the Gmail draft **"Voix Networks end-of-year handover — Voix ERP,
website and operations tools"**, fill the bracketed slots and both password tables, delete the
orange reminder line, and send to the named recipient(s) only.
