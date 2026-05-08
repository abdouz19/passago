# PASSAGO
## PEER-TO-PEER DELIVERY MARKETPLACE
### Spec-Driven Development Kit

Complete /speckit prompts for building a traveler-powered delivery platform

| | |
|---|---|
| **Platform** | Passago — P2P delivery via travelers (two-sided marketplace) |
| **Model** | Travelers carry items for Senders in exchange for a reward |
| **Phases** | 7 development phases, 18+ feature modules, 54+ /speckit commands |
| **Stack** | Flutter, NestJS, PostgreSQL/Supabase, Redis, Stripe, FCM |
| **Version** | 1.0 — May 2026 |

---

## Table of Contents

- Phase 0: Project Constitution
- Phase 1: Auth & Identity Verification
- Phase 2: Marketplace — Trips & Requests
- Phase 3: Deal Flow & In-App Chat
- Phase 4: Payments & Escrow
- Phase 5: Ratings, Reports & Notifications
- Phase 6: Admin Dashboard
- Phase 7: Polish & Launch
- Appendix A: Design System
- Appendix B: Quality Gate Checklists

---

---

# PHASE 0 — PROJECT CONSTITUTION

---

## Phase 0: Project Constitution

---

### /speckit.constitution  Passago Governing Principles

Create governing principles for a peer-to-peer delivery marketplace:

```
PROJECT IDENTITY:
- Codename: "passago"
- Mission: Turn every traveler into a trusted courier
- Model: Two-sided marketplace (Senders need items delivered, Travelers carry them)
- Trust layer: manual identity verification before any transaction is allowed
- Core value: cheaper than couriers, faster than postal, built on verified identity

ARCHITECTURE:
- Monolithic NestJS backend with well-separated modules (not microservices — free-tier hosting)
- REST for all CRUD + auth operations
- WebSocket (Socket.io) for real-time deal chat only
- Supabase PostgreSQL as primary database
- Upstash Redis for OTP TTL, rate limiting, token blacklist, session cache
- Supabase Storage (private bucket) for all user-uploaded documents and item photos
- FCM for push notifications (deal events, verification results, messages)
- Stripe PaymentIntents for escrow — no custom wallet, no ledger complexity in phase 1

TECH STACK (LOCKED):
- Mobile App: Flutter (BLoC state management, GetIt DI, GoRouter navigation, MVVM)
- Admin Dashboard: React.js (Redux, React Query, Recharts for charts)
- Backend: NestJS (TypeScript strict, class-validator, Prisma ORM)
- Database: PostgreSQL via Supabase (free tier — stay under 500MB)
- Cache: Upstash Redis (free tier)
- Storage: Supabase Storage (free tier — 1GB), private bucket, presigned URLs 15min expiry
- Auth: JWT access tokens (15min) + refresh tokens (30 days), stored in secure storage
- Payments: Stripe PaymentIntents (escrow hold → release or refund)
- Push: Firebase Cloud Messaging (FCM) — free
- Maps: Google Maps Platform (Places API for city autocomplete — $200/mo free credit)
- Email: SendGrid (free tier — 100 emails/day, OTP + notifications)
- Face Verification: Manual admin review — no automated AI, no third-party biometric service

CODE QUALITY:
- TypeScript strict mode, class-validator on all DTOs, Zod schemas for shared types
- No any types. Explicit return types on all service methods.
- Max 60 lines per function. Single responsibility per service method.
- Prisma for all DB access — no raw SQL except for complex reporting queries

PERFORMANCE TARGETS:
- API responses: <300ms p95 for standard CRUD
- Search (trips/requests): <500ms with filters applied
- Chat message delivery: <200ms via WebSocket
- OTP email delivery: within 30 seconds via SendGrid
- Presigned URL generation: <100ms

SECURITY & TRUST (NON-NEGOTIABLE):
- All ID documents in private Supabase Storage bucket — presigned URLs only, 15min expiry
- Face photos (4 positions) never exposed to other users — admin-only access
- Unverified users: can browse only. Cannot post trips, post requests, initiate deals, or chat.
- Suspended users: immediately blacklisted JWT, all active trips/requests hidden
- OTP: 6-digit, 10min expiry, max 3 requests/hour per email (Redis counter)
- Login: max 5 attempts per 15min per email (Redis counter + Upstash)
- Rate limiting: contact/deal initiation max 10/hour per user

BUSINESS MODEL:
- Platform commission: % of agreed deal reward (configurable by Super Admin)
- Stripe escrow: sender pays reward + commission → held → released to traveler on completion
- Traveler wallet: released earnings stored as walletBalance on users table
- Refund path: disputed deals → admin mediates → refund or release escrow
```

---

---

# PHASE 1 — AUTH & IDENTITY VERIFICATION

## Phase 1: Auth & Identity Verification

| | |
|---|---|
| **Features** | 1A: Register + Email OTP, 1B: Login + JWT, 1C: Identity Verification Flow, 1D: Admin Verification Queue |
| **Est. Effort** | 3–4 weeks |

---

### Feature 1A: Registration & Email OTP

---

#### /speckit.specify  Register & Email Verification

Build user registration with email OTP verification.

```
WHAT:
AuthModule: register, email OTP verify, resend OTP

REGISTRATION FLOW:
1. User submits: fullName, email, password, phone (optional), country
2. Validate: email unique, password min 8 chars, country from supported list
3. Hash password (bcrypt, rounds=12)
4. Create user record with status = registered
5. Generate 6-digit OTP, store in Redis: otp:{email} with 10min TTL
6. Send OTP email via SendGrid (template: "Your Passago code is XXXXXX")
7. Return: { message: "Check your email" } — do not reveal if email exists

OTP VERIFICATION:
- User submits: email + 6-digit code
- Validate code against Redis key otp:{email}
- On match: delete Redis key, update user status = email_verified
- Generate JWT access token (15min) + refresh token (30 days, stored in DB)
- Return tokens + user object
- On fail: increment attempt counter. After 5 wrong attempts: block for 10min.

RESEND OTP:
- Rate limit: max 3 resends/hour per email (Redis counter: otp_resend:{email})
- Regenerate code, reset TTL, resend email
- 60 second frontend cooldown enforced by API (Redis key: otp_cooldown:{email} 60s TTL)

FORGOT PASSWORD:
- User submits email → OTP sent (same flow)
- User submits email + OTP + newPassword
- Validate OTP, hash new password, update DB, blacklist all existing refresh tokens

USER STATUS LIFECYCLE:
registered → email_verified → id_submitted → id_under_review → id_verified → active
                                                                    ↓
                                                              id_rejected → (resubmit → id_submitted)

ACCEPTANCE CRITERIA:
- OTP email delivered within 30 seconds
- Wrong OTP: increment counter, after 5 attempts lock 10min
- Duplicate email registration: return 409, do not reveal account existence in error message
- OTP resend: respect 60s cooldown enforced server-side
- Refresh token: rotated on every use (refresh token rotation)
```

---

#### /speckit.plan  Auth Technical Plan

```
NestJS AuthModule:

Database (Prisma):
- users: id, email, phone, passwordHash, fullName, country, avatarUrl,
  status (registered|email_verified|id_submitted|id_under_review|id_verified|id_rejected|suspended),
  walletBalance (Float default 0), createdAt, updatedAt, deletedAt (soft delete)
- refresh_tokens: id, userId, tokenHash, expiresAt, revokedAt, createdAt

Redis keys:
- otp:{email}              → 6-digit code, 10min TTL
- otp_attempts:{email}     → attempt counter, 10min TTL
- otp_resend:{email}       → resend counter, 1hour TTL
- otp_cooldown:{email}     → 60s TTL (enforce resend cooldown)
- login_attempts:{email}   → counter, 15min TTL
- blacklist:jwt:{jti}      → blocked tokens, TTL = token remaining lifetime

JWT:
- Access token: 15min, payload { sub: userId, email, status, jti }
- Refresh token: 30 days, stored hashed in DB
- Guard: JwtAuthGuard checks blacklist on every request

SendGrid:
- Template ID for OTP email (plain text fallback)
- From: noreply@passago.app

API endpoints:
POST /auth/register          → create user + send OTP
POST /auth/verify-email      → verify OTP + issue tokens
POST /auth/resend-otp        → resend with rate limit
POST /auth/login             → email + password → tokens
POST /auth/refresh           → refresh token → new access token
POST /auth/logout            → revoke refresh token
POST /auth/forgot-password   → send OTP
POST /auth/reset-password    → verify OTP + set new password
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 1A.
```

---

#### /speckit.implement  Build auth

```
Execute all tasks.
```

---

### Feature 1B: Identity Verification Flow

---

#### /speckit.specify  Identity Verification

Build the multi-step ID + face photo submission flow.

```
WHAT:
VerificationModule: document upload, face photo capture, submission, admin review

VERIFICATION COLLECTS:
Step 1 — Personal info:
- fullName (pre-filled from registration, editable)
- dateOfBirth
- nationality
- idType (passport | national_id | drivers_license)

Step 2 — ID document upload:
- idFrontPhoto: camera or gallery, guidance overlay ("ensure all text is readable, no glare")
- idBackPhoto: required only if idType = national_id or drivers_license
  Passport: skip back photo step entirely

Step 3 — Face position photos (4 captures, sequential):
- facePosition1: Look straight (front)
- facePosition2: Turn left slowly
- facePosition3: Turn right slowly
- facePosition4: Look up
- Each: user taps capture button manually — no auto-capture
- Progress indicator: 1/4 → 2/4 → 3/4 → 4/4
- Animated oval face guide overlay on camera view
- NO automated liveness detection — admin reviews manually

Step 4 — Selfie with ID:
- User holds ID document next to face
- Single capture

Step 5 — Review & submit:
- Thumbnails of all captured images
- User can retake any individual image
- Submit → upload all to Supabase Storage (private bucket)
- Update user status = id_submitted
- Create user_identity_verifications record with status = pending
- Send confirmation push + email to user: "We received your documents, review within 24h"

RESUBMISSION:
- If admin rejects: status = id_rejected with rejectionReason
- User sees rejection reason on profile screen
- User can retake only the specific rejected document(s) and resubmit
- Status → id_submitted again

STORAGE PATHS:
- verifications/{userId}/id_front.jpg
- verifications/{userId}/id_back.jpg
- verifications/{userId}/selfie_with_id.jpg
- verifications/{userId}/face_1.jpg through face_4.jpg
All in private bucket. Only presigned URLs returned (15min expiry).
Admin URLs generated server-side — never exposed client URL directly.

ACCEPTANCE CRITERIA:
- All 9 files uploaded before submission record is created (atomic)
- If upload fails: allow retry without restarting flow (save progress locally in Flutter)
- Presigned URL generation: <100ms
- Face photos never returned in any user-facing API — admin only
- User cannot submit second verification while one is pending
```

