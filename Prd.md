# PRD — Passago: Peer-to-Peer Delivery via Travelers

**Version:** 1.1 | **Date:** May 2026 | **Status:** Draft

---

## 1. Product Overview

**Passago** is a two-sided mobile marketplace connecting **Senders** (people who need to send items) with **Travelers** (people already traveling to the destination). A Sender posts a delivery request or browses available travelers. A Traveler posts their upcoming trip and accepts delivery requests. Both meet, exchange the item, and the Traveler delivers it upon arrival.

**Core value:** cheaper than courier services, faster than postal services, and built on verified identity trust.

---

## 2. Tech Stack

| Layer | Technology |
|---|---|
| Mobile App | Flutter (BLoC, GetIt, MVVM, GoRouter) |
| Web Dashboard | React.js (Redux) |
| Backend | NestJS (REST + WebSocket) |
| Backend Hosting | Railway or Render (free tier) |
| Database | PostgreSQL via Supabase (free tier — 500MB) |
| Cache | Upstash Redis (free tier) |
| Storage | Supabase Storage (free tier — 1GB) |
| Auth | JWT + Refresh tokens |
| Payments | Stripe (international, pay-per-transaction only — no monthly fee) |
| Push | Firebase Cloud Messaging (FCM — free) |
| Maps | Google Maps Platform ($200/mo free credit) |
| Face Verification | Manual admin review (no automated AI service) |
| Email | SendGrid (free tier — 100 emails/day) |

---

## 3. User Roles

| Role | Description |
|---|---|
| Traveler | Posts trips, accepts delivery requests, delivers items |
| Sender | Posts send requests or contacts travelers directly |
| Admin | Reviews identity verifications, manages users, monitors deals |
| Super Admin | Full platform access, settings, financials |

> One account can be both Traveler and Sender — role is per-action, not per-account.

---

## 4. User States & Identity Verification

Every user goes through this lifecycle before being allowed to post or accept:

```
registered → email_verified → id_submitted → id_under_review → id_verified → active
                                                                    ↓
                                                              id_rejected → resubmit
```

