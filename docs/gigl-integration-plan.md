# GIG Logistics (GIGL) API Integration — Plan & Assessment

**Status:** Planning. Blocked on production/sandbox credentials (see "Access request" at the
bottom). No code has been written yet — this document is the design that implementation
follows once GIGL issues sandbox keys.

---

## 1. Codebase assessment

Lion FM is a Flutter app (listener + admin shells) backed by Firebase (Firestore, Auth,
Cloud Functions, FCM, Storage) and hosted on Vercel. The relevant existing patterns that
this integration will reuse rather than reinvent:

### External-API pattern already in the codebase (Paystack)

The Paystack integration is the template to copy. It cleanly separates secrets from the app:

- **Secret credentials live only in Cloud Functions config** — never in the app or Firestore.
  Set via `firebase functions:config:set paystack.secret="..."`. The app never sees the key.
- **`functions/index.js`** holds a small raw-HTTPS helper (`paystackRequest`) and callable
  functions (`initPaystackTransaction`, `verifyPaystackPayment`) plus an `onRequest` webhook
  (`paystackWebhook`) that verifies a signature before trusting the payload.
- **A thin Dart service** (`lib/data/services/paystack_service.dart`) calls the callables via
  `FirebaseFunctions.instance.httpsCallable(...)` and returns a sealed `PaymentResult`.
- **State is tracked in Firestore** (`payment_attempts`, `tickets`) and every state change is
  written to `admin_audit_logs` via a `writeAuditLog` helper.

GIGL must follow this exact shape: GIGL credentials in Functions config, GIGL HTTP calls in
Cloud Functions, a `GiglService` Dart wrapper over callables, shipment state in Firestore,
and audit logging.

### Other relevant facts

- **`dio: ^5.4.3`** is already a dependency — but per the pattern above, outbound GIGL calls
  happen **server-side in Cloud Functions** (Node `https`), not from the Flutter client, so the
  GIGL token never reaches the device. `dio` is only needed client-side if we later add
  non-secret calls.
- **Admin shell** (`AdminShell`, sidebar nav, `/admin/**`) is where a "Shipments" manager
  screen slots in. Routes are registered in `lib/core/navigation/app_router.dart`; nav items in
  `lib/screens/admin/admin_shell.dart`. Existing manager screens (events, ads, news) are the
  UI template.
- **Role model:** `superAdmin > stationManager > broadcaster > unnAdmin` (+ `platformOwner`).
  Firestore rules expose helpers `isSuperAdmin()`, `isStationManager()`, `isBroadcaster()`,
  `isAnyAdmin()`. Shipment creation should require at least `isStationManager()`.
- **Payments** already compute a kobo amount server-side and open a Paystack authorization URL
  via `url_launcher`. A merch/physical-goods checkout extends this same flow with a new
  `productType`.
- **No physical-goods commerce exists today.** The app sells digital things only (premium
  subscription, event tickets, station subscriptions). GIGL therefore introduces a **new
  "physical fulfilment" capability**. See the scoping decision below.

### Scoping decision — what are we shipping?

The requirement ("manage the shipping") implies physical parcels, but the app has no product
catalog yet. The recommended framing is a **generic `shipments` module** whose first driver is
a lightweight **merch / physical-prize order flow**:

- **Merchandise** — Lion FM branded items (tees, caps, etc.) sold to listeners.
- **Physical prizes** — items shipped to request-line / competition winners.

The `shipments` collection is designed to attach to any fulfillable entity (`orderId`,
`ticketId`, or a free-form `reference`), so we can start with admin-created shipments and layer
a listener checkout on top later without re-architecting.

> **Open question for the product owner:** Is the first use case (a) a public merch store with
> listener checkout, or (b) admin-only shipping of prizes/merch to named recipients? Phase 2
> delivers (b); Phase 3 adds (a). Confirm before Phase 3.

---

## 2. GIGL API — what to expect

Exact request/response contracts are confirmed against the **sandbox docs GIGL provides with
the keys** — treat the below as the shape to build against, not gospel. GIG's third-party API
(the one behind the GIGGo CLASS plan) typically exposes:

1. **Authentication** — a login endpoint (username/password or API key) that returns a
   **bearer token with an expiry**. All other calls send `Authorization: Bearer <token>`.
2. **Service centres / stations** — list of GIGL locations (for origin selection and
   station-to-station shipments).
3. **Price / quote** — compute delivery cost + ETA from origin, destination, weight, and
   dimensions/value.
4. **Create shipment (capture)** — book a waybill; returns a **waybill number** used for
   tracking and pickup.
5. **Track** — status/history for a waybill number.
6. (Sometimes) **status callbacks/webhooks** for delivery updates.