---

#### /speckit.plan  Verification Technical Plan

```
NestJS VerificationModule:

Database:
- user_identity_verifications:
  id, userId, idType, fullName, dateOfBirth, nationality,
  idFrontUrl, idBackUrl (nullable), selfieWithIdUrl,
  facePosition1Url, facePosition2Url, facePosition3Url, facePosition4Url,
  status (pending|approved|rejected), reviewedBy (adminUserId nullable),
  rejectionReason (nullable), rejectableFields (array of field names),
  submittedAt, reviewedAt

Supabase Storage:
- Bucket: "verifications" — private, no public access
- Upload via backend signed upload URL (never expose Supabase service key to client)
- Flutter app: POST /verification/upload-url → get presigned upload URL → PUT directly to Supabase
- After all uploads confirmed: POST /verification/submit → create DB record

API endpoints:
POST /verification/upload-url     → { field: 'id_front' } → presigned upload URL (5min TTL)
POST /verification/submit         → create verification record, update user status
GET  /verification/status         → current verification status + rejection reason if any
POST /verification/resubmit       → resubmit after rejection

Flutter (VerificationFeature):
- MultiStepVerificationBloc managing step state and upload progress
- CameraPage with oval overlay widget (CustomPainter)
- Local temp file management: store captures in app temp dir
- Upload each file independently, track upload state per field
- Only enable Submit when all required fields uploaded
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 1B.
```

---

#### /speckit.implement  Build verification flow

```
Execute all tasks.
```

---

### Feature 1C: Admin Identity Verification Queue

---

#### /speckit.specify  Admin Verification Queue

Build the admin review interface for identity verifications.

```
WHAT:
React.js AdminModule: verification queue, detail view, approve/reject actions

QUEUE LIST VIEW:
- Table: user name, country, ID type, submitted at, time waiting (calculated live)
- Sorted: oldest submission first (urgency)
- Filter: status (pending | approved | rejected), country, date range, ID type
- Search: by name or email
- Pagination: 20 per page
- Bulk action: select multiple pending → bulk approve

VERIFICATION DETAIL VIEW (full-screen):
Three-panel layout:

Left panel — User info:
- Avatar, name, email, phone, country, date of birth
- Registration date, ID type declared

Center panel — Documents:
- ID front photo (zoomable, pan)
- ID back photo (zoomable, or "Not required" label)
- Selfie with ID (zoomable)

Right panel — Face photos (2×2 grid):
- Position 1: Look straight (labeled)
- Position 2: Left profile (labeled)
- Position 3: Right profile (labeled)
- Position 4: Look up (labeled)
- All zoomable individually

Action bar at bottom:
- APPROVE button → modal "Confirm approval for [name]?" → confirm
  → status = approved, user status = id_verified
  → send push notification + email to user: "Your identity has been verified!"
- REJECT button → modal with:
  - Predefined reasons (multi-select): "ID photo blurry", "Face doesn't match ID",
    "ID document expired", "ID document not acceptable", "Selfie not holding ID"
  - Custom reason text input
  - Which specific documents to retake (checkboxes per field)
  → status = rejected, user status = id_rejected
  → send push + email with rejection reason(s)

ACCEPTANCE CRITERIA:
- All 9 document images load with presigned URLs (fetched server-side, never client-direct)
- Approve/reject requires explicit confirmation modal — no accidental clicks
- Bulk approve: max 20 at once, confirmation with count shown
- After action: queue auto-refreshes, item removed from pending list
- Rejection reason saved to DB, shown to user in app
- Admin action logged with adminId + timestamp
```

---

#### /speckit.plan  Admin Queue Technical Plan

```
NestJS AdminModule (verification routes):

API endpoints (admin-only, AdminGuard):
GET  /admin/verifications              → paginated queue with filters
GET  /admin/verifications/:id          → detail with all presigned document URLs
POST /admin/verifications/:id/approve  → update status, notify user
POST /admin/verifications/:id/reject   → { reasons[], rejectionReason, rejectableFields[] }
POST /admin/verifications/bulk-approve → { ids[] }

Presigned URL generation (server-side only):
- Admin detail endpoint calls Supabase Storage API to generate presigned GET URLs
- Each URL: 15min expiry. Never stored in DB — generated fresh on each detail view.

Notifications on approve/reject:
- FCM push via NotificationsModule
- Email via SendGrid (templates: verification_approved, verification_rejected)

React.js AdminDashboard:
- VerificationQueuePage: React Query for paginated data, filter state in URL params
- VerificationDetailPage: side-by-side layout, react-zoom-pan-pinch for images
- Zustand for local UI state (selected items for bulk, active filters)
- Toast notifications for approve/reject outcomes
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 1C.
```

---

#### /speckit.implement  Build admin verification queue

```
Execute all tasks.
```

---

---

# PHASE 2 — MARKETPLACE: TRIPS & REQUESTS

## Phase 2: Marketplace — Trips & Requests

| | |
|---|---|
| **Features** | 2A: Trip Posting, 2B: Send Request Posting, 2C: Home Search & Browse |
| **Est. Effort** | 3–4 weeks |

---

### Feature 2A: Trip Posting (Traveler)

---

#### /speckit.specify  Post a Trip

Build the 4-step trip posting flow for travelers.

```
WHAT:
TripsModule: create, edit, expire, list, detail

POST A TRIP — 4 STEPS:

Step 1 — Route:
- departureCity: Google Places autocomplete (city-level only, not address)
- departureCountry: auto-filled from Places result
- departureLat / departureLng: stored from Places result
- arrivalCity: same
- departureDate: date picker — no past dates allowed
- arrivalDate: optional (for multi-day journeys)

Step 2 — Capacity & Preferences:
- availableCapacityKg: slider 0.5–30kg, step 0.5
- acceptedCategories: multi-select chips
  Options: documents, clothing, electronics, food, medicine, gifts, other
- maxItemSize: single select — small | medium | large
- refusedItems: optional free text ("no liquids, no animals")

Step 3 — Reward & Terms:
- minReward: optional Float (if empty = open to negotiation)
- currency: auto-detected from user's country, editable dropdown
- notes: optional free text for travelers

Step 4 — Review & Publish:
- Full summary of all entered data
- Publish button → trip status = active, live immediately on marketplace
- Navigate to My Trips tab on profile

MY TRIPS (profile tab):
- List of user's own trips with status chips: Active / Expired / Cancelled
- Quick actions: Edit (if no active deals), Cancel, View linked deals
- Trips auto-expire 24h after departureDate (background cron job)

ACCEPTANCE CRITERIA:
- Only id_verified users can post trips (guard at API level)
- Google Places autocomplete: debounced 300ms, city-level results only
- departureDate: cannot be today or past
- Publish: trip visible on marketplace within 1 second
- Edit: allowed only if trip has no deals in status >= item_handed_off
- Cancel: allowed anytime if no active deals — else show error
- Expiry cron: runs every hour, marks trips past departureDate+24h as expired
```

---

#### /speckit.plan  Trips Technical Plan

```
NestJS TripsModule:

Database:
- trips:
  id, travelerId, fromCity, fromCountry, fromLat, fromLng,
  toCity, toCountry, toLat, toLng,
  departureDate, arrivalDate (nullable),
  availableCapacityKg (Float), acceptedCategories (text[]),
  maxItemSize (small|medium|large), minReward (Float nullable),
  currency, notes (nullable),
  status (active|expired|cancelled),
  createdAt, updatedAt, deletedAt

Indexes: travelerId, status, departureDate, fromCountry, toCountry

API endpoints:
POST   /trips                   → create trip (id_verified guard)
GET    /trips                   → search with filters (public, no auth required for browsing)
GET    /trips/my                → current user's trips (auth required)
GET    /trips/:id               → trip detail + traveler public profile
PATCH  /trips/:id               → edit (owner only, no active deals constraint)
DELETE /trips/:id               → soft cancel (owner only)

Search filters: fromCity, toCity, dateFrom, dateTo, minCapacity, categories[], maxSize, minRating
Sort options: departureDate ASC, rating DESC, capacityKg DESC

Cron (NestJS @Cron):
- Every hour: UPDATE trips SET status='expired' WHERE departureDate < NOW()-INTERVAL '24 hours' AND status='active'

Flutter (TripsFeature):
- PostTripBloc: manages 4-step form state, persists draft locally (SharedPreferences)
- GooglePlacesService: wraps Places API autocomplete with city bias
- My Trips uses TripListBloc with pull-to-refresh
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 2A.
```

---

#### /speckit.implement  Build trip posting

```
Execute all tasks.
```

---

### Feature 2B: Send Request Posting (Sender)

---

#### /speckit.specify  Post a Send Request

Build the 4-step delivery request posting flow for senders.

