Project summary: OintmentPro (appointment booking system)
What it is
OintmentPro is a web app for scheduling professional sessions (“ointments” / appointments): clients pick who, what service, and when; professionals manage profile, availability, and booking status (pending → confirmed/cancelled/completed). It targets doctors, tutors, and consultants, with roles client vs professional.

Purpose & users
Audience	Main actions
Clients
Sign up / log in, filter professionals (specialty, service, date), view open slots, create bookings, view and cancel bookings.
Professionals
Sign up / log in, set type (doctor/tutor/consultant), specialty, bio, hourly rate; add/remove time slots tied to duration from a chosen service; confirm/decline/complete client bookings.
Support content is surfaced through a small Help widget (FAQ-style).

Technology stack
Layer	Choices
Frontend
React 18, TypeScript, Vite, Tailwind CSS, Lucide React icons. Shared UI patterns via src/index.css (ui-* classes). Plus Jakarta Sans (Google Fonts).
Backend
Node.js, Express, TypeScript, JWT (jsonwebtoken), bcryptjs for passwords.
Database
MongoDB with Mongoose (documents: users, professionals, services, time slots, bookings).
Alternative UI
Vanilla HTML/CSS/JS in vanilla/ — copied to public/vanilla at build time for static hosting alongside the SPA.
Deploy
Vercel-oriented: vercel.json, api/index.ts exposes the Express app as a serverless handler; server/config/db.ts uses a cached mongoose connection for cold starts; CORS configurable via env.
There is legacy Supabase-related material in the repo (e.g. src/lib/supabase.ts, migrations); the running stack described above is MongoDB + Express, not Supabase as the primary API.

Architecture (high level)
Browser (React SPA at /)
    → fetch /api/*  (dev: Vite proxies to Express on PORT, often 5000)
Express app (server/app.ts)
    → warmup: connect MongoDB + seed/backfill core services when needed
    → /api/auth, /api/professionals, /api/services, /api/time-slots, /api/bookings
MongoDB
    → Users, Professionals, Services, TimeSlots, Bookings
Vanilla demo: /vanilla (dev via Express static; prod copied to dist from public/)
Single-page app: After login, either ClientDashboard or ProfessionalDashboard depending on user.role.
REST API under /api with Bearer token auth on protected routes.
Data model (conceptual)
User — email, password hash, full name, role (client | professional).
Professional — linked to User; type (doctor/tutor/consultant), specialty, bio, hourly rate, ratings metadata.
Service — name, category, duration, price, providerType (doctor/tutor/consultant/any), active flag.
TimeSlot — professional, start/end, availability flag (booked slots marked unavailable).
Booking — client, professional, service, slot, status, notes, total amount.
Server startup logic can ensure core catalog services exist and backfill missing providerType on older service documents.

Main API routes (logical)
Area	Examples
Auth
Register, login, /me.
Professionals
List (filters), specialties, /my-profile GET/PUT for logged-in professional.
Services
List with filters (isActive, providerType, etc.).
Time slots
By professional + optional date/availability; create/update/delete for professionals.
Bookings
Client: create, my bookings, cancel; Professional: list incoming, update status.
Health check: GET /api/health.

Frontend structure (src/)
Area	Role
main.tsx / App.tsx
Shell, auth loading state, routes between Auth and role dashboards.
contexts/AuthContext.tsx
Token in localStorage, login/register/logout, profile.
lib/api.ts
Typed fetch client; builds query strings safely for services/professionals/slots.
components/Auth.tsx
Login / registration (including professional subtype).
components/Header.tsx
Brand bar, user, sign out.
components/ClientDashboard.tsx
Browse filters, professional cards, slots, booking modal, my bookings.
components/ProfessionalDashboard.tsx
Profile tab, availability (service/date/time → slot), bookings tab with actions.
components/SupportChat.tsx
Floating help FAQs.
Design direction: Light, product-style UI — brand indigo, slate neutrals, cards, tabs, consistent form controls (ui-input, ui-btn-*, ui-card, ui-tab).

Scripts & tooling (package.json)
Script	Purpose
npm run dev
Vite dev server only (frontend).
npm run server
Express API with tsx + nodemon (TS on the fly).
npm run dev:full
API + Vite together (proxy /api to backend).
npm run build
sync:vanilla → vite build (outputs dist/, includes public/vanilla).
npm run build:server
Compile server TS (tsconfig.server.json) for Node npm start style deploys.
npm run seed
One-off Mongo seed script (destructive reset in original design — check server/seed.ts before use).
npm start
Runs compiled server from dist/ (requires build:server first).
Configuration & environment
Typical .env (see .env.example):

MONGODB_URI — required for API + DB.
JWT_SECRET — sign tokens (use a strong secret in production).
PORT — API port (default 5000 locally).
CORS_ORIGIN — optional; tighten for production.
VITE_API_URL — optional; defaults to /api (same origin). Set full URL only if the API is on another host.
.gitignore excludes node_modules, dist, .env, etc.

Deployment notes (Vercel-oriented)
Build: npm run build produces static dist/ + api/index.ts targets the Express app for /api rewrites in vercel.json.
MongoDB: Must be reachable from the internet (e.g. MongoDB Atlas); a laptop-only URI will fail on Vercel.
Environment: Set MONGODB_URI, JWT_SECRET, and optionally CORS_ORIGIN on the Vercel project.
Repository & workflow
Remote example: https://github.com/ankur-argho/project4th — main tracks this codebase; git push updates GitHub after git add / git commit.
Known behaviors / fixes over time
Professional profile update was broken when Promise.all referenced profile data before it existed; fixed by sequential fetch of profile then services.
Service dropdown issues were addressed with correct query params (no "undefined" in URLs), fallback professional type, &lt;option&gt; styling on dark/select, and clearer empty-state messaging.
Filter by service on the client dashboard depends on prof.services when the API exposes it; if professionals are not populated with services, filtering by service may need a follow-up API or client-side mapping by professional type vs service providerType (already used elsewhere in the app for service lists).
Bottom line
The project is a full-stack, role-based booking system: React + TS UI, Express + TS + Mongoose API, MongoDB persistence, JWT auth, optional vanilla client for demos or coursework, Vercel-shaped deployment with a serverless API entry and static SPA build, wrapped in a consistent, modern UI and documented env setup.
