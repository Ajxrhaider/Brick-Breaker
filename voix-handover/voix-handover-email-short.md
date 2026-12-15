# Voix Networks — short handover email (draft)

Prepared 2026-12-15. Fill the [bracketed] places before sending. Plain text, ready to paste into Gmail.

---

**Subject:** Voix Networks — end-of-year handover

Hi [Name],

My handover is done. Everything for the end-of-year project with Voix Networks is in the Google Drive folder **"Voix — Meet the team"** — this is a short summary; the full detail is in **voix-handover-email.md** in the same folder.

**Website — voix-networks.net**
The full Company Profile is live on the Our Team page: https://voix-networks.net/?page_id=964 (cover, who we are, vision & mission, services, design approach, our work, clients, our team, strategic goals, contact). It runs on the **voix-company-profile** plugin, so nothing needs to be rebuilt in Elementor.

**Voix ERP**
The codebase is documented: a README guide, a header on every source file and a comment on every function, route and test helper — commit `aecc7661` on branch `arena/7c4e9b2a-voix-erp`. GitHub rejected the push (permissions), so the change is also in `voix-erp-documentation-pass.patch` (apply with `git am`); issue #141 can be closed. Before real data goes in, move the Render API to a paid instance and attach a disk — `render-persistence-steps.md`.

**Accounts and operations**
Usernames, roles and the password table are in `voix-handover-email.md` — please have everyone change their password at first sign-in. The VOIX NETWORKS QUERY tracker, the Google Sheets automations, the Subscriber Agreement form and the monitoring/WhatsApp tools are described in the same document.

I am available until [date] to walk through anything.

Kind regards,

Inimfon-Abasi Ekpenyong
[role] · Voix Networks Ltd
[phone] · [e-mail]