```
WHAT:
RequestsModule: create, edit, expire, list, detail

POST A REQUEST — 4 STEPS:

Step 1 — Route & Timing:
- fromCity, fromCountry (Google Places autocomplete)
- toCity, toCountry (Google Places autocomplete)
- neededByDate: latest acceptable delivery date (date picker, no past dates)

Step 2 — Item Details:
- itemCategory: select from list (documents | clothing | electronics | food | medicine | gifts | other)
- itemDescription: required text, min 10 chars
- itemWeightKg: decimal input, min 0.1kg, max 30kg
- itemSize: small | medium | large
- itemPhotoUrls: 1–3 photos (required — at least 1)
  Upload via presigned URL to Supabase Storage: items/{userId}/{requestId}/photo_{n}.jpg
- sensitiveFlag: toggle — fragile | medicine | documents (multi-select)

Step 3 — Reward Offer:
- rewardOffered: Float, required, min value enforced (platform setting)
- currency: sender's currency, editable
- negotiable: bool toggle ("I'm open to negotiation")
- notes: optional message to travelers

Step 4 — Review & Publish:
- Full summary with item photo thumbnails
- Publish → status = active, live on marketplace immediately
- Navigate to My Requests tab

ACCEPTANCE CRITERIA:
- Only id_verified users can post requests (guard at API level)
- Item photos: upload each independently, show upload progress per photo
- At least 1 photo required before publish
- neededByDate: must be at least today+1
- Requests auto-expire if neededByDate passes (cron, same as trips)
- Edit: allowed if no deals in status >= item_handed_off
```

---

#### /speckit.plan  Requests Technical Plan

```
NestJS RequestsModule:

Database:
- delivery_requests:
  id, senderId, fromCity, fromCountry, fromLat, fromLng,
  toCity, toCountry, toLat, toLng,
  neededByDate, itemCategory, itemDescription,
  itemWeightKg (Float), itemSize (small|medium|large),
  itemPhotoUrls (text[]), sensitiveFlags (text[]),
  rewardOffered (Float), negotiable (bool), currency, notes,
  status (active|matched|cancelled|expired),
  createdAt, updatedAt, deletedAt

Indexes: senderId, status, neededByDate, fromCountry, toCountry

API endpoints:
POST   /requests                → create (id_verified guard)
GET    /requests                → search with filters (public)
GET    /requests/my             → current user's requests (auth required)
GET    /requests/:id            → detail + sender public profile + item photos
PATCH  /requests/:id            → edit (owner only)
DELETE /requests/:id            → soft cancel

Item photo upload:
POST /requests/photo-upload-url → { requestId, photoIndex } → presigned PUT URL
Called before submit, Flutter uploads directly to Supabase Storage

Cron: expire requests where neededByDate < NOW() and status = active
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 2B.
```

---

#### /speckit.implement  Build request posting

```
Execute all tasks.
```

---

### Feature 2C: Home Screen & Marketplace Search

---

#### /speckit.specify  Home Marketplace & Search

Build the main marketplace browsing and search experience.

```
WHAT:
SearchModule + Flutter HomeFeature: search, filter, browse, trip/request detail screens

HOME SCREEN LAYOUT:
Top bar: Passago logo (orange), notification bell with unread badge, user avatar

Search bar:
- From: City, Country (Google Places autocomplete)
- To: City, Country (Google Places autocomplete)
- Date: date picker (optional, shows all if empty)
- "Search Travelers" CTA button (orange, full width)

Two tabs:
1. Available Travelers (trips)
2. Send Requests

AVAILABLE TRAVELERS TAB:
Trip card displays:
- Traveler avatar + verified badge (blue checkmark if id_verified)
- Traveler name + star rating (e.g. ★ 4.9 · 24 trips)
- Route: departure city → arrival city with airplane icon
- Travel date
- Available capacity (e.g. "5kg available")
- Accepted categories as chips

Filter panel (bottom sheet):
- Date range picker
- Item category (multi-select)
- Minimum traveler rating (slider 1–5)
- Min available capacity (slider)

Sort options: Nearest date | Highest rating | Most capacity

SEND REQUESTS TAB:
Request card displays:
- Sender avatar + verified badge
- Sender name + rating
- Route: from → to
- Needed by date
- Item category chip
- Item weight
- Reward offered (e.g. "$65 offered")
- "Negotiable" badge if applicable

Filter panel:
- Date range, item category, weight range

TRIP DETAIL SCREEN:
- Traveler profile card: avatar, name, badge, rating (X/5 with count),
  member since, trips completed, response rate
- Route + departure date + available capacity
- Accepted categories (chips)
- Max item size
- Expected reward range (or "Open to negotiation")
- "Contact Traveler" CTA — orange button
  (disabled with lock icon if current user is not id_verified)
- Reviews section: last 5 ratings received as traveler

REQUEST DETAIL SCREEN:
- Sender profile card: same structure
- Item section: category, description, weight, size, photos (swipeable gallery)
- Reward: amount + currency + negotiable badge
- "I Can Deliver This" CTA — orange button
  (disabled if current user not id_verified)

ACCEPTANCE CRITERIA:
- Search returns results in <500ms with all filters applied
- Empty state: illustration + message + suggest posting or adjusting filters
- Unverified user tapping CTA: show bottom sheet explaining verification required with
  "Start Verification" button
- City autocomplete: debounced 300ms, city-level only
- Infinite scroll with 20 items per page
- Trip/request cards show verification badge only for id_verified users
```

---

#### /speckit.plan  Search Technical Plan

```
NestJS SearchModule:

Full-text + geo search using PostgreSQL (no Elasticsearch — budget constraint):
- Use PostgreSQL tsvector on city name columns with GIN index
- Use ST_Distance for geo proximity sorting (PostGIS extension via Supabase)
- Supabase has PostGIS enabled by default

Trips search query:
SELECT t.*, u.fullName, u.avatarUrl, u.status,
  AVG(r.score) as avgRating, COUNT(r.id) as ratingCount,
  COUNT(d.id) as tripsCompleted
FROM trips t
JOIN users u ON t.travelerId = u.id
LEFT JOIN ratings r ON r.ratedUserId = u.id AND r.role = 'rating_traveler'
LEFT JOIN deals d ON d.travelerId = u.id AND d.status = 'completed'
WHERE t.status = 'active'
  AND (fromCity ILIKE $search OR fromCountry ILIKE $search -- if search term)
  AND toCity ILIKE $toSearch
  AND departureDate >= $dateFrom AND departureDate <= $dateTo
  AND availableCapacityKg >= $minCapacity
  AND acceptedCategories && $categories  -- array overlap
GROUP BY t.id, u.id
ORDER BY departureDate ASC  -- or rating DESC
LIMIT 20 OFFSET $offset

API endpoints:
GET /search/trips     → query params: from, to, date, minCapacity, categories, sort, page
GET /search/requests  → query params: from, to, dateFrom, dateTo, category, minWeight, page

Flutter (HomeFeature):
- HomeBloc: manages tab state, search params, pagination
- SearchBar: two GooglePlacesAutocomplete fields + DatePicker
- TripListBloc / RequestListBloc: infinite scroll with BlocBuilder
- FilterBottomSheet: stateful filter UI
- TripCard / RequestCard: reusable card widgets
- TripDetailPage / RequestDetailPage: separate routes via GoRouter
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 2C.
```

---

#### /speckit.implement  Build marketplace & search

```
Execute all tasks.
```

---

---

# PHASE 3 — DEAL FLOW & IN-APP CHAT

## Phase 3: Deal Flow & In-App Chat

| | |
|---|---|
| **Features** | 3A: Deal Creation & State Machine, 3B: In-App Chat (WebSocket), 3C: Deal Actions & Handoff |
| **Est. Effort** | 4–5 weeks |
| **Critical** | State machine correctness, escrow must gate status transitions |

---

### Feature 3A: Deal Creation & State Machine

---

#### /speckit.specify  Deal State Machine

Build the deal lifecycle from initiation through completion.

```
WHAT:
DealsModule: create deal, transition states, enforce guards per transition

DEAL INITIATION:
- Either party can initiate: traveler clicks "I Can Deliver This" on a request, OR
  sender clicks "Contact Traveler" on a trip
- System creates a deal record with status = pending_negotiation
- A deal thread opens immediately (chat screen)
- Only one active deal allowed between the same sender+traveler+route combination

DEAL STATUS MACHINE:
pending_negotiation
  → deal_agreed         TRIGGER: both parties explicitly confirm agreed terms + sender pays escrow
  → cancelled           TRIGGER: either party cancels (allowed before item_handed_off only)

deal_agreed
  → item_handed_off     TRIGGER: sender confirms handoff + traveler confirms receipt (both confirm)
  → cancelled           NOT allowed once escrow is held (must go through dispute)

item_handed_off
  → in_transit          TRIGGER: auto-triggered when traveler confirms departure
  → disputed            TRIGGER: either party raises issue

in_transit
  → delivered           TRIGGER: traveler taps "I delivered the item"
  → disputed            TRIGGER: either party raises issue

delivered
  → completed           TRIGGER: sender confirms receipt ("I received my item")
  → disputed            TRIGGER: sender can dispute if item not received correctly

completed
  → [terminal state]    Triggers: reward release from escrow, rating prompts to both parties

disputed
  → completed           TRIGGER: admin resolves in traveler's favor → escrow released
  → cancelled           TRIGGER: admin resolves in sender's favor → escrow refunded
  → [admin only transitions]

DEAL ENTITY:
deals:
  id, tripId (nullable), requestId (nullable),
  travelerId, senderId,
  fromCity, toCity, currency,
  agreedReward (Float nullable — set when deal_agreed),
  platformCommission (Float — calculated at deal_agreed time),
  totalChargedToSender (agreedReward + commission),
  status, escrowPaymentIntentId (nullable), escrowStatus (pending|held|released|refunded),
  senderConfirmedHandoff (bool), travelerConfirmedHandoff (bool),
  travelerConfirmedDelivery (bool), senderConfirmedReceipt (bool),
  createdAt, updatedAt

DEAL ITEM:
deal_items:
  id, dealId, category, description, weightKg, size,
  photoUrls (array from request or re-uploaded), sensitiveFlag

DEAL STATUS HISTORY:
deal_status_history:
  id, dealId, fromStatus, toStatus, triggeredBy (userId), note, createdAt

ACCEPTANCE CRITERIA:
- Status transitions validated server-side — client cannot skip states
- Cancelled deals: clear error if escrow is already held
- Completed deals: cannot be reopened
- All transitions logged in deal_status_history
- Admin can see full status history timeline in dashboard
- Concurrent handoff confirmations: both must confirm before transitioning (not race condition)
```

