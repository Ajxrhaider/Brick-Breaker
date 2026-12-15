# Voix ERP — handover package (2026-12-15)

This branch holds the Voix ERP handover files for the Voix Networks end-of-year handover.

## Contents

| File | Purpose |
|---|---|
| `voix-handover/voix-handover-email-final.md` | FINAL send-ready handover email: Part 1 cover email (§1–8) + Part 2 staff access notice. Password tables are `[password]` placeholders to fill at send time. |
| `voix-handover/voix-handover-email-short.md` | One-page summary version of the handover email. |
| `voix-handover/voix-handover-passwords-checklist.md` | Checklist for gathering the ERP account passwords, website admin login and remaining bracketed details. Placeholders only — no secrets stored. |
| `voix-handover/render-persistence-steps.md` | Steps to move the Voix ERP API on Render to a paid instance and attach a persistent disk (`DB_PATH`, `BACKUP_DIR`, `BACKUP_ENCRYPTION_KEY`). |
| `2026-12-15-brick-breaker.md` | Live log of this chat (Agent Memory protocol v1.3). |

## Key facts

- Voix ERP repo: `github.com/Ajxrhaider/voix-erp` — documentation pass commit `aecc7661` (branch `arena/7c4e9b2a-voix-erp`); push blocked (403); apply `voix-erp-documentation-pass.patch` with `git am`; close issue #141.
- App: https://voix-erp.vercel.app · API: https://voix-erp.onrender.com
- Do not save a filled-in copy of the email (with passwords) to Git, Drive or Dropbox — passwords are entered at send time from the password manager.