Design consequence: we need **token caching + refresh-on-401** in the Cloud Functions layer,
and a **sandbox base URL** distinct from production, both switched by Functions config.

---

## 3. Target architecture

```
Flutter app (admin + listener)
   │  httpsCallable(...)                     ┌─ secrets: gigl.username / password / apikey
   ▼                                         │           gigl.env (sandbox|live)
Cloud Functions (functions/index.js) ────────┘
   │  Node https → GIGL API (login, quote, capture, track)
   │  token cache in admin_config/gigl_runtime (or in-instance memory)
   ▼
Firestore
   orders/ (optional)   shipments/   admin_audit_logs/
   ▲
   └─ Firestore streams → repositories → Riverpod providers → UI
```

### 3.1 Cloud Functions (server-side; holds all GIGL secrets)

Add to `functions/index.js`, mirroring the Paystack helpers:

- `giglRequest(method, path, body, token)` — raw-HTTPS helper (like `paystackRequest`), base
  host chosen from `functions.config().gigl.env`.
- `getGiglToken()` — logs in, caches the token + expiry in `admin_config/gigl_runtime`
  (or memoized per instance), refreshes when expired or on a 401.
- `giglGetQuote` (callable, `isSignedIn` / admin) — origin + destination + parcel → price + ETA.
- `giglCreateShipment` (callable, **admin only**) — validates input, books the waybill,
  writes a `shipments/{id}` doc (`status: 'booked'`, `waybillNumber`, `cost`, addresses),
  audit-logs `shipment_created`. **Idempotency:** guard with a client-supplied
  `idempotencyKey`/`orderId` so a retry never books two waybills.
- `giglTrackShipment` (callable) — waybill → normalized status + history; updates the shipment
  doc's `status`/`trackingHistory`.
- `giglListStations` (callable, cached) — service centres for dropdowns.
- **Status sync** — either `giglWebhook` (`onRequest`, verify a shared secret/signature before
  trusting) if GIGL supports callbacks, or a `functions.pubsub.schedule(...)` poller that
  refreshes in-transit shipments every N minutes. On a terminal status change, enqueue an FCM
  message via the existing `notification_queue` collection so the recipient is notified.

Config:
```bash
firebase functions:config:set \
  gigl.username="..." gigl.password="..." gigl.apikey="..." gigl.env="sandbox"
# switch to gigl.env="live" only after sandbox sign-off
```

### 3.2 Dart layer (client)

- **Models** — `lib/data/models/shipment_model.dart`, `shipping_address_model.dart`, and
  (if merch) `order_model.dart` + `order_item_model.dart`. Follow the existing
  `fromFirestore` / `toFirestore` style (see `event_model.dart`).
- **Service** — `lib/data/services/gigl_service.dart`, mirroring `PaystackService`: methods
  `getQuote(...)`, `createShipment(...)`, `trackShipment(...)`, `listStations()`, each calling
  the matching callable and returning a sealed result type (`ShipmentResult` /
  `QuoteResult`).
- **Repository** — `lib/data/repositories/shipment_repository.dart` streaming `shipments`
  (admin: all; listener: `where userId == uid`).
- **Provider** — `lib/providers/shipment_provider.dart` (`StreamProvider`), matching existing
  provider style.

### 3.3 UI

- **Admin (Phase 2):** `lib/screens/admin/shipment_manager_screen.dart` — list shipments with
  status chips, "New shipment" form (recipient address, parcel weight/dims, origin station,
  live quote preview, create → waybill), and a tracking detail view. Register route
  `/admin/shipments` in `app_router.dart` and add a "Shipments" nav item to `AdminShell`.
- **Listener (Phase 3, if merch):** product/checkout screen → address form → quote → pay
  (Paystack) → order confirmation → "Track my order" screen driven by `giglTrackShipment`.

### 3.4 Firestore data model

`shipments/{shipmentId}`:
```
userId, orderId?, reference?, waybillNumber, status,
origin: { stationCode, ... },
recipient: { name, phone, addressLine, city, state, ... },
parcel: { weightKg, description, valueNGN, dimensions? },
costNGN, giglRaw (last raw response), trackingHistory[],
createdBy, createdAt, updatedAt
```

`orders/{orderId}` (only if the merch flow is built):
```
userId, items[], subtotalNGN, shippingNGN, totalNGN,
shippingAddress{}, paymentReference, paymentStatus, shipmentId?, createdAt
```

**Rules** (`firestore.rules`) — add:
```
match /shipments/{doc} {
  allow read:   if isAnyAdmin() || (isSignedIn() && resource.data.userId == request.auth.uid);
  allow write:  if isStationManager();   // creation/mutation flows through Cloud Functions
}
match /orders/{doc} {
  allow create: if isSignedIn() && request.resource.data.userId == request.auth.uid;
  allow read:   if isAnyAdmin() || (isSignedIn() && resource.data.userId == request.auth.uid);
  allow update, delete: if isSuperAdmin();
}
```
(Cloud Functions use the Admin SDK and bypass rules, so server-driven writes are unaffected.)