---

#### /speckit.plan  Deals Technical Plan

```
NestJS DealsModule:

State machine implemented as a pure service function:
  canTransition(currentStatus, targetStatus, actorRole): boolean
  All API endpoints call canTransition before executing any DB write

API endpoints:
POST /deals                           → initiate deal (id_verified guard)
GET  /deals                           → list user's deals (as traveler + as sender)
GET  /deals/:id                       → deal detail (parties only)
POST /deals/:id/agree                 → set agreedReward, trigger escrow payment flow
POST /deals/:id/confirm-handoff       → sender or traveler confirms handoff
POST /deals/:id/confirm-delivery      → traveler marks delivered
POST /deals/:id/confirm-receipt       → sender confirms received → triggers completion
POST /deals/:id/dispute               → { description, photoUrls[] }
POST /deals/:id/cancel                → cancel (pre-handoff only)

Completion hook (triggered by confirm-receipt):
1. Update deal status = completed
2. Call PaymentsModule.releaseEscrow(deal.escrowPaymentIntentId)
3. Add agreedReward to traveler's walletBalance
4. Send FCM push to both: "Deal completed!"
5. Send FCM push to both: "Rate your experience"
6. Update delivery_request status = matched (if originated from request)
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 3A.
```

---

#### /speckit.implement  Build deal state machine

```
Execute all tasks.
```

---

### Feature 3B: In-App Chat (WebSocket)

---

#### /speckit.specify  Deal Chat

Build real-time in-app messaging within each deal thread.

```
WHAT:
MessagesModule: WebSocket gateway (Socket.io), message persistence, read receipts

CHAT SCREEN LAYOUT:
Top: deal summary card — route, item thumbnail, current status badge (e.g. "Pending Negotiation")
Middle: chat message list (infinite scroll upward for history)
Bottom: text input + send button
Pinned action bar above input (contextual by deal status):
  - pending_negotiation: "Suggest Price" button + "Accept Deal" button
  - deal_agreed (sender only): "Confirm Item Handoff" button
  - deal_agreed (traveler only): "Confirm You Received Item" button
  - in_transit (traveler only): "I Delivered the Item" button
  - delivered (sender only): "I Received My Item" button
  - Any status: "Report a Problem" button

MESSAGE TYPES:
- text: regular chat message
- system: status change events (e.g. "Deal agreed — payment pending")
- offer: price suggestion — rendered as a special bubble with amount + Accept/Counter buttons

CHAT FEATURES:
- Bubbles: right-aligned (current user, orange), left-aligned (other, white/gray)
- Timestamps on each message (HH:MM format)
- Read receipts: single check (sent), double check (read)
- Typing indicator: show when other party is typing (WebSocket event)
- Push notification for new messages when app is in background (FCM)

SUGGEST PRICE FLOW:
- Sender or Traveler taps "Suggest Price"
- Enter amount + currency selector
- Sends a message of type=offer
- Other party sees offer bubble with: amount, "Accept" button, "Counter" button
- Accept → pre-fills agreedReward field on deal, asks for confirmation
- Counter → opens Suggest Price input with suggested amount pre-filled

ACCEPTANCE CRITERIA:
- Message delivered to recipient within 200ms over WebSocket
- Message persisted to DB before delivery confirmation sent to sender
- If recipient offline: FCM push delivered within 30 seconds
- Read receipts: updated when recipient's chat screen is active (focus event)
- Chat history: paginated, 30 messages per page, load more on scroll up
- Only deal participants can join the deal's Socket.io room
- System messages auto-generated on every status transition (non-deletable)
```

---

#### /speckit.plan  Chat Technical Plan

```
NestJS MessagesModule + ChatGateway (Socket.io):

Database:
- deal_messages:
  id, dealId, senderId, content (text), type (text|system|offer),
  offeredAmount (Float nullable), currency (nullable),
  readAt (timestamp nullable), createdAt

Socket.io rooms: "deal:{dealId}" — joined on auth + deal membership verified

Events (server → client):
- message:new         → { message object }
- message:read        → { messageId, readAt }
- deal:status_changed → { dealId, newStatus, systemMessage }
- user:typing         → { userId }

Events (client → server):
- message:send        → { dealId, content, type, offeredAmount? }
- message:read        → { messageId }
- user:typing         → { dealId }

WebSocket auth: JWT passed in handshake auth header, validated on connection
Room join: on connection, query user's active deals and join their rooms

API endpoints (for history, not real-time):
GET /deals/:id/messages?before={messageId}&limit=30 → paginated history

Flutter (DealsFeature):
- DealChatBloc: manages WebSocket connection, message list, pagination
- WebSocketService: singleton Socket.io client, reconnect with exponential backoff
- MessageBubble widget: different rendering per type (text, system, offer)
- DealActionBar widget: conditional rendering based on deal status + user role
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 3B.
```

---

#### /speckit.implement  Build deal chat

```
Execute all tasks.
```

---

---

# PHASE 4 — PAYMENTS & ESCROW

## Phase 4: Payments & Escrow

| | |
|---|---|
| **Features** | 4A: Stripe Escrow (PaymentIntent), 4B: Wallet & Payout |
| **Est. Effort** | 3–4 weeks |
| **Critical** | Escrow must gate deal progression — no money = no handoff allowed |

---

### Feature 4A: Stripe Escrow

---

#### /speckit.specify  Stripe Escrow Payment

Build the escrow payment flow gating the deal handoff.

```
WHAT:
PaymentsModule: PaymentIntent creation, capture, release, refund

ESCROW FLOW:
1. Both parties agree on reward amount (via chat + "Accept Deal" action)
2. System calculates: totalCharge = agreedReward + platformCommission
3. Backend creates Stripe PaymentIntent:
   amount = totalCharge (in smallest currency unit, e.g. cents)
   capture_method = manual  (authorize now, capture when deal completes)
   metadata = { dealId, senderId, travelerId }
4. Backend returns { clientSecret } to Flutter
5. Flutter uses Stripe Flutter SDK to present payment sheet (card input / saved cards)
6. On Stripe payment authorized: webhook received by backend
7. Backend: update deal escrowPaymentIntentId, escrowStatus = held, deal status = deal_agreed
8. Traveler notified: "Payment received in escrow. Proceed to meet the sender."

RELEASE FLOW (on deal completed):
1. Backend calls Stripe: capturePaymentIntent(paymentIntentId)
   Stripe captures the authorized amount
2. Platform receives funds (Stripe Connect or direct)
3. agreedReward added to traveler's walletBalance (in DB)
4. platformCommission stays as platform revenue

REFUND FLOW (on admin resolving dispute in sender's favor):
1. Backend calls Stripe: cancelPaymentIntent(paymentIntentId)
   OR refundPaymentIntent(paymentIntentId) if already captured
2. escrowStatus = refunded
3. Sender notified: full refund issued

payments TABLE:
id, dealId, payerId (senderId), amount, currency,
stripePaymentIntentId, status (pending|authorized|captured|failed|refunded),
type (escrow | release | refund), createdAt

STRIPE WEBHOOK EVENTS HANDLED:
- payment_intent.amount_capturable_updated → mark escrow as held
- payment_intent.succeeded → (capture confirmation)
- payment_intent.payment_failed → notify sender, allow retry
- charge.refunded → mark as refunded

ACCEPTANCE CRITERIA:
- Payment sheet opens in Flutter within 1 second of tapping "Pay"
- Webhook received and processed within 5 seconds of Stripe event
- Handoff confirmation blocked if escrowStatus != held
- Failed payment: sender can retry — new PaymentIntent created
- Commission rate read from platform settings at time of deal_agreed (not hardcoded)
- All Stripe calls idempotent: use dealId as idempotency key
```

---

#### /speckit.plan  Payments Technical Plan

```
NestJS PaymentsModule:

Stripe SDK: stripe npm package (latest)
Stripe webhook: POST /payments/webhook — raw body, verify signature with STRIPE_WEBHOOK_SECRET

API endpoints:
POST /payments/create-intent   → { dealId } → { clientSecret, paymentIntentId }
POST /payments/webhook         → Stripe webhook handler
POST /payments/release/:dealId → (internal, called by DealsModule on completion)
POST /payments/refund/:dealId  → (internal, called by AdminModule on dispute resolution)

Commission calculation service:
- Read commissionRate from platform_settings table (Redis cached, 5min TTL)
- platformCommission = agreedReward * commissionRate
- totalCharge = agreedReward + platformCommission

Flutter:
- flutter_stripe package for payment sheet
- PaymentBloc: handles PaymentIntent creation, sheet result, polling deal status
- On sheet success: poll GET /deals/:id until escrowStatus = held (max 10 attempts, 1s interval)
- Show loading indicator during polling — do not navigate until confirmed

Environment:
- STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET in env
- Test mode during development, production keys at launch
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 4A.
```

---

#### /speckit.implement  Build Stripe escrow

```
Execute all tasks.
```

---

### Feature 4B: Traveler Wallet & Payout

---

#### /speckit.specify  Wallet & Withdrawal

Build the traveler earnings wallet and withdrawal request flow.

