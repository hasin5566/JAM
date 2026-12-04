# JEM website + admin CMS (deployable MVP)

A responsive public website for JEM Garment Tags & Labels with a PostgreSQL-backed admin panel. This is a real deployable application scaffold, **not a hosted website and not a third-party security audit**.

## Included
- Responsive navy / orange / cream brand site and product cards
- Public settings loaded from PostgreSQL
- Admin login with bcrypt password hashing, session cookie flags, login rate limit, Helmet CSP
- CSRF token protection for authenticated mutation routes
- Owner can create additional admin accounts
- Edit site brand, tagline, hero copy, location, phone, email, about text, product list, and HTTPS banner image URL
- Password change and optional TOTP authenticator-code support (TOTP verification is wired if an admin's `totp_enabled` and `totp_secret` are set in DB; setup UI is not included)
- Render blueprint and SQL schema

## Deploy on Render
1. Create a private GitHub repository and upload/extract this project.
2. In Render, create a Blueprint from that repository and review `render.yaml` and the current plans/pricing.
3. Set `OWNER_EMAIL` and a strong unique `OWNER_PASSWORD` (minimum recommended 16+ characters) in the Render service environment. Never commit `.env` or credentials.
4. Render supplies `DATABASE_URL`; set `SESSION_SECRET` to a long random secret if not auto-generated. Set `PGSSL=true` for hosted PostgreSQL SSL.
5. Deploy. Open `/admin`, sign in, edit settings and save.
6. After first deployment, rotate the owner password from the admin panel. Keep credentials in a password manager.

## Local run
- Node.js 20+
- PostgreSQL database
- Copy `.env.example` to `.env`, fill values, and load environment variables (for example with `dotenv` locally, or export them in shell; dotenv is intentionally not a dependency).
- `npm install && npm start`

## Important limitations / production checklist
- This ZIP does not deploy itself; you must connect a repository and hosting/database account.
- No email delivery, password-reset workflow, admin invitation email, image upload/storage, contact-form backend, audit log, or TOTP enrollment UI. Banner is an HTTPS URL only.
- Add a reviewed password-reset process, audit logging, backups/restore testing, monitoring, and security review before handling sensitive or high-volume business data.
- Render plan names/prices and free-tier availability can change; verify them in your account before deployment.
- Admin creation is Owner-only. Temporary credentials should be delivered privately; the new admin should change the password promptly.
- Do not expose the database publicly. Use provider-managed TLS and least-privilege credentials.
