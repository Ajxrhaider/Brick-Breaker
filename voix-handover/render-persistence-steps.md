# Voix ERP — how to keep data on Render (persistent disk)

_Checked against Render's docs and pricing page, 2026-12-15._

## The short answer

**A free Render web service cannot attach a persistent disk.** Render's docs: _paid_ services can preserve local filesystem changes by attaching a persistent disk, but _Free_ web services cannot. A free instance also spins down after 15 minutes without traffic and loses all local files on spin-down, restart or redeploy. The Voix ERP API stores everything in one SQLite file, so on the free tier the data is a demo only.

To stop losing data on deploy, you need **two changes on the API service**:

1. Change its compute plan from **Free** to a paid instance — cheapest is **0.5c-512mb (Starter), $7/month**.
2. Attach a **persistent disk** and point `DB_PATH` at it.

Cost: **$7/month compute + $0.25 per GB per month** for the disk. A 1 GB disk makes it about **$7.25/month**. (The Hobby workspace plan at $0/month is fine; the workspace plan does not remove Free-instance limits — the service's own compute plan does.)

---

## Steps in the Render Dashboard

1. **Open the API service** — dashboard.render.com → **voix-erp** service (the one that runs the Node API, not the static/Vercel front end; its URL is `https://voix-erp.onrender.com` unless you renamed it).
2. **Upgrade the compute plan** — service → **Settings → Compute** (or **Compute** page) → **Edit** → choose **0.5c-512mb — $7/month** (_Starter_) → Save. The change takes effect after the next successful deploy; Render starts that deploy for you.
3. **Add the disk** — service → **Disks** → **Add disk**:
   - **Mount path:** `/var/data` (absolute; do not use `/opt/render/project/src` or anything inside the app folder).
   - **Size:** `1` GB (minimum; you can increase it later, you cannot shrink it).
   - Add disk. Render triggers a redeploy and the disk is live when that deploy finishes.
4. **Set the environment variables** — service → **Environment** → edit:

   | Variable | Value | Notes |
   |---|---|---|
   | `DB_PATH` | `/var/data/voix_erp_production.db` | The SQLite file now lives on the disk. |
   | `NODE_ENV` | `production` | Turns on the stricter start-up checks and HSTS. |
   | `JWT_SECRET` | (long random string) | Required in production; keep it unique to this service. |
   | `FRONTEND_URL` | `https://voix-erp.vercel.app` | CORS allowlist for the Vercel front end. |
   | `INITIAL_ADMIN_PASSWORD` | (strong, unique) | Only used when the database on the disk is empty (first boot). Remove or rotate afterwards. |
   | `TRUST_PROXY_HOPS` | `1` | Matches Render's single reverse proxy so login throttling sees the real IP. |
   | `BACKUP_DIR` | `/var/data/backups` | Daily AES-256-GCM backup snapshots by the app. |
   | `BACKUP_ENCRYPTION_KEY` | (32-byte base64 or 64-char hex) | Generate with `openssl rand -base64 32`. Store a copy **outside** Render. |
   | `BACKUP_RETENTION_DAYS` | `30` | Optional; clamped to 1–3650, default 30. |
   | `ENABLE_TEST_DATA_RESET` | `false` | Turn off the test-data wipe on a real-data instance. |

   Save — Render redeploys again.
5. **Check it came up** — open `https://voix-erp.onrender.com/health` and `https://voix-erp.onrender.com/health/ready`; both should return 200. If `/health/ready` returns 503, the disk path or `DB_PATH` is wrong (see the service logs).
6. **Test that data survives** — sign in to the app, add a throwaway record (e.g. a ticket or customer), then on Render click **Manual Deploy → Deploy latest commit** (or **Restart service**). Wait for it to come back, sign in and confirm the record is still there. Delete the test record afterwards.
7. **Make a backup and take one copy off Render** — with a paid service you also get **Shell** access (free services do not). Open the service **Shell** and copy a backup out, e.g. `scp` or `wormhole send /var/data/backups/<file>.enc`, or download it from the Shell. Keep the encrypted file and `BACKUP_ENCRYPTION_KEY` in separate places. The app itself does not upload backups anywhere.

---

## Things that change once a disk is attached

- **Only `/var/data` persists** — everything else on the server filesystem is still wiped on each deploy. Keep `DB_PATH` and `BACKUP_DIR` under `/var/data`.
- **Brief downtime on each deploy.** Render stops the old instance before starting the new one so two versions never write to the same database at once (a few seconds of unavailability).
- **One instance only** — a service with a disk cannot be scaled to more than one instance.
- **Disk size can grow but not shrink** — start at 1 GB.
- **Render takes a daily disk snapshot, kept 7 days** (Disk page → restore). Render recommends **not** restoring a disk snapshot as the recovery method for a custom database — use the app's encrypted daily backups (`npm run backup:decrypt -- <file.db.enc> <restored.db>`) instead.
- **Free-instance extras disappear**: the service no longer spins down after 15 minutes and is no longer capped by the 750 free instance hours — that is what the $7/month pays for.

---

## If the free tier currently holds data you want to keep

Changing the plan redeploys the service and **the old ephemeral database is lost**. A free service has no Shell/SSH, so you cannot copy the database file out directly. Before upgrading:

1. Sign in and use the module **CSV exports / Print → Save as PDF** to pull out what you need (Management figures, CRM profiles, accounting ledger, tickets, inventory).
2. Customers can be re-imported later through **CRM Profiles → Import legacy sheets**.
3. If the data is only test/demo data, skip this — start clean on the disk.

---

## If you decide to stay on the free tier

- Treat it strictly as a demo/test system; tell users data can vanish at any time.
- Do not put real customer or payment data in it.
- Render's free Postgres is not a quick fix: the app is built on SQLite (`better-sqlite3`) and has no Postgres adapter, and free Render Postgres databases expire after 30 days anyway.
- Moving the API to a host with a volume (a VPS, Fly.io, Railway) or to an office server would also keep the SQLite file, with the same `DB_PATH` / `BACKUP_DIR` settings.

---

## Quick sanity checklist after the change

- [ ] Service compute plan shows **0.5c-512mb** (not Free)
- [ ] Disk attached at `/var/data`, size 1 GB
- [ ] `DB_PATH=/var/data/voix_erp_production.db`
- [ ] `BACKUP_DIR` + `BACKUP_ENCRYPTION_KEY` set, key stored off Render
- [ ] `/health` and `/health/ready` return 200
- [ ] Record added before a redeploy is still there after
- [ ] `ENABLE_TEST_DATA_RESET=false`
- [ ] A backup file exists in `/var/data/backups` and a copy has been taken off Render