```
WHAT:
UsersModule (wallet section) + PaymentsModule (payout)

WALLET:
- walletBalance stored on users table (Float, default 0)
- Credited automatically when deal completes (Stripe capture → add to walletBalance)
- Displayed on profile screen: "Available Balance: $XXX.XX USD"
- Transaction history: list of wallet credit events (from completed deals)

WITHDRAWAL:
- Traveler taps "Withdraw" on profile
- Enters amount (min withdrawal: $10, max: current balance)
- Enters bank account / PayPal / transfer details (stored as plain text in DB for manual processing in V1)
- Submits withdrawal request → creates payout_requests record with status = pending
- Admin reviews and processes manually (Phase 6 admin dashboard handles this)
- User notified on processing

V1 SIMPLIFICATION:
- Payouts are manual (admin-initiated) — no Stripe Connect required
- payout_requests table tracks: userId, amount, currency, bankDetails, status, adminNote
- Admin marks as processed → walletBalance decremented → user notified

ACCEPTANCE CRITERIA:
- walletBalance always accurate: updated atomically with Stripe capture confirmation
- Withdrawal request: amount cannot exceed walletBalance
- Balance shown in real-time on profile (no stale cache)
- Transaction history: each credit shows deal route + date + amount
```

---

#### /speckit.plan  Wallet Technical Plan

```
Database:
- wallet_transactions:
  id, userId, dealId (nullable), type (credit|debit|withdrawal),
  amount (Float), currency, description, createdAt

- payout_requests:
  id, userId, amount, currency, bankDetails (text — manual processing),
  status (pending|processing|completed|rejected), adminNote, createdAt, processedAt

walletBalance update (atomic):
- Use Prisma transaction: decrement nowhere, only increment on deal completion
- On PaymentsModule.release(): await prisma.$transaction([
    prisma.payments.update(...),
    prisma.users.update({ data: { walletBalance: { increment: agreedReward } } }),
    prisma.wallet_transactions.create(...)
  ])

API endpoints:
GET  /users/wallet              → { balance, currency, transactions[] }
POST /users/wallet/withdraw     → create payout_request
GET  /users/wallet/transactions → paginated wallet_transactions

Admin:
GET  /admin/payouts             → pending payout_requests
POST /admin/payouts/:id/process → mark as completed, decrement walletBalance
POST /admin/payouts/:id/reject  → mark as rejected with reason
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 4B.
```

---

#### /speckit.implement  Build wallet & payout

```
Execute all tasks.
```

---

---

# PHASE 5 — RATINGS, REPORTS & NOTIFICATIONS

## Phase 5: Ratings, Reports & Notifications

| | |
|---|---|
| **Features** | 5A: Ratings & Reviews, 5B: Safety Reports, 5C: Push + In-App Notifications |
| **Est. Effort** | 2–3 weeks |

---

### Feature 5A: Ratings & Reviews

---

#### /speckit.specify  Post-Deal Ratings

Build the bidirectional rating system triggered after deal completion.

```
WHAT:
RatingsModule: create rating, aggregate on profile, display on traveler/sender detail

RATING TRIGGER:
- On deal status → completed: both parties receive FCM push + in-app notification
  "Rate your experience with [name]"
- Rating prompt shown as bottom sheet on next app open (if not dismissed)
- Rating must be submitted within 14 days of deal completion (after that: locked)

RATING FORM:
Sender rating Traveler:
- Overall: 1–5 stars (required)
- Sub-ratings (optional, displayed as chips):
  ✓ Punctual  ✓ Careful with items  ✓ Great communication
- Text review (optional, max 500 chars)

Traveler rating Sender:
- Overall: 1–5 stars (required)
- Sub-ratings (optional):
  ✓ Item as described  ✓ Great communication  ✓ Fast payment
- Text review (optional, max 500 chars)

PROFILE DISPLAY:
- Average rating: displayed as ★ X.X (N ratings) on profile card
- Reviews tab on profile: list of received reviews (reviewer name, date, stars, comment)
- Traveler profile cards in marketplace show rating + trip count

ACCEPTANCE CRITERIA:
- Only one rating per deal per user (unique constraint: dealId + raterId)
- Cannot rate until deal status = completed
- Rating window: 14 days after deal.updatedAt (status → completed)
- After submission: cannot edit rating
- Average recalculated on every new rating (stored denormalized on users table or computed on read)
- Ratings with no comment still count toward average
```

---

#### /speckit.plan  Ratings Technical Plan

```
Database:
- ratings:
  id, dealId, raterId, ratedUserId,
  role (rating_traveler | rating_sender),
  score (Int 1–5), subRatings (text[]), comment (nullable),
  createdAt
  UNIQUE constraint: (dealId, raterId)

Average rating: computed via SQL AVG on read for accuracy (no denormalization risk)
  SELECT AVG(score)::numeric(3,2), COUNT(*) FROM ratings WHERE ratedUserId = $userId

API endpoints:
POST /ratings          → { dealId, score, subRatings[], comment }
GET  /users/:id/ratings → paginated received ratings

Flutter:
- RatingBottomSheet: shown on deal completion notification tap
- Persisted locally: if user dismisses, show again next session until 14 days elapsed
- StarRatingWidget: custom interactive star row
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 5A.
```

---

#### /speckit.implement  Build ratings

```
Execute all tasks.
```

---

### Feature 5B: Safety Reports

---

#### /speckit.specify  User Safety Reports

Build the user reporting system for safety violations.

```
WHAT:
ReportsModule: submit report, admin review queue

REPORT FLOW:
- From: deal screen → "Report a Problem" → opens deal dispute (Phase 3)
- From: user profile → "Report this User" → opens general safety report
- From: anywhere via notification center

REPORT FORM:
- reportedUserId (pre-filled from context)
- dealId (optional, if report relates to a specific deal)
- reason (select): inappropriate_behavior | fraud | fake_identity | item_damage | harassment | other
- description: required text, min 20 chars
- Optional: up to 3 supporting photos

ADMIN ACTIONS (Phase 6 dashboard):
- Warn user: send automated in-app notification + email warning
- Suspend user: set status = suspended, all trips/requests hidden, JWT blacklisted
- Dismiss: mark report as reviewed with no action
- All actions logged with adminId + timestamp

ACCEPTANCE CRITERIA:
- Cannot report yourself
- Max 3 open reports against same user (deduplication)
- Reporter identity not revealed to reported user
- Photos stored in Supabase Storage: reports/{reportId}/photo_{n}.jpg
```

---

#### /speckit.plan  Reports Technical Plan

```
Database:
- reports:
  id, reporterId, reportedUserId, dealId (nullable),
  reason, description, photoUrls (text[]),
  status (open | reviewed | actioned), adminNote, actionTaken,
  reviewedBy (adminUserId nullable), createdAt, reviewedAt

API endpoints:
POST /reports               → submit report (auth required)
GET  /admin/reports         → paginated list with filters (admin only)
GET  /admin/reports/:id     → detail with reported user profile
POST /admin/reports/:id/warn     → send warning notification to user
POST /admin/reports/:id/suspend  → suspend user
POST /admin/reports/:id/dismiss  → close with no action
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 5B.
```

---

#### /speckit.implement  Build reports

```
Execute all tasks.
```

---

### Feature 5C: Push & In-App Notifications

---

#### /speckit.specify  Notification System

Build FCM push notifications and the in-app notification center.

```
WHAT:
NotificationsModule: send push, persist in-app, notification center screen

NOTIFICATION TRIGGERS:
- New deal message received (when app is in background)
- Deal status changed (any transition)
- Identity verification result (approved or rejected)
- Deal dispute raised
- Rating received
- Payout processed / rejected
- Admin announcement (global broadcast)

NOTIFICATION OBJECT:
id, userId, type (enum), title, body, data (JSONB — navigation payload),
read (bool), createdAt

FCM PAYLOAD:
- notification: { title, body } — shown by OS
- data: { type, dealId?, screen } — used by Flutter to navigate on tap

IN-APP NOTIFICATION CENTER:
- Bell icon in top bar with unread count badge
- Tapping bell: opens notification list (full screen)
- Chronological, newest first
- Unread items: highlighted background
- Tap notification → navigate to relevant screen (GoRouter deep link via data payload)
- "Mark all as read" action
- Pagination: 30 per page

FCM DEVICE TOKENS:
- Stored on users table: fcmToken (text nullable)
- Updated on app launch / token refresh (Flutter fires token refresh event)
- POST /users/fcm-token → update token

ACCEPTANCE CRITERIA:
- Push delivered within 30 seconds of trigger event
- In-app notification persisted even if push not received
- Tapping push while app is closed: app opens and navigates directly to relevant screen
- Multiple unread: show badge count (max display "99+")
- Failed FCM delivery (invalid token): silently ignore, do not crash
```

---

#### /speckit.plan  Notifications Technical Plan

```
Database:
- notifications:
  id, userId, type, title, body, data (JSONB), read (bool), createdAt
  Index: userId + read + createdAt

- users.fcmToken: text nullable column

FCM via firebase-admin SDK (Node.js):
- NotificationsService.sendPush(userId, { title, body, data })
  → fetch user.fcmToken → send via admin.messaging().send()
  → if token invalid (messaging/invalid-registration-token): clear token from DB

- NotificationsService.sendAndPersist(userId, notificationData)
  → parallel: send push + create DB record

API endpoints:
POST /users/fcm-token              → { token } — update device token
GET  /notifications                → paginated list (auth required)
POST /notifications/mark-read      → { ids[] } or { all: true }
GET  /notifications/unread-count   → { count } — for badge

Flutter (NotificationsFeature):
- FirebaseMessaging.onMessage → show in-app snackbar + update badge
- FirebaseMessaging.onMessageOpenedApp → navigate via GoRouter deep link
- FirebaseMessaging.getInitialMessage → handle cold start navigation
- NotificationCenterBloc: list, pagination, mark read
- AppBadge: unread count stored in local state, refreshed on app foreground
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 5C.
```

---

#### /speckit.implement  Build notifications

```
Execute all tasks.
```

---

---

# PHASE 6 — ADMIN DASHBOARD

## Phase 6: Admin Dashboard