**Identity verification collects:**
- Full legal name
- Date of birth
- Nationality
- ID type (passport, national ID, driver's license)
- ID front photo
- ID back photo (if applicable)
- 4 face position photos (front, left profile, right profile, look up) — manually captured by user
- Selfie holding the ID document

**Admin reviews:** ID photos + face position photos side by side. Approve or reject with a reason. User notified via push + email.

**Unverified users** can browse the app but cannot post trips, post requests, or contact travelers.

---

## 5. Core Entities

```
users
user_identity_verifications
trips                    — traveler posts a trip from A to B on date X
delivery_requests        — sender posts a request: need to send Y from A to B by date X
deals                    — a matched trip + request: agreed terms, status, tracking
deal_messages            — in-app chat per deal
deal_items               — what is being sent (description, photos, weight, category)
ratings                  — post-delivery rating (both directions)
payments                 — deal payment records
notifications
reports                  — user reports for safety
```

---

## 6. Mobile App — Screen by Screen

### 6A. Onboarding & Auth

**Splash screen:**
- App logo animation (1.5s), auto-navigates to onboarding or home if session exists

**Onboarding (first launch only):**
- 3 swipeable cards: what is Passago, how it works for senders, how it works for travelers
- CTA navigates to register

**Register screen:**
- Full name, email, password, country of residence
- "Already have account" link
- On submit: email verification code sent (6-digit OTP, 10 min expiry)
- Note: phone number collected but SMS not sent — email OTP only

**Email verification screen:**
- 6-digit OTP input
- Resend code (60s cooldown)
- On success: navigate to identity verification prompt

**Login screen:**
- Email + password
- Forgot password link → reset via email OTP
- Social login: Google (optional, phase 2)

**Identity verification flow (post-registration prompt or from profile):**

Step 1 — Personal info:
- Full name (pre-filled from registration), date of birth, nationality, ID type selector

Step 2 — ID document upload:
- Front of ID: camera capture or gallery — auto-crop guidance overlay shown
- Back of ID (if passport: skip, if national ID: required)
- Clear instructions shown: "Make sure all text is readable, no glare"

Step 3 — Face photos:
- Camera opens with animated oval face guide
- 4 positions captured sequentially with visual instruction:
  1. Look straight (front)
  2. Turn left slowly
  3. Turn right slowly
  4. Look up
- User manually taps capture button for each position
- Progress indicator shows 1/4, 2/4, 3/4, 4/4
- Note: no automated AI liveness detection — admin reviews photos manually

Step 4 — Selfie with ID:
- Camera opens, user holds ID next to their face
- Capture button

Step 5 — Review & submit:
- Thumbnails of all captured images shown
- User can retake any image
- Submit button → status changes to "قيد المراجعة"
- User notified to wait (usually within 24h)

**Verification pending screen:**
- Shown after submission: status, estimated review time, what to expect
- User can browse app but cannot post or contact

---

### 6B. Home Screen

**Layout:**
- Top bar: logo, notification bell (badge count), profile avatar
- Search bar: "From" city, "To" city, date picker
- Two tabs: **Available Travelers** and **Send Requests**

**Available Travelers tab:**
- List of trip cards: traveler avatar + name + verification badge, route (From → To), travel date, available capacity (kg), accepted item categories, response rate, rating
- Filter button: date range, item category, min rating, capacity
- Sort: nearest date, highest rating, most available capacity

**Send Requests tab:**
- List of sender request cards: sender avatar + name, route, needed by date, item description, item weight, offered reward
- Filter: date range, item category, weight

**Empty state:**
- Illustration + message + suggest adjusting filters or posting a request/trip

---

### 6C. Trip Posting (Traveler)

**Post a Trip flow — 4 steps:**

Step 1 — Route:
- Departure city (searchable with Google Places autocomplete)
- Arrival city (searchable)
- Departure date (date picker, no past dates)
- Arrival date (optional, for multi-day trips)

Step 2 — Capacity & preferences:
- Available weight capacity (kg slider, 0.5–30kg)
- Accepted item categories (multi-select): documents, clothing, electronics, food, medicine, gifts, other
- Refused items (optional text)
- Max item size (small/medium/large selector)

Step 3 — Reward & terms:
- Minimum reward expected (optional, can leave open to negotiation)
- Currency (auto-detected from country of residence, editable)
- Free text notes

Step 4 — Review & publish:
- Full summary shown
- Publish button → trip goes live immediately
- User sees their trip in "My Trips" tab in profile

---

### 6D. Send Request Posting (Sender)

**Post a Request flow — 4 steps:**

Step 1 — Route & timing:
- From city, To city (Google Places)
- Needed by date (latest acceptable delivery date)

Step 2 — Item details:
- Item category (select from list)
- Item description (text, required)
- Weight (kg, decimal input)
- Size (small / medium / large)
- Item photos (1–3 photos, required)
- Sensitive item toggle (fragile, medicine, documents)

Step 3 — Reward offer:
- Reward amount offered (Float)
- Currency
- Negotiable toggle
- Notes to traveler

Step 4 — Review & publish:
- Full summary
- Publish button → request goes live

---

### 6E. Trip & Request Detail Screen

**Trip detail:**
- Traveler profile card: photo, name, verification badge, rating (X/5 with count), member since, trips completed, response rate
- Route + date + capacity info
- Accepted categories listed as chips
- Item size accepted
- Expected reward range
- Contact CTA button (disabled if unverified — shows lock icon with explanation)
- Recent reviews from senders

**Request detail:**
- Sender profile card: same info
- Item info: category, description, weight, size, photos
- Reward offered + negotiable indicator
- "I can deliver this" CTA button

---

### 6F. Deal Flow (Negotiation → Agreement → Delivery)

**Initiating contact:**
- Traveler contacts Sender (or vice versa) via in-app message
- A deal thread is created with status: `pending_negotiation`

**Deal chat screen:**
- Chat UI: bubbles, timestamps, read receipts
- Above chat: deal summary card (route, date, item, current status)
- Pinned action bar at bottom (contextual per status):
  - During negotiation: "Suggest price" button, "Accept deal" button
  - After agreement: "Confirm item handoff" (sender), "Confirm delivery" (traveler)

**Deal statuses and transitions:**
```
pending_negotiation
  → deal_agreed         (both parties confirm terms)
  → item_handed_off     (sender confirms they gave item to traveler)
  → in_transit          (traveler has departed)
  → delivered           (traveler confirms delivery at destination)
  → completed           (sender confirms receipt — triggers rating prompt)
  → disputed            (either party raises issue)
  → cancelled           (before item_handed_off, either party can cancel)
```

**Deal agreed screen:**
- Summary: item, route, date, agreed reward, both user names
- Payment step: sender pays reward into escrow (Stripe Payment Intent)
- Once payment confirmed: status → `deal_agreed`, traveler notified

**Handoff confirmation:**
- Sender taps "I handed the item to the traveler"
- Traveler confirms receipt → status → `item_handed_off`
- Traveler notified they are now responsible for item

**Delivery confirmation:**
- Traveler taps "I delivered the item" at destination
- Sender confirms receipt → status → `completed`
- Reward released from escrow to traveler wallet
- Both prompted to rate each other

**Dispute flow:**
- Either party taps "Problem with this deal" from deal screen
- Describes issue (text + optional photos)
- Deal status → `disputed`
- Admin notified immediately
- Admin mediates via dashboard, can release or refund escrow

---

### 6G. Ratings & Reviews

- Prompted after deal `completed`
- 1–5 stars + text review (optional)
- For Sender rating Traveler: punctuality, item care, communication
- For Traveler rating Sender: item accuracy, communication, payment speed
- Ratings visible on profile, averaged
- Cannot rate until deal is `completed`

---

### 6H. Profile & My Activity

**Profile screen:**
- Avatar (editable), name, country, member since, verification badge
- Rating summary: average + count
- Stats: trips completed, deliveries sent, deals total
- Tabs:
  - My Trips: list of posted trips with status and quick actions
  - My Requests: list of posted send requests
  - My Deals: all deals (as traveler and sender) with status
  - Reviews: received reviews
- Wallet section: current balance (released rewards), withdrawal button
- Edit profile button
- Identity verification status card (if pending/rejected: action CTA)

---

### 6I. Notifications

- Push notifications for: new deal message, deal status change, identity verification result, new traveler matching a saved search, payment confirmation, review received
- In-app notification center: chronological list, unread badge, tap navigates to relevant screen

---

## 7. Admin Dashboard — Screen by Screen

### 7A. Dashboard Home

**KPI cards:**
- Total users (total, verified, pending, rejected)
- Active trips today
- Active send requests today
- Deals in progress
- Deals completed this month
- Disputed deals (clickable → disputes screen)
- Total platform revenue this month (commission)
- New registrations today

**Charts:**
- User growth (line, last 12 months): total vs verified
- Deals per day (bar, last 30 days)
- Revenue per month (bar, last 12 months)
- Deals by country pair (horizontal bar: top 10 routes)
- Verification funnel (funnel chart: registered → email verified → ID submitted → verified)

**Recent activity feed:**
- Last 20 events: new registration, ID submitted, deal created, dispute raised, deal completed

---

### 7B. Identity Verification Queue

**Main view:**
- Table of pending verifications sorted by submission date (oldest first)
- Columns: user name, country, ID type, submitted at, time waiting
- Filter: status (pending / approved / rejected), country, date range
- Search by name or email

**Verification detail view (full screen):**

Left panel — User info:
- Name, email, phone, country, date of birth, registration date, ID type declared

Center panel — Documents:
- ID front (zoomable)
- ID back (zoomable, if applicable)
- Selfie with ID (zoomable)

Right panel — Face photos:
- 4 face position photos in a 2×2 grid
- Each labeled: front, left, right, up
- Admin manually confirms face matches ID photo

Action bar at bottom:
- Approve button → status → id_verified, push + email sent to user
- Reject button → opens rejection reason modal (predefined reasons + custom text) → status → id_rejected, push + email sent with reason
- Request resubmission → specific document retake requested

**Bulk actions:**
- Select multiple pending → bulk approve

---

### 7C. Users Management

- Full user table: name, email, country, status, verification status, registration date, trips count, deals count, rating
- Search by name, email, phone
- Filter: country, verification status, account status, date range
- Click user → user detail page:
  - Full profile info
  - Verification status + documents
  - All trips posted
  - All send requests posted
  - All deals (with status)
  - All reviews received
  - Payment history
  - Actions: suspend, unsuspend, soft delete, send notification

---

### 7D. Trips Management

- Table of all trips: traveler name, from, to, date, capacity, status, deals linked
- Filter: date range, country pair, status
- Click trip → trip detail: full info + linked deals

---

### 7E. Deals Management

- Table of all deals: deal ID, sender name, traveler name, route, status, item category, agreed reward, created date
- Filter: status, date range, country pair, disputed only
- Click deal → deal detail:
  - Full deal timeline (status history with timestamps)
  - Both user profiles side by side
  - Item info + photos
  - Chat log (read-only)
  - Payment status (escrow held / released / refunded)
  - Dispute info if applicable
  - Admin actions: release escrow to traveler, refund to sender, mark resolved, add admin note

---

### 7F. Disputes Management

- Table of open disputes: deal ID, raised by, route, status, raised at, days open
- Sorted by oldest first (urgency)
- Each dispute detail shows full deal context + dispute description + photos submitted
- Admin resolution actions: release escrow, partial refund, full refund, mark resolved
- Resolution notes (internal, not shown to users)
- User notification on resolution (push + email)

---

### 7G. Reports & Safety

- User reports table: reporter, reported user, reason, description, date
- Filter: reason category, date, status (open / reviewed / actioned)
- Click report → reported user profile + report detail
- Actions: warn user (automated message), suspend, dismiss report

---

### 7H. Platform Settings (Super Admin only)

- Commission rate (% taken from each deal reward)
- Supported countries list (add/remove)
- Supported item categories (add/remove/rename)
- Minimum and maximum deal reward amounts per currency
- Identity verification settings: toggle auto-approval for certain ID types + countries
- Announcement banner: push a global in-app announcement to all users
- Maintenance mode toggle

---

## 8. Database Schema

```sql
users
  id, email, phone, passwordHash, fullName, country, avatarUrl,
  status (registered|email_verified|id_submitted|id_under_review|id_verified|id_rejected|suspended),
  walletBalance (Float), createdAt, updatedAt, deletedAt

user_identity_verifications
  id, userId, idType, idFrontUrl, idBackUrl, selfieWithIdUrl,
  facePosition1Url, facePosition2Url, facePosition3Url, facePosition4Url,
  status (pending|approved|rejected), reviewedBy (adminUserId),
  rejectionReason, submittedAt, reviewedAt

trips
  id, travelerId, fromCity, fromCountry, fromLat, fromLng,
  toCity, toCountry, toLat, toLng, departureDate, arrivalDate,
  availableCapacityKg (Float), acceptedCategories (array),
  maxItemSize (small|medium|large), minReward (Float nullable),
  currency, notes, status (active|expired|cancelled), createdAt, deletedAt

delivery_requests
  id, senderId, fromCity, fromCountry, toCity, toCountry,
  neededByDate, itemCategory, itemDescription, itemWeightKg (Float),
  itemSize, itemPhotoUrls (array), rewardOffered (Float),
  negotiable (bool), currency, notes,
  status (active|matched|cancelled|expired), createdAt, deletedAt

deals
  id, tripId (nullable), requestId (nullable), travelerId, senderId,
  fromCity, toCity, agreedReward (Float), currency,
  status (pending_negotiation|deal_agreed|item_handed_off|in_transit|
          delivered|completed|disputed|cancelled),
  escrowPaymentIntentId, escrowStatus (pending|held|released|refunded),
  createdAt, updatedAt

deal_messages
  id, dealId, senderId, content, type (text|system|offer),
  offeredAmount (Float nullable), read (bool), createdAt

deal_items
  id, dealId, category, description, weightKg (Float),
  size, photoUrls (array), sensitiveFlag (bool)

ratings
  id, dealId, raterId, ratedUserId,
  role (rating_traveler|rating_sender),
  score (1-5), comment, createdAt

payments
  id, dealId, payerId, amount (Float), currency,
  stripePaymentIntentId,
  status (pending|succeeded|failed|refunded),
  type (escrow|release|refund), createdAt

reports
  id, reporterId, reportedUserId, dealId (nullable),
  reason, description,
  status (open|reviewed|actioned), adminNote, createdAt

notifications
  id, userId, type, title, body, data (JSONB), read (bool), createdAt
```

---

## 9. Backend — NestJS Modules

```
AuthModule          — register, login, OTP, JWT, refresh tokens
UsersModule         — profile, wallet, stats
VerificationModule  — ID submission, face photos upload, admin review
TripsModule         — CRUD trips, search, filters, expiry cron
RequestsModule      — CRUD send requests, search, filters
DealsModule         — deal creation, status transitions, escrow logic
MessagesModule      — real-time chat via WebSocket (Socket.io)
PaymentsModule      — Stripe PaymentIntents, escrow, release, refund
RatingsModule       — post-deal ratings
ReportsModule       — user safety reports
NotificationsModule — FCM push, in-app notifications
AdminModule         — dashboard KPIs, verification queue, user management
SearchModule        — full-text + geo search across trips and requests
```

---

## 10. Flutter App Architecture

```
lib/
  core/
    di/              — GetIt service locator
    router/          — GoRouter route definitions + guards
    network/         — Dio HTTP client, interceptors, token refresh
    storage/         — Secure storage (JWT), local preferences
    utils/

  features/
    auth/            — login, register, OTP, forgot password
    onboarding/      — first-launch screens
    verification/    — ID upload, face photos, status screen
    home/            — search, traveler list, request list
    trips/           — post trip, my trips, trip detail
    requests/        — post request, my requests, request detail
    deals/           — deal list, deal detail, deal chat
    profile/         — profile view, edit, reviews, wallet
    notifications/   — notification center

  each feature follows MVVM:
    data/            — repository impl, API datasource, models
    domain/          — entities, repository interfaces, use cases
    presentation/    — BLoC, pages, widgets
```

---

## 11. Security & Trust

- All ID documents stored in private Supabase Storage bucket — presigned URLs only, 15-minute expiry
- Face position photos never shown to other users — admin only
- Chat messages encrypted at rest
- Escrow: sender's payment held by Stripe until deal completed or refunded
- Unverified users cannot: post trips, post requests, contact travelers, accept deals
- Suspended users immediately logged out, all active trips/requests hidden
- Rate limiting: OTP requests (3/hour), login attempts (5/15min), contact requests (10/hour)
- OTP delivery via email only (no SMS) — SendGrid free tier (100 emails/day)

---

## 12. Development Phases

| Phase | Scope | Est. Effort |
|---|---|---|
| 1 | Auth, Identity Verification, Admin verification queue | 3–4 weeks |
| 2 | Trip posting, Request posting, Search & Browse | 3–4 weeks |
| 3 | Deal flow, In-app chat, Deal status machine | 4–5 weeks |
| 4 | Payments (Stripe escrow), Wallet, Release/Refund | 3–4 weeks |
| 5 | Ratings, Reports, Notifications | 2–3 weeks |
| 6 | Admin Dashboard (full) | 3–4 weeks |
| 7 | Polish, performance, security audit, store submission | 2–3 weeks |