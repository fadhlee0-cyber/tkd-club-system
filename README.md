# TKD CLUB SYSTEM

Web app starter for a Taekwondo club, using React + Vite + Supabase and Cloudflare Pages.

## What's included
- Responsive web-app shell, mobile navigation and PWA manifest.
- Supabase email/password authentication and role-aware navigation.
- Roles: admin, coach, parent, athlete. Public registration cannot create an admin.
- Supabase schema for clubs, profiles, students, coaches/classes, attendance, fee plans, invoices, payments/receipts, events, event entries, grading, announcements and expenses.
- Row Level Security policies for club boundaries and parent/coach/student access.
- Dashboard, athlete directory, attendance and invoice list views.
- Cloudflare Pages configuration and environment-variable template.

## Important scope note
This is a deployable foundation, not a fully finished GoGym4U-equivalent product. The navigation includes the requested modules, but several advanced modules still need their CRUD screens and workflows connected. QR camera scanning, PDF invoice/receipt generation, WhatsApp automation, payment gateway, bracket generator, medal/ID-card rendering and push notifications are not represented as completed integrations in this first code package. They require additional implementation and, for third-party messaging/payments, provider credentials. No live Cloudflare or Supabase project is created by this source package.

## Run locally
1. Install Node.js 20+.
2. Copy `.env.example` to `.env` and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
3. Install dependencies: `npm install`
4. Run: `npm run dev`
5. Production build: `npm run build`

## Supabase setup
1. Create a Supabase project.
2. Open SQL Editor and run `supabase/schema.sql`.
3. Enable Email auth. For initial setup, create the owner account via normal sign-up.
4. In SQL Editor, insert the club and update the owner's profile as described at the end of `schema.sql`.
5. For every later profile, set `club_id` to the club UUID. Assign students' `parent_id`, `profile_id`, and `coach_id` as appropriate.
6. Never put the Supabase `service_role` key in this frontend. Only the publishable/anon key belongs in Vite environment variables.

## Cloudflare Pages
- Build command: `npm run build`
- Build output directory: `dist`
- Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` as Pages environment variables for Production and Preview.
- Deploy the Git repository to Cloudflare Pages. `wrangler.toml` is included for Pages configuration.
- For SPA routing, Vite's default fallback serves `index.html`.

## Roles and account linking
- Public signup roles are parent (default), coach or athlete. Admin can only be assigned by the owner through a trusted SQL/admin workflow.
- Parent access is limited by `students.parent_id = auth.uid()`.
- Athlete access is limited by `students.profile_id = auth.uid()`.
- Coach access is limited to students assigned with `students.coach_id = auth.uid()`.
- Admin access is limited to records sharing the admin's `club_id`.
- Set `club_id` on profiles before they can access club-scoped records.

## Financial workflow design
- Create invoice records with a unique invoice number per club.
- Record one or more payments against an invoice.
- Update `amount_paid` and `status` on the invoice after each payment. Use a trusted database function/Edge Function for production so invoice totals cannot be forged by a client.
- Receipt numbers must be unique per club.
- Payment method is manual (cash, bank transfer, QR transfer, etc.) in this starter. Online payment collection is not connected.

## Production hardening before real member data
- Add database functions/Edge Functions for invoice creation, payment posting, receipt numbering, QR check-in and scheduled due reminders.
- Add audit logs, password reset UX, email verification UX, account linking/invitation flow, data retention and backups.
- Validate all RLS policies against separate test accounts for each role.
- Add file storage buckets with strict policies for avatars, club logos and payment evidence.
- Add PDF templates and a secure WhatsApp Business API provider integration.
- Review privacy notices and obtain parent/guardian consent before storing minors' personal data.