| | |
|---|---|
| **Features** | 6A: KPIs & Charts, 6B: Verification Queue (full), 6C: Users/Trips/Deals Management, 6D: Disputes & Reports, 6E: Platform Settings |
| **Est. Effort** | 3–4 weeks |

---

### Feature 6A: Dashboard Home — KPIs & Charts

---

#### /speckit.specify  Admin Dashboard Home

Build the main admin dashboard with KPIs and analytics charts.

```
WHAT:
React.js AdminDashboard home page: real-time KPIs, charts, activity feed

KPI CARDS (top row):
- Total users: total count / verified / pending / rejected (4 sub-values)
- Active trips today: count of trips with departureDate = today and status = active
- Active send requests today
- Deals in progress: status in (pending_negotiation, deal_agreed, item_handed_off, in_transit)
- Deals completed this month
- Disputed deals: count of status = disputed (clickable → disputes screen)
- Platform revenue this month: SUM of platformCommission from completed deals
- New registrations today

CHARTS (using Recharts):
1. User growth (line chart, last 12 months):
   - Two lines: total registrations vs verified users
   - X: month labels, Y: user count

2. Deals per day (bar chart, last 30 days):
   - X: date, Y: deal count
   - Color by status: completed (green), cancelled (gray), disputed (orange)

3. Revenue per month (bar chart, last 12 months):
   - X: month, Y: platform commission sum in USD

4. Top routes (horizontal bar chart, top 10):
   - Label: "City A → City B"
   - Bar: deal count on that route

5. Verification funnel (funnel chart):
   - Stages: Registered → Email Verified → ID Submitted → ID Verified
   - Shows drop-off at each stage

RECENT ACTIVITY FEED:
- Last 20 events (real-time or 30s polling):
  - New registration: "Ali Hassan registered from Morocco"
  - ID submitted: "Sarah Jenkins submitted verification"
  - Deal created: "New deal: New York → Tokyo ($80)"
  - Dispute raised: "Dispute raised on deal #4821"
  - Deal completed: "Deal #3940 completed ($150)"

ACCEPTANCE CRITERIA:
- KPI cards refresh every 60 seconds (polling or WebSocket)
- Charts load within 1 second (data pre-aggregated or efficient SQL)
- Activity feed: newest at top, relative timestamps ("2 minutes ago")
- Revenue displayed in USD (convert if needed — V1 assume USD only)
- All chart data fetched from dedicated reporting endpoints
```

---

#### /speckit.plan  Dashboard Technical Plan

```
NestJS AdminModule (reporting):

Reporting queries (optimized, may use materialized views or Redis cache):
GET /admin/stats/kpis          → all KPI values in one response (Redis cached 60s)
GET /admin/stats/user-growth   → monthly aggregation last 12 months
GET /admin/stats/deals-per-day → last 30 days
GET /admin/stats/revenue       → monthly sum last 12 months
GET /admin/stats/top-routes    → top 10 city pairs by deal count
GET /admin/stats/funnel        → verification funnel counts
GET /admin/activity            → last 20 events across all entity types

Activity feed: union query across multiple tables with ORDER BY createdAt DESC LIMIT 20
KPIs cached in Redis with 60s TTL to avoid hammering DB on each admin refresh

React.js:
- React Query with refetchInterval: 60000 for KPIs
- Recharts for all charts: ResponsiveContainer wrapper for mobile-friendly
- StatCard component: value, label, icon, sub-values
- ActivityFeed: live-updating list with relative timestamps (date-fns)
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 6A.
```

---

#### /speckit.implement  Build admin dashboard home

```
Execute all tasks.
```

---

### Feature 6C: Users, Trips & Deals Management

---

#### /speckit.specify  Admin Content Management

Build full CRUD management for users, trips, and deals.

```
WHAT:
AdminModule: users table, trips table, deals table — all with detail views and admin actions

USERS MANAGEMENT PAGE:
Columns: avatar, name, email, country, status, verification status,
         registered date, trips count, deals count, avg rating
Search: by name, email
Filter: country, verification status (all states), account status, date range
Pagination: 25 per page, sort by registration date DESC

User Detail Page (click row → full-screen):
- Full profile info + avatar
- Verification status card + document links (presigned, admin-only)
- Tabs: Trips Posted | Requests Posted | Deals (as Sender + as Traveler) | Reviews | Payments
- Admin action bar:
  - Suspend: set status = suspended, blacklist all JWT, hide trips/requests
  - Unsuspend: restore to previous status
  - Soft Delete: set deletedAt (GDPR)
  - Send Notification: enter title + body → FCM push to user
  - View Raw: JSON dump of user record (debug, super admin only)

TRIPS MANAGEMENT PAGE:
Columns: traveler name, from → to, departure date, capacity, status, linked deals count
Filter: date range, route (from/to country), status
Click row → trip detail: full info + list of linked deals with their statuses

DEALS MANAGEMENT PAGE:
Columns: deal ID (short), sender name, traveler name, route, status,
         item category, agreed reward, escrow status, created date
Filter: status, date range, country pair, disputed only
Click row → deal detail (full-screen):
  - Status timeline: visual timeline of all status transitions with timestamps
  - Two user profiles side by side (sender | traveler)
  - Item info: category, description, weight, size, photos
  - Chat log: read-only chronological view of all deal_messages
  - Payment: escrowStatus, paymentIntentId, amount
  - Dispute info (if applicable): description + photos
  - Admin action bar: (see Disputes feature below)
  - Admin notes: internal text field (not shown to users)

ACCEPTANCE CRITERIA:
- Tables: virtual scroll or pagination for large datasets
- Search: debounced 300ms
- Suspend: confirmation modal with user name shown, irreversible warning
- All admin actions logged: { adminId, action, targetId, timestamp }
- Soft delete: removes user from listings, retains data for disputes/legal
```

---

#### /speckit.plan  Content Management Technical Plan

```
NestJS AdminModule endpoints:

Users:
GET  /admin/users                      → paginated + filtered list
GET  /admin/users/:id                  → full user profile
POST /admin/users/:id/suspend          → suspend + blacklist tokens
POST /admin/users/:id/unsuspend
DELETE /admin/users/:id                → soft delete
POST /admin/users/:id/notify           → send push

Trips:
GET  /admin/trips                      → paginated list
GET  /admin/trips/:id                  → detail + linked deals

Deals:
GET  /admin/deals                      → paginated list with filters
GET  /admin/deals/:id                  → full detail (chat log, history, payment)
POST /admin/deals/:id/add-note         → internal admin note

React.js:
- Shared DataTable component: columns config, sort, filter, pagination, row click
- UserDetailDrawer or full page (route: /admin/users/:id)
- DealTimeline component: vertical status history with timestamps
- ChatLogViewer: read-only message list, system messages differentiated
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 6C.
```

---

#### /speckit.implement  Build admin content management

```
Execute all tasks.
```

---

### Feature 6D: Disputes & Reports Management

---

#### /speckit.specify  Admin Dispute & Report Resolution

Build the dispute mediation and safety report management interface.

```
WHAT:
AdminModule: disputes queue, dispute resolution actions, reports review

DISPUTES PAGE:
- Table of deals with status = disputed
- Columns: deal ID, sender name, traveler name, route, raised by, days open
- Sorted: oldest open first (most urgent)
- Each row clickable → deal detail (same as 6C deal detail, with dispute tab active)

DISPUTE DETAIL (tab on deal detail):
- Dispute description submitted by raising party
- Dispute photos (if any)
- Full chat log below (context for admin)
- Payment status: escrow held amount shown prominently

Admin resolution actions:
- Release to Traveler: capture Stripe PaymentIntent → add to traveler wallet → deal = completed
- Refund to Sender: cancel/refund Stripe PaymentIntent → deal = cancelled
- Partial Refund: specify amount to refund (Stripe partial refund) → remainder to traveler
- Mark Resolved: close without financial action (rare edge case)
- Add Internal Note: private admin notes visible only in admin dashboard

On resolution:
- Send FCM push + email to both parties with resolution outcome
- Deal status updated to completed or cancelled accordingly
- Admin action logged

REPORTS PAGE:
- Table: reporter name, reported user, reason, description preview, date, status
- Filter: reason, status (open | reviewed | actioned), date range
- Click row → Report Detail:
  - Reporter profile + reported user profile side by side
  - Report description + photos
  - Any related deal link

Admin report actions:
- Warn: send templated FCM push + email to reported user
- Suspend: same as user management suspend
- Dismiss: close with no action + internal note

ACCEPTANCE CRITERIA:
- Disputes sorted by days open (urgency)
- Resolution financial actions: confirmation modal with amount shown in large text
- After resolution: deal removed from disputes queue, status updated
- Warning notification sent within 10 seconds of admin action
- All actions: logged, timestamped, non-reversible (audit trail)
```

---

#### /speckit.plan  Disputes Technical Plan

```
NestJS AdminModule:

GET  /admin/disputes                        → deals with status=disputed, sorted by createdAt
GET  /admin/disputes/:dealId                → same as /admin/deals/:id
POST /admin/disputes/:dealId/release        → release escrow to traveler
POST /admin/disputes/:dealId/refund         → refund to sender
POST /admin/disputes/:dealId/partial-refund → { refundAmount }
POST /admin/disputes/:dealId/resolve        → mark resolved (no financial action)

GET  /admin/reports                         → paginated reports list
GET  /admin/reports/:id                     → report detail
POST /admin/reports/:id/warn                → send warning to reported user
POST /admin/reports/:id/suspend             → suspend reported user
POST /admin/reports/:id/dismiss             → dismiss with note

Stripe partial refund: stripe.refunds.create({ payment_intent, amount })
All resolution actions trigger NotificationsModule.sendAndPersist to both deal parties
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 6D.
```

---

#### /speckit.implement  Build disputes & reports management

```
Execute all tasks.
```

---

### Feature 6E: Platform Settings (Super Admin)

