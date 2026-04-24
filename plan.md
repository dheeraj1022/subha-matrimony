# Matrimony Website — Implementation Plan

## Context
Building a clean, modern matrimony/matchmaking platform from scratch. The primary workflow is **admin-first**: admins manage profiles, send invite links, and email members. Members register via invite, create profiles, and browse matches. Stack: Next.js 14 (App Router) + Tailwind CSS + Supabase (auth, DB, storage) + Resend (email).

---

## Tech Stack
- **Framework**: Next.js 14+ with App Router, TypeScript
- **Styling**: Tailwind CSS
- **Backend/DB**: Supabase (PostgreSQL + Auth + Storage)
- **Email**: Resend API
- **Forms**: react-hook-form + Zod
- **Icons**: lucide-react

---

## Database Schema

### Tables
- **`profiles`** — full matrimony profile (name, gender, DOB, religion, caste, education, occupation, income, city, state, bio, height, marital_status, is_active, is_claimed, user_id FK)
- **`profile_photos`** — photos per profile (storage_path, is_primary, sort_order)
- **`invite_tokens`** — (token_hash, email, profile_id FK, created_by, used_at, expires_at)
- **`user_roles`** — (user_id, role: 'admin' | 'member')
- **`email_logs`** — (subject, body_html, recipient_type, recipient_ids, resend_id)

### Key Details
- `profiles.user_id` is NULL until a member claims it via invite
- Token security: store SHA-256 hash only, send raw token in URL
- Invite expiry: 7 days
- Storage bucket: `profile-photos` (private, signed URLs, 5MB limit, WebP conversion via `sharp`)
- `is_admin()` SQL function used in all RLS policies
- Role injected into JWT via Supabase Auth Hook → middleware reads JWT, no DB call per request

---

## Routes

### Public
| Route | Purpose |
|---|---|
| `/` | Landing page with Sign In CTA |
| `/login` | Email + password login |
| `/register?token=<raw>` | Register via invite token |

### Member (`/dashboard`, `/profile`, `/browse`)
| Route | Purpose |
|---|---|
| `/dashboard` | Own profile summary + suggested matches |
| `/profile` | Read own profile |
| `/profile/edit` | Edit own profile (ProfileForm, pre-filled) |
| `/browse` | Filter & search all active profiles (URL params for filters) |

### Admin (`/admin/*`)
| Route | Purpose |
|---|---|
| `/admin/dashboard` | Stats: total profiles, pending invites, emails sent |
| `/admin/profiles` | Table: all profiles, search, CRUD actions |
| `/admin/profiles/new` | Admin creates a new profile |
| `/admin/profiles/[id]/edit` | Admin edits any profile |
| `/admin/invites` | Manage invite links (generate, resend, revoke) |
| `/admin/email` | Compose & send emails to all/specific members |

### API Routes
| Route | Method | Purpose |
|---|---|---|
| `/api/invites/generate` | POST | Admin: create token hash, store, send invite email |
| `/api/invites/validate` | GET | Public: hash incoming token, check expiry/used_at |
| `/api/email/send` | POST | Admin: fetch recipient emails, call Resend, log |
| `/api/profiles/[id]/photos` | POST/DELETE | Upload/remove photo in Supabase Storage |

---

## Key Components
- **`ProfileForm`** — shared create/edit form, multi-step tabs, react-hook-form + Zod, used by admin and member
- **`PhotoUploader`** — drag-drop, preview, mark primary, max 6 photos, calls `/api/profiles/[id]/photos`
- **`FilterPanel`** — age range, gender, religion, marital status → writes to URL params
- **`ProfileGrid`** — responsive 3-col grid of ProfileCards, skeleton loaders
- **`InviteForm`** — modal: email + optional profile link → calls `/api/invites/generate`
- **`EmailComposer`** — recipient selector + subject + rich text editor → calls `/api/email/send`
- **`AdminSidebar`** / **`UserNav`** — layout shells with role-appropriate navigation

---

## Supabase Client Strategy
- `lib/supabase/client.ts` — browser client (`createBrowserClient`) for React hooks
- `lib/supabase/server.ts` — server client (`createServerClient`) for Server Components & Route Handlers
- `lib/supabase/admin.ts` — service-role client (bypasses RLS) for invite validation & admin ops

---

## Implementation Sequence

### Phase 1 — Foundation
1. `create-next-app` with TypeScript, Tailwind, App Router, src dir
2. Install deps: `@supabase/ssr`, `resend`, `react-hook-form`, `zod`, `@hookform/resolvers`, `lucide-react`, `sharp`
3. Run Supabase migrations (schema → RLS → seed admin)
4. Set up Storage bucket
5. Create Supabase clients + middleware + TypeScript types

### Phase 2 — Auth Flow
6. Landing page + PublicHeader
7. Login page + LoginForm
8. `/api/invites/validate` route
9. Register page + RegisterForm (reads token from URL)
10. `/api/invites/generate` route + Resend invite email
11. Test full invite → register → login flow

### Phase 3 — Admin Core
12. AdminSidebar + admin layout
13. Admin dashboard (StatsCards)
14. ProfileForm component (all fields, Zod validation)
15. `/admin/profiles/new` page
16. PhotoUploader + `/api/profiles/[id]/photos`
17. `/admin/profiles` list (Table, search, pagination)
18. `/admin/profiles/[id]/edit`
19. Delete/deactivate actions
20. InviteForm + InviteTable + `/admin/invites` page
21. EmailComposer + `/api/email/send` + `/admin/email` page

### Phase 4 — Member Area
22. UserNav + user layout
23. `/dashboard` page
24. `/profile` (ProfileDetail view)
25. `/profile/edit` (ProfileForm pre-filled, own profile only)
26. FilterPanel + ProfileGrid + `/browse` (URL-param filters, `.range()` pagination)

### Phase 5 — Polish
27. Real DB stats on admin dashboard
28. Toast notifications throughout
29. Loading skeletons everywhere
30. Mobile responsiveness pass
31. `next.config.ts` image domain config, metadata, favicon
32. RLS policy audit

---

## Environment Variables
```
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY      # server-only
RESEND_API_KEY
RESEND_FROM_EMAIL
NEXT_PUBLIC_BASE_URL
```

---

## Verification
- Full invite flow: admin generates link → email arrives → user registers → profile linked → login redirects to `/dashboard`
- Admin CRUD: create profile with photos → edit → deactivate → delete
- Browse: filters update URL params → server re-queries → results update
- Email: compose → send to all → check email_logs table + Resend dashboard
- RLS: test that a member cannot read `invite_tokens` or `email_logs` directly