**Indexes** (`firestore.indexes.json`) — `shipments` by `status` + `createdAt`, and by
`userId` + `createdAt`.

### 3.5 Payment tie-in (merch, Phase 3)

Extend the existing Paystack flow rather than adding a second payment path:
- Add `productType: 'merch_order'` to `initPaystackTransaction`; server computes
  `amount = items subtotal + shipping quote` and stores an `orders` draft.
- On `verifyPaystackPayment` / `paystackWebhook` `charge.success`, mark the order paid and call
  the shipment-creation logic to book the GIGL waybill, then FCM-notify via `notification_queue`.

---

## 4. Rollout phases

| Phase | Scope | Depends on |
|------|-------|-----------|
| **0** | Obtain sandbox + production keys (send access-request email, complete GIGL enterprise verification) | GIGL enterprise team (~1–2 weeks) |
| **1** | Cloud Functions: `giglRequest`, token cache/refresh, `giglGetQuote`, `giglCreateShipment`, `giglTrackShipment`, `giglListStations`; verified against **sandbox** | Sandbox keys |
| **2** | Data model + rules + indexes + **admin Shipments manager** (create/track manually) | Phase 1 |
| **3** | Listener merch/checkout + Paystack `merch_order` + address capture + order tracking | Phase 2 + product sign-off |
| **4** | Status automation (webhook or scheduled poller) + FCM notifications; **switch `gigl.env` to live** and go-live with production keys | Phases 1–3 + prod keys |

Each phase ends with `flutter analyze` at 0 issues (repo rule) before commit.

## 5. Risks / watch-list

- **Token expiry / 401 handling** — must refresh transparently; don't cache a dead token.
- **Sandbox vs production base URLs & keys** — gate strictly on `gigl.env`; never ship `live`
  by default. Mirror the Paystack "test first, real money later" caution.
- **Idempotency** — a retried `giglCreateShipment` must not double-book a waybill; key on
  `orderId`/`idempotencyKey` and check for an existing shipment first.
- **Address & phone validation** — GIGL rejects malformed Nigerian addresses/phone formats;
  validate before calling.
- **Cost reconciliation** — the price quoted to the customer must match what GIGL charges at
  booking; re-quote server-side at booking time, don't trust a stale client quote.
- **Location codes** — GIGL uses its own station/service-centre codes; cache the station list
  and map to friendly names in the UI.
- **Contract drift** — the exact field names come with the sandbox docs; keep the raw GIGL
  response in `giglRaw` during early phases for debugging.

---

## Appendix A — API access request email (Step 4)

Sent to **APIpartnership@giglogistics.com** to request sandbox + production API access. Steps
1 (GIGGo merchant profile) and 2 (CLASS plan subscription) are complete; this email covers
step 4 and references the step-3 corporate documents. Replace every `[...]` placeholder before
sending.

> **Subject:** API Access Request — [Adamobi / Registered Company Name] (CLASS Plan Merchant)
>
> Dear GIG Logistics API Partnership Team,
>
> We would like to request API access (sandbox and production credentials) to integrate GIG
> Logistics into our platform for managing shipments and deliveries.
>
> **Company details**
> - Registered company name: [Adamobi / full registered name]
> - GIGGo merchant account (email / phone / merchant ID): [merchant account identifier]
> - Subscription plan: CLASS Plan (active)
> - Business: Lion FM — we intend to use the API to book, price, and track deliveries of
>   merchandise and prizes to our customers across Nigeria.
> - Website: https://lionfm.online
>
> **Integration overview**
> We plan to use the API for real-time delivery pricing/quotes, shipment (waybill) creation,
> and tracking, called server-side from our backend. Estimated volume: [e.g. ~[N] shipments/month].
>
> **Corporate documents (attached)**
> - CAC Registration Certificate
> - Tax Identification Number (TIN): [TIN]
> - Signed API Service Agreement — [attached / please share the agreement for us to sign]
>
> Please let us know if any additional documentation is required to complete enterprise
> verification, and kindly advise on the timeline for issuing sandbox and production keys.
>
> Thank you for your support. We look forward to partnering with GIG Logistics.
>
> Best regards,
> [Full name]
> [Title], [Adamobi / company name]
> [Phone] · [Email]

**Before sending, confirm you have:** the CAC certificate PDF, TIN, and the signed API Service
Agreement (if GIGL's legal team has already provided it — otherwise the email asks them to send
it). Attach the CAC certificate and, if already signed, the service agreement.