---

#### /speckit.specify  Platform Settings

Build the configurable platform settings panel accessible to Super Admin only.

```
WHAT:
AdminModule: platform_settings table, settings UI, live effect on all modules

SETTINGS:
- commissionRate: Float (e.g. 0.10 = 10%) — applied to all new deal_agreed events
- minimumReward: Float per currency (e.g. USD: 5.00, EUR: 5.00)
- maximumReward: Float per currency
- supportedCountries: text[] — controls which countries appear in registration dropdown
- supportedItemCategories: text[] — controls category options in trip/request forms
- verificationAutoApproval: bool — if true, skip admin review for certain ID types (V1: always false)
- maintenanceMode: bool — returns 503 for all non-admin API calls if true
- announcementBanner: { active: bool, title, body, expiresAt } — shown to all app users

SETTINGS PERSISTENCE:
- platform_settings table: key (text PK), value (JSONB), updatedBy (adminUserId), updatedAt
- Redis cache: settings:{key} with 5min TTL — all modules read from cache first
- On settings update: invalidate Redis key immediately

SUPER ADMIN GUARD:
- Separate role: superAdmin (bool field on users table, admin portal users only)
- Settings routes protected by SuperAdminGuard
- Regular admin: read-only view of settings

ACCEPTANCE CRITERIA:
- Commission rate change takes effect on next deal_agreed (not retroactive)
- Maintenance mode: toggle takes effect within 30 seconds (Redis invalidation)
- Announcement banner: shown as dismissible banner in Flutter app home screen
- Country/category list changes: reflected in dropdown options on next app fetch
- All changes: logged with adminId + previous value + new value
```

---

#### /speckit.plan  Settings Technical Plan

```
Database:
- platform_settings: key (text PK), value (JSONB), updatedBy, updatedAt
- admin_users: id, email, passwordHash, name, role (admin|superAdmin), createdAt
  (Separate from regular users table — admin portal has separate login)

- settings_audit_log: id, key, oldValue (JSONB), newValue (JSONB), changedBy, changedAt

NestJS:
- SettingsService: get(key) → check Redis → fallback to DB → cache result
- All modules inject SettingsService for dynamic config (commission rate, etc.)
- Settings update: write to DB → invalidate Redis key → write audit log

API endpoints (super admin only):
GET  /admin/settings        → all settings as key-value map
PATCH /admin/settings       → { key, value } — update single setting
GET  /admin/settings/audit  → paginated audit log

React.js:
- SettingsPage: form with one section per setting type
- CommissionRateInput: % display, warn if > 30% (sanity check)
- AnnouncementBannerEditor: rich text input + expiry date + preview
- MaintenanceMode: prominent toggle with "are you sure?" confirmation

Flutter (AnnouncementBanner):
- GET /settings/public → { announcementBanner } (public endpoint, no auth needed)
- Shown as dismissible yellow banner below home search bar if active
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 6E.
```

---

#### /speckit.implement  Build platform settings

```
Execute all tasks.
```

---

---

# PHASE 7 — POLISH & LAUNCH

## Phase 7: Polish, Security & Store Submission

| | |
|---|---|
| **Features** | 7A: Performance & Error Handling, 7B: Security Audit, 7C: App Store Submission |
| **Est. Effort** | 2–3 weeks |

---

### Feature 7A: Polish & Error Handling

---

#### /speckit.specify  App Polish

Harden the app for production: error states, loading states, offline handling, edge cases.

```
FLUTTER:
- Every BLoC must handle: initial, loading, success, failure states
- No white screens: every screen has loading skeleton or shimmer
- No unhandled exceptions: global error boundary with user-friendly message
- Network error: retry button shown, no crashes
- Offline detection: flutter_connectivity_plus → show offline banner
- Empty states: illustration + message + action CTA for all list screens
- Form validation: inline errors, disabled submit until valid
- Image loading: cached_network_image with placeholder + error fallback
- Pull-to-refresh: all list screens
- Deep link handling: FCM tap → correct GoRouter route regardless of app state
- Token expiry: silent refresh, if refresh fails → logout + navigate to login

NESTJS:
- Global exception filter: catch all, return consistent error shape
  { statusCode, message, error, timestamp, path }
- Validation pipe: whitelist: true, forbidNonWhitelisted: true globally
- Request logging: log all requests with method, path, duration, statusCode
- Rate limiting: @nestjs/throttler on all public endpoints
- Helmet: security headers
- CORS: whitelist only known origins (Flutter app, admin dashboard domain)

PERFORMANCE:
- Database: add indexes on all foreign keys and frequently filtered columns
- N+1 queries: audit all list endpoints — use Prisma include strategically
- Redis: cache user profile lookups (5min TTL, invalidated on profile update)
- Supabase Storage: image uploads — enforce max 5MB per file client-side before upload

ACCEPTANCE CRITERIA:
- No unhandled promise rejections in NestJS logs
- No Flutter red error screens in any user flow
- All API errors return consistent JSON shape
- App cold start: <3 seconds on mid-range Android
- All screens have loading and empty states
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 7A.
```

---

#### /speckit.implement  Polish & harden

```
Execute all tasks.
```

---

### Feature 7B: Security Audit

---

#### /speckit.specify  Security Audit Checklist

Audit and harden all security-critical areas before launch.

```
AUTH & TOKENS:
- [ ] JWT secret: minimum 256-bit entropy, stored in env var (not hardcoded)
- [ ] Refresh token rotation: old token invalidated on every refresh
- [ ] Blacklist checked on every authenticated request (Redis lookup)
- [ ] OTP brute force: 5 attempts → 10min lockout
- [ ] Login brute force: 5 attempts per 15min per email (Redis)

STORAGE:
- [ ] Supabase Storage bucket: private — no public access policy
- [ ] All document URLs: presigned, 15min expiry, generated server-side only
- [ ] Item photos: presigned read URLs, never public URLs
- [ ] No Supabase service key in Flutter app — all storage via backend

PAYMENTS:
- [ ] Stripe webhook: signature verified on every webhook call
- [ ] PaymentIntent metadata: dealId validated against DB (not trusted from client)
- [ ] Escrow amount: calculated server-side only — never trusted from client request

INPUT VALIDATION:
- [ ] All DTOs: class-validator with whitelist + forbidNonWhitelisted
- [ ] File upload: validate MIME type server-side (not just extension)
- [ ] Max file size enforced: 5MB per image
- [ ] SQL injection: Prisma parameterized queries (no raw string interpolation)
- [ ] XSS: strip HTML from all text inputs (sanitize-html or similar)

ACCESS CONTROL:
- [ ] All admin routes: AdminGuard — regular users cannot access
- [ ] Deal chat: only deal participants can send/receive messages
- [ ] Verification documents: only the submitting user and admins can access
- [ ] Wallet balance: users can only view/withdraw their own balance

INFRASTRUCTURE:
- [ ] All environment variables: validated on startup (Joi schema)
- [ ] HTTPS: enforced (Railway/Render provides TLS)
- [ ] Helmet: all security headers applied
- [ ] CORS: strict whitelist — no wildcard
- [ ] Rate limiting: all public endpoints throttled
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 7B.
```

---

#### /speckit.implement  Security audit

```
Execute all tasks.
```

---

### Feature 7C: App Store Submission

---

#### /speckit.specify  Store Submission

Prepare and submit the Flutter app to App Store and Google Play.

```
IOS (App Store):
- Bundle ID: com.passago.app
- App icons: all required sizes (1024x1024 base, generate with flutter_launcher_icons)
- Splash screen: launch screen storyboard (white background, centered orange Passago logo)
- Privacy manifest: NSCameraUsageDescription, NSPhotoLibraryUsageDescription,
  NSLocationWhenInUseUsageDescription (if needed)
- Push notification entitlement: APNs key + Team ID configured in Firebase
- Minimum iOS: 14.0
- Build: flutter build ipa --release
- TestFlight: internal testing before public submission

ANDROID (Google Play):
- Application ID: com.passago.app
- App icons: adaptive icon (foreground + background layer)
- Minimum SDK: 21 (Android 5.0)
- Target SDK: 34
- Signing: upload key configured (separate from release key for Play App Signing)
- Build: flutter build appbundle --release
- Internal testing → Closed testing → Production rollout

BOTH STORES — REQUIRED CONTENT:
- App name: "Passago – Travel & Earn"
- Short description: "Send items with travelers. Earn money on your trips."
- Screenshots: 5 per device size (phone + tablet)
  Screens to capture: onboarding, home marketplace, post a trip, deal chat, profile
- Privacy policy URL (required): host at passago.app/privacy
- Terms of service URL: passago.app/terms
- Support email: support@passago.app

ACCEPTANCE CRITERIA:
- App passes App Store Review Guidelines (no automated AI claims for face verify — document correctly as manual review)
- App passes Google Play policy review
- FCM push works in production build (not just debug)
- Stripe payment sheet works in production (live Stripe keys)
- No debug logs or test data visible in production build
```

---

#### /speckit.tasks  Generate tasks

```
Generate complete task list for Feature 7C.
```

---

#### /speckit.implement  App store submission

```
Execute all tasks.
```

---

---

# APPENDIX A — DESIGN SYSTEM

## Appendix A: Design System

Derived from the Passago visual mockups (onboarding, marketplace, trip posting, verification, deal chat screens).

---

### Colors

