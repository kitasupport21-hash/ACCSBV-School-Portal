# ACCSBV School Portal

A mobile-first school learning portal for ACCSBV Jhilmil Colony (Classes 6–12).

## Live routes

- Student website: https://accsbv-school-portal.nexora-digital-hq-2026.workers.dev/
- Private admin portal: https://accsbv-school-portal.nexora-digital-hq-2026.workers.dev/owner-portal

There is no public dashboard link on the student page. Admin access is protected by server-side signed sessions and the admin account table. The URL is not intended to be the only security control.

## Website features

- Student sign-in by school ID and password.
- Students see only their own class.
- Hindi / English interface toggle.
- Published subjects, chapters, bilingual chapter content, study resources and source links.
- Question papers and answer keys are shown to students only when an admin marks them verified and published.
- Online presence uses a heartbeat and reports students seen within the last five minutes.

## Private dashboard

- Overview: student totals, active accounts, total logins, currently online students, recent login activity.
- Student account creation, editing, enabling/disabling and password reset.
- Subject management for Classes 6–12.
- Chapter management with bilingual titles and content.
- Study-resource management: notes, question papers, answer keys, worksheets and other material; source verification and publication controls.

## Required Cloudflare secrets

The Worker must have these two secrets before the first admin can be created:

1. `BOOTSTRAP_TOKEN` — a one-time high-entropy setup key.
2. `AUTH_SECRET` — a separate random secret of at least 32 characters used to sign login sessions.

Add them at **Cloudflare Dashboard → Workers & Pages → accsbv-school-portal → Settings → Variables and Secrets → Add → Secret**. Do not put either value in GitHub, D1, chat messages or browser code. After the first admin is created, remove `BOOTSTRAP_TOKEN`; keep `AUTH_SECRET`.

The initial admin login ID is `owner`. Create the admin password on the private portal after the secrets have been configured.

## Database

The Worker uses the dedicated D1 database binding named `DB`:

- students
- admin_users
- auth_sessions
- login_events
- subjects
- chapters
- study_resources
- site_settings

The Worker expects bilingual description fields on subjects and bilingual content fields on study resources; these columns were added to the D1 database.

## Content quality

No sample student accounts, fabricated CBSE papers or unverified answer keys are seeded. Admins should publish previous-year papers only after checking the source and answers. Official CBSE board papers apply to the relevant board-exam classes; school-level practice material for other classes should be labelled accurately.
