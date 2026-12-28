# Alex 613 Ride — Setup Guide

This guide takes the project from source code to a fully working website with
a live booking backend and a private dashboard. Total time: roughly 20–30
minutes.

---

## 1. Prerequisites

- Node.js 20+ and npm
- A free [Supabase](https://supabase.com) account (the backend: database,
  authentication, row-level security)

---

## 2. Create the Supabase project

1. Go to supabase.com → **New project**.
2. Name it (e.g. `alex-613-ride`), choose a region close to Ontario
   (e.g. `us-east-1` or `ca-central-1` if available), and set a strong
   database password.
3. When the project is ready, open **Project Settings → API** and keep the
   two public values handy:
   - **Project URL** → `VITE_SUPABASE_URL`
   - **anon / publishable key** → `VITE_SUPABASE_ANON_KEY`

   ⚠️ Never use the **service-role** key in the frontend. It stays server-side
   only (the edge function gets it automatically from Supabase).

---

## 3. Run the database migrations

Open the Supabase dashboard → **SQL Editor** → *New query*. Paste and run the
four migration files **in this exact order** (each is in
`supabase/migrations/`):

| Order | File | What it creates |
| --- | --- | --- |
| 1 | `0001_core_schema.sql` | Tables: customers, bookings, booking_activity, services, website_settings, pricing, availability, admin_profiles + constraints, indexes, triggers |
| 2 | `0002_security_functions.sql` | `is_admin()`, booking-reference generator, the public `submit_booking_request()` RPC (validation + rate limiting), admin `update_booking_status()` RPC |
| 3 | `0003_rls_policies.sql` | Row Level Security: anonymous visitors can only *create* bookings via the RPC; admins get full access; public website content is readable |
| 4 | `0004_seed_content.sql` | Default website content (hero copy, service areas, FAQ, five services) — all editable later in the dashboard |

After step 4, the **website_settings** row exists but contact phone/email are
intentionally empty — Alexander fills them in himself in the dashboard so
nothing is published on his behalf before he approves it.

---

## 4. Lock down authentication

**Disable public sign-ups** (mandatory — admin accounts must not be
self-serviceable):

- Dashboard → **Authentication → Providers → Email** → turn **OFF** "Allow
  new users to sign up". Save.

**Optional — password reset emails:** Dashboard → **Authentication → SMTP**
→ enter your SMTP credentials. Without this, password reset emails aren't
delivered (the dashboard shows an honest note about it).

---

## 5. Create the first administrator account

1. Dashboard → **Authentication → Users → Add user**.
   - Email + a strong temporary password, tick **Auto-confirm user**.
   - Copy the new user's **UUID**.
2. SQL Editor → run, with your values:

   ```sql
   insert into public.admin_profiles (id, display_name, email)
   values ('PASTE-USER-UUID-HERE', 'Alexander', 'you@example.com');
   ```

That row is the entire access model: a signed-in user is an administrator
**only** while a matching `admin_profiles` row exists — and every database
query re-checks it through row-level security (`is_admin()`), not just the UI.

To grant another admin later: repeat from the dashboard (their session picks
it up on next sign-in). To revoke access: delete their `admin_profiles` row
and optionally delete the auth user.

---

## 6. Connect the app

```bash
cd alex-613-ride
cp .env.example .env.local
```

Fill in:

```ini
VITE_SUPABASE_URL=https://YOUR-PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR-ANON-KEY
```

Install and run:

```bash
npm install
npm run dev          # development at http://localhost:5173
```

Sign in at **/admin/login** with the credentials from step 5.

Production build:

```bash
npm run build        # outputs dist/
npm run preview      # serve the production build locally
```

---

## 7. Deploying the public site

The build in `dist/` is a standard single-page app. Any static host works —
configure a rewrite so all paths serve `index.html`:

- **Netlify**: redirect rule `/* → /index.html` (200)
- **Vercel**: automatic for Vite projects
- **Nginx**: `try_files $uri /index.html;`

**Without SPA rewrites** (plain file server, GitHub Pages…):

```bash
VITE_HASH_ROUTING=1 npm run build:static
```

This produces `dist-static/` using hash-based routing — deploy that folder
as-is (it is also included in this delivery, prebuilt, so you can preview the
site by serving the folder with any static file server).

Supabase URL and anon key are embedded in the client bundle by design —
they are public values protected by row-level security, not secrets.

---

## 8. Email notifications (optional)

When configured, Alexander gets an email for every new ride request. Until
configured, nothing pretends to send: new requests simply appear in the
dashboard.

1. Create a free [Resend](https://resend.com) account and API key.
2. From the project root:

   ```bash
   supabase functions deploy booking-notification
   supabase secrets set RESEND_API_KEY=re_xxxxxxxx
   # optional: RESEND_FROM_EMAIL="Alex 613 Ride <rides@yourdomain.ca>"
   ```

3. Dashboard → **Integrations → Database Webhooks** → create a webhook on
   `insert` of `public.bookings`, HTTP POST to:
   `https://YOUR-PROJECT.supabase.co/functions/v1/booking-notification`
   (Supabase adds the authorization header for you when you pick the
   function, or use the service-role key as bearer).

4. Set Alexander's email in **Admin → Website → Public contact details** —
   the function reads the recipient from `website_settings.contact_email`.

Resend's free tier requires verifying a sending domain; `onboarding@resend.dev`
works for testing only.

---

## 9. Operating the platform (owner cheat-sheet)

| Task | Where |
| --- | --- |
| Review new requests | **Admin → Bookings** (pending rows are marked with an amber dot) |
| Confirm a ride | Booking detail → **Update status** → `Confirmed` (records history) |
| Record the agreed fare | Booking detail → **Internal notes** |
| Suspend requests temporarily (holiday, illness) | **Admin → Availability** → toggle "Requests suspended" |
| Block specific dates | **Admin → Availability** → "Marked-unavailable dates" |
| Edit website text, service areas, FAQ | **Admin → Website** |
| Publish indicative prices | **Admin → Pricing** (empty by default → site shows "Request a quote") |
| Manage your password | **Admin → Account** |

Status lifecycle: `Pending → Contacted → Confirmed → Completed`, with
`Cancelled` available at any point. Every transition writes an immutable
entry to the booking's activity history; the first entry ("Request submitted
through the website") is written automatically on submission.

---

## 10. Security model (reference)

- **Anonymous visitors** can do exactly one write operation: call
  `submit_booking_request()`, a `SECURITY DEFINER` function that validates
  every field server-side (types, lengths, past dates, airport⇒flight number,
  return-journey consistency), normalizes the phone number, upserts the
  customer, rate-limits (max 3 requests/hour/phone), and honours the
  suspension toggle. They can **never** read bookings, customers or activity.
- **Administrators** are authenticated users with an `admin_profiles` row;
  RLS policies on every table call `is_admin()` server-side. Deleting a
  profile revokes access everywhere instantly, even mid-session.
- **Public content** (settings, active services, active pricing, blocked
  dates) is world-readable by policy — it drives the public site.
- The service-role key exists only inside the Supabase edge function runtime.

---

## 11. Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| Booking form shows "Online requests aren't active yet" | `.env.local` missing or wrong values; restart `npm run dev` after editing |
| Admin login works but "Not an administrator account" | The signed-in auth user has no `admin_profiles` row — run the insert from step 5 |
| Password reset email never arrives | SMTP not configured in Supabase (step 4) |
| Booking submission error `BOOKINGS_SUSPENDED` | Owner switched requests off in **Admin → Availability** |
| Insert into `website_settings` fails | The seed migration already created the singleton row — use the dashboard instead |