| Token | Hex | Usage |
|---|---|---|
| **Brand Orange** | `#E8622A` | Primary CTA buttons, logo, active tab, progress bars, chat bubbles (self) |
| **Orange Light** | `#F07D4F` | Hover states, disabled CTA tint |
| **Orange Pale** | `#FDE8DF` | Suggestion chips background, soft highlights |
| **Dark** | `#1C1C1E` | Headings, primary text, dark backgrounds (splash screen) |
| **Dark 80** | `#3A3A3C` | Body text, secondary headings |
| **Gray** | `#8E8E93` | Secondary text, placeholder text, icons inactive |
| **Gray Light** | `#E5E5EA` | Dividers, input borders, inactive tab bar items |
| **Background** | `#F2F2F7` | Screen background (iOS-style off-white) |
| **Surface** | `#FFFFFF` | Cards, bottom sheets, modals |
| **Green** | `#22C55E` | "Available" badge, success states, verified checkmark |
| **Blue** | `#3B82F6` | Verification badge (blue checkmark on avatar) |
| **Amber** | `#F59E0B` | "Pending Negotiation" badge, warning states |
| **Red** | `#EF4444` | Error states, destructive actions, dispute badge |

---

### Typography

| Style | Weight | Size | Usage |
|---|---|---|---|
| Display | Bold | 28px | Onboarding headlines ("Travel & Earn") |
| Heading 1 | SemiBold | 22px | Screen titles, deal chat header |
| Heading 2 | SemiBold | 18px | Section headers, card titles |
| Body | Regular | 16px | Descriptions, chat messages, form labels |
| Body Small | Regular | 14px | Secondary info, metadata, timestamps |
| Caption | Regular | 12px | Badges, chips, tab labels, hints |
| Button | SemiBold | 16px | All CTA button labels |

Font Family: **Inter** (primary) — clean, geometric sans-serif

---

### Spacing & Radius

| Token | Value | Usage |
|---|---|---|
| radius-sm | 8px | Chips, badges, small buttons |
| radius-md | 12px | Input fields, secondary cards |
| radius-lg | 16px | Primary cards, bottom sheets |
| radius-xl | 24px | Modals, full-screen panels |
| radius-pill | 999px | Primary CTA buttons (full pill), avatar frames |
| spacing-xs | 4px | |
| spacing-sm | 8px | |
| spacing-md | 16px | Standard padding (horizontal screen margin) |
| spacing-lg | 24px | Section gaps |
| spacing-xl | 32px | Large section gaps |

---

### Components

**Primary Button**
- Full width, pill shape (radius-pill)
- Background: Brand Orange `#E8622A`
- Text: White, Button weight
- Height: 52px
- Disabled: opacity 0.5

**Secondary Button**
- Full width, pill shape
- Background: White, Border: Brand Orange 1.5px
- Text: Brand Orange, Button weight
- Height: 52px

**Ghost Button**
- No background, no border
- Text: Brand Orange
- Used inline: "Log in", "Already have account?"

**Input Field**
- Background: `#F2F2F7` (gray tint)
- Border: none (no border) or Gray Light when focused
- Radius: radius-md (12px)
- Height: 52px
- Placeholder: Gray `#8E8E93`
- Leading icon: location pin, calendar (gray)

**Card**
- Background: White
- Radius: radius-lg (16px)
- Shadow: `0 2px 8px rgba(0,0,0,0.08)`
- Padding: 16px

**Traveler Card** (marketplace list item)
- Avatar (48px circle) + verified badge (blue checkmark, 16px, bottom-right overlay)
- Name + star rating inline
- Route: departure → arrival with airplane icon `✈`
- Date chip + capacity chip (gray background, caption text)

**Verification Badge**
- Blue filled circle, white checkmark
- 18px diameter, overlaid bottom-right on avatar
- Only shown for id_verified users

**Status Badges** (pill chips, caption text, SemiBold)
- Available: Green background (`#22C55E`), white text
- Pending Negotiation: Amber background, white text
- In Transit: Blue background, white text
- Completed: Dark background, white text
- Disputed: Red background, white text
- Cancelled: Gray background, white text

**Tab Bar** (bottom navigation)
- 4 items: Home, Requests, Messages, Profile
- Active: Brand Orange icon + label
- Inactive: Gray icon + label
- Background: White with top shadow

**Progress Indicator** (multi-step forms)
- Full-width horizontal line at top of screen
- Segmented: N segments, filled orange for completed + current
- Height: 3px

**Chat Bubbles**
- Self (current user): Brand Orange background, white text, right-aligned, radius 16px 16px 4px 16px
- Other: White background, dark text, left-aligned, radius 16px 16px 16px 4px, subtle shadow
- System messages: centered, gray italic caption text, no bubble

**Oval Face Guide** (verification camera)
- White oval outline on dark camera preview
- Orange dashed border to indicate scan area
- "Scanning..." loading text below

---

### Navigation

**GoRouter Routes (Flutter)**
```
/                         → splash
/onboarding               → onboarding swiper
/login                    → login screen
/register                 → register screen
/verify-email             → OTP input
/forgot-password          → forgot password
/verification             → identity verification flow
/verification/pending     → pending status screen
/home                     → home marketplace (bottom nav)
/home/trip/:id            → trip detail
/home/request/:id         → request detail
/trips/post               → post a trip (4-step)
/requests/post            → post a request (4-step)
/deals                    → my deals list
/deals/:id                → deal detail + chat
/profile                  → profile screen
/profile/edit             → edit profile
/notifications            → notification center
```

**Bottom Tab Bar**
```
Index 0 — Home (house icon)     → /home
Index 1 — Requests (arrow icon) → /requests (my requests)
Index 2 — Messages (chat icon)  → /deals (my deals / chat list)
Index 3 — Profile (person icon) → /profile
```

---

---

# APPENDIX B — QUALITY GATE CHECKLISTS

## Appendix B: Quality Gate Checklists

---

### /speckit.checklist  Phase 1: Auth & Verification

```
Verify:
- [ ] Register → OTP email received within 30 seconds
- [ ] Wrong OTP 5 times → account locked 10 minutes, correct error message shown
- [ ] Resend OTP before 60s cooldown → 429 response with seconds remaining
- [ ] Login with unverified email → 403 with clear message
- [ ] JWT expired → refresh token used automatically (silent)
- [ ] Refresh token expired → user logged out, redirected to login
- [ ] Suspended user login → 403 immediately, tokens blacklisted
- [ ] Verification submission → all 9 files uploaded → status = id_submitted → email sent
- [ ] Admin approves → user status = id_verified → push + email sent within 30 seconds
- [ ] Admin rejects → rejection reason shown on user profile → resubmit flow works
- [ ] Presigned document URLs: expire after 15 minutes
- [ ] Face photos: not accessible via any user-facing API endpoint
```

---

### /speckit.checklist  Phase 2: Marketplace

```
Verify:
- [ ] Unverified user tries to post trip → 403 at API level, lock icon shown in Flutter
- [ ] Post trip → visible on marketplace within 1 second
- [ ] Trip with past departure date → rejected at API (400)
- [ ] Search with fromCity + toCity + date → returns correct filtered results in <500ms
- [ ] Empty search results → illustration + message + suggestions shown (not blank screen)
- [ ] Trip/request card: verified badge only shown for id_verified users
- [ ] Expired trip (24h after departure) → not shown in marketplace, status = expired
- [ ] Edit trip with active deal → error: "Cannot edit a trip with active deals"
- [ ] Item photos: at least 1 required to publish request → blocked otherwise
- [ ] Google Places autocomplete: returns city-level results only, debounced
```

---

### /speckit.checklist  Phase 3: Deal Flow & Chat

```
Verify:
- [ ] Deal initiation: only id_verified users — 403 otherwise
- [ ] Duplicate deal (same sender+traveler+route): blocked with error
- [ ] Status transition: cannot skip states (e.g., pending_negotiation → completed directly blocked)
- [ ] Cancel after escrow held: blocked — must use dispute flow
- [ ] Handoff confirmation: requires BOTH parties to confirm (not just one)
- [ ] Chat message: delivered to other party within 200ms over WebSocket
- [ ] Chat history: older messages load on scroll up (pagination works)
- [ ] System messages: auto-created on every status transition
- [ ] Offer message: rendered as special bubble, Accept creates deal agreement
- [ ] Offline user: FCM push received within 30 seconds
- [ ] Deal chat room: only deal participants can join — unauthorized users rejected
```

---

### /speckit.checklist  Phase 4: Payments

```
Verify:
- [ ] PaymentIntent amount = agreedReward + platformCommission (server-calculated)
- [ ] Stripe webhook: signature validated — invalid signature returns 400
- [ ] Escrow held: deal moves to deal_agreed only after webhook confirms authorization
- [ ] Handoff blocked: if escrowStatus != held, handoff confirmation API returns 403
- [ ] Deal completion: Stripe capture called → walletBalance incremented atomically
- [ ] Dispute refund: Stripe cancel/refund called → sender balance restored
- [ ] Failed payment: sender can retry — new PaymentIntent created successfully
- [ ] Commission rate: read from platform_settings at deal_agreed time (not hardcoded)
- [ ] Wallet balance: accurate after multiple deal completions (no race conditions)
- [ ] Withdrawal request: cannot exceed current walletBalance
```

---

### /speckit.checklist  End-to-End Full Flow

```
Complete user journey (run before every release):

1. User A registers → receives OTP email → verifies → submits ID verification
2. Admin approves User A's verification → User A receives push + email
3. User A posts a trip: New York → London, Oct 20, 5kg capacity, $50 min reward
4. User B registers + verifies identity
5. User B posts a send request: New York → London, 2kg jacket, $80 reward
6. User A finds User B's request → taps "I Can Deliver This" → deal created
7. User A and User B negotiate via chat → User B sends $80 offer message → User A accepts
8. User B pays $80 + commission via Stripe payment sheet → escrow held
9. Both confirm handoff → deal status = item_handed_off
10. User A taps "I Delivered the Item" → User B taps "I Received My Item"
11. Deal status = completed → User A wallet credited $80
12. Both receive rating prompts → both submit ratings
13. User A's profile shows updated rating + completed trip count
14. User A requests payout → admin processes → User A notified

All steps complete without errors. All notifications delivered. All statuses correct.
```

---

*End of Passago Spec Kit*
*7 phases · 18 features · 54+ /speckit commands · P2P Delivery Marketplace*
