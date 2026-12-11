# V8.8 — Salmon-Fuchsia theme

Reference colors: `#a30052` and `#e9b1a0`. Layout, logo and backend retained from V8.7.

## Version 8.7 color theme

Uses the supplied palette: #D6FFF6, #231651, #4DCCBD, #2374AB, #FF8484. White and subtle neutral shades support legibility. Retains the V8.6 logo, layout and application logic.

# V8 — UPI and Cash on Delivery only

In /admin → Payment settings, enable Direct UPI, enter your real merchant UPI ID and registered payee name, and save. Customers choose Direct UPI at checkout, then My Orders → Scan & pay / Submit reference. The QR is generated locally with the exact order total; mobile customers may use the UPI app link. Customers submit a 12-digit UPI reference. Admin must check actual bank credit, recipient, amount and reference before clicking Verify bank credit. No automatic verification, refund, reference correction or direct-UPI cancellation workflow is provided; reconcile these cases manually before launch. Direct UPI pending orders reserve stock. Use a merchant UPI account approved for your business. No real payment has been tested.

# Guru Auto Spare Parts
A runnable full-stack e-commerce starter for Indian motorcycle and scooter spare parts. Node.js 22.13+ (built-in HTTP server and SQLite), HTML/CSS/JavaScript. No third-party packages required.

## Start on Windows
1. Install Node.js 22 LTS or newer from https://nodejs.org/.
2. Extract this ZIP, open the extracted folder in VS Code, and open Terminal.
3. Run `npm start`.
4. Open http://localhost:3000.
5. The first startup prints a randomly generated admin password and the admin email `admin@guru.local`. Save the password securely. Sign in at http://localhost:3000/admin.

To choose your own admin password before first startup in PowerShell:
```powershell
$env:ADMIN_EMAIL = 'admin@example.com'
$env:ADMIN_PASSWORD = 'ChooseYourOwnStrongPassword!'
npm start
```
These only apply when the database has no admin. Data is persisted in `data/store.db`. Do not delete this file to reset a real shop. `PORT`, `DB_PATH` and `SECURE_COOKIE=1` are optional environment variables. For production use HTTPS and secure cookies.

## Test
Run `npm test` for isolated API integration tests. The test database is temporary and does not affect shop data.

## Working features
- Customer registration/login/logout, hashed passwords, server-side session cookies, admin role checks.
- Search, brand/model/category filters, price sorting, product details, persistent browser cart, wishlist, verified-purchase reviews.
- COD checkout with Indian PIN and phone format validation, server-side pricing and inventory checks, transaction-based stock updates, flat ₹79 shipping below ₹999.
- Customer order history, status/tracking reference, cancellation, return request, print receipt.
- Admin inventory/product create/edit/deactivate, image URL, customer list, sales summary, low-stock count, order fulfillment and tracking updates.
- SQLite persistence; sample catalogue with illustrative SVGs. Product fitment, prices, tax treatment and stock are samples only.

## Before public launch
This is not a production-certified or hosted service. Add a real verified catalogue, product photos, OEM fitment and SKU mapping, business contact details, legal/returns/privacy pages, tax/GST configuration, proper tax invoices, payment reconciliation and refund procedures, shipping provider APIs and serviceability, email/SMS notifications, password recovery and verification, rate limiting, security review, backup/restore procedures, observability, load and browser testing. The current tracking is manual and COD refunds are manually handled. Do not automatically restock damaged returned goods; inspect them before confirming Returned. The current implementation assumes returned goods can be restocked. Use persistent storage and a single server process; migrate to PostgreSQL for scaled multi-instance deployment. No real payment or courier API is enabled.

## Version 2: OTP and homepage
- Full-bleed homepage banner, Newly Arrived (most recently added product IDs), Popular Products (units ordered, excluding cancelled and returned orders; featured fallback before sales), searchable catalogue.
- Customers can create an account and sign in with an Indian mobile number or email. These are separate identities; linking them is not implemented. Existing email customers can sign in with email OTP. Admins retain password login.
- Local mode: `npm start`, open http://localhost:3000, select signup or sign-in, request OTP and read the six digits from the terminal. No real SMS/email is sent. Codes expire in five minutes, are single use, limited to five verification attempts, and resend is limited to once per minute and five per hour per contact. IP requests are also limited. Restarting invalidates pending codes unless a stable OTP_SECRET is supplied.
- Production: set NODE_ENV=production, SECURE_COOKIE=1, OTP_DELIVERY=webhook, OTP_SECRET (a long random secret), OTP_WEBHOOK_URL (HTTPS), OTP_WEBHOOK_TOKEN. The webhook must be implemented or configured by your business to accept POST JSON `{channel,contact,code,expiresIn}` with a bearer token and actually send the message via an SMS/email provider. Return HTTP 2xx on success. No provider account or live delivery is included. In production OTP requests fail closed without configuration; unverified password registration is disabled, and customer password login is disabled. Local legacy password endpoints remain for backward compatibility/testing. Never deploy local mode publicly. Indian SMS may require DLT registration and approved templates. Use HTTPS, replace admin credentials, and conduct security review before launch.
- Upgrade: stop the old server, back up `data/store.db` (and any WAL files), extract this version into a new directory and copy the backed-up database into its `data/` directory. Schema changes are applied on startup. Do not overwrite an existing database.
- Test: `npm test` verifies existing commerce workflows and OTP API signup/signin, wrong code, replay and cooldown. Browser visual testing and actual provider delivery have not been performed.

## Administrator access
Run `npm run reset-admin` if you need a new administrator password. Open `/admin` directly.

## Version 4: private-entry administration
The storefront contains no administrator login or dashboard link. Open `/admin` directly (locally http://localhost:3000/admin; after configuring the domain and HTTPS, https://guruautospareparts.com/admin). Admin logout stays in the admin portal. Customer OTP login remains on the storefront. Admin API authorization remains enforced. Hiding links is not itself a security control.

## Version 6 — Shipment dispatch and tracking
Admin: open `/admin`, confirm and pack the order, then select Shipped and enter courier and AWB. Optionally enter a courier HTTPS tracking link and expected delivery date. Save; later select Out for delivery and Delivered. Customers open My orders and Refresh tracking to see the staff-managed timeline and courier link. No live courier API or automatic dispatch booking is configured. Existing databases are migrated on startup; old events are not fabricated. Back up data/store.db before upgrading. Dates in history are UTC. Only direct UPI and COD are offered for new orders. Historical gateway orders are preserved; reconcile any outstanding legacy payments externally before upgrading. No gateway credentials are needed.

## V8.1 — Local order lifecycle and customer messages

Run with Node.js 22.13+ using `npm start`; no dependencies to install. On a fresh database the admin password appears in the terminal. On an existing database stop the server and run `npm run reset-admin` if necessary. Open http://localhost:3000 (customer) and http://localhost:3000/admin (admin). Use two browser profiles or an incognito window so the two sessions do not overwrite one another. Back up the old `data/store.db` with the server stopped before copying it into this version. New notification tables and triggers are created automatically; historical orders are not backfilled.

1. Admin: add/edit product, set price/stock and active status; enable COD or configure a valid merchant UPI ID.
2. Customer: register with mobile/email OTP (local OTP appears in server terminal), add product to cart and checkout. Order placement creates an inbox message and reserves stock. UPI opens the QR dialog, and the customer submits a reference. Admin verifies actual bank credit before confirming.
3. Admin: refresh dashboard, select the order, confirm, pack, enter courier/AWB/tracking HTTPS URL/estimated delivery, dispatch, mark out for delivery, then delivered. Use Save shipment update at each stage. COD is marked collected on delivery; verify collection with courier before marking delivered.
4. Customer: Messages shows persistent order/payment/shipment messages and unread count. My Orders shows tracking timeline and courier link. Refresh tracking for changes; inbox and unread count refresh every 8 seconds while signed in. Admin message log shows recent events and webhook status.
5. `npm test` runs API tests including lifecycle notifications, privacy, unread/read, duplicate updates, UPI and OTP.

### Actual SMS or email order messages (optional)
Local inbox works without credentials; no real SMS/email is sent by default. To send external notifications, implement an HTTPS adapter to your SMS/email provider, and set NOTIFY_DELIVERY=webhook, NOTIFY_WEBHOOK_URL and NOTIFY_WEBHOOK_TOKEN in .env. Restart the server. The adapter receives POST JSON `{id, orderId, channel, contact, message, kind}` with `Authorization: Bearer <token>` and `Idempotency-Key: guru-notification-<id>`. The registered mobile or email is used, not an unverified alternate shipping contact. Return 2xx only after accepting a message. The adapter must deduplicate by idempotency key and handle provider credentials/templates, consent, and delivery receipts. The server polls every 5 seconds while running, retries failures up to five attempts with backoff, and records accepted/failed status. Accepted does not mean delivered. Enabling the webhook can send previously queued messages; review existing records before enabling. OTP delivery is a separate configuration. No real external delivery or courier API is included/tested. Run only one local server per database.

### Remaining limitations
Manual courier updates (not GPS/live courier integration), manual UPI reconciliation and refunds, no cancellation of Direct UPI orders until reconciliation workflow is implemented, no automatic release of unpaid stock reservations. This is a local prototype; do not expose it publicly without production security and payment/notification testing.

## V8.2 — Buy Now and guest checkout (local)
- Buy Now appears below Add to cart on product cards and detail pages. It opens checkout for one unit of that product only; your existing cart remains unchanged. Cart checkout also supports guests. Out-of-stock products cannot be purchased.
- Guests enter name, 10-digit mobile, street, city, state and PIN, and select COD or configured Direct UPI. No signup or OTP is required. Optional sign-in uses the existing OTP flow and returns to the selected checkout (address entries may need to be re-entered).
- A guest order creates an isolated internal guest identity and a random HTTP-only browser cookie valid for 30 days; it does not register a login account or claim an existing mobile account. Keep the same browser and cookies for Track orders, Messages, UPI reference submission and receipt. Signing into a customer account shows that account's orders; signing out restores the guest session if it is still valid. Guest orders are not automatically merged into accounts. No cross-device recovery; save the order number and receipt and contact store staff if access is lost. A mobile number is not sufficient to access any order.
- Admin workflow remains unchanged; all guest and account orders are shown in Order management with shipping contact details. Guest identities are excluded from registered customer counts. For configured external notifications, guests can opt in at checkout to messages to their supplied (unverified) mobile number; no SMS is sent by default. Add verified delivery contacts and anti-abuse measures before enabling external messaging publicly.
- `npm test` covers guest COD, guest UPI QR and reference submission, admin verification, delivery notifications and isolation of guest/account orders. Three API suites passed. Browser end-to-end test could not run because the test browser blocked localhost navigation. Real UPI transfers and external messages remain untested.
- Local setup: Node.js 22.13+, stop the old server, back up and optionally copy the old database into data/store.db, run `npm run reset-admin` if necessary, then `npm start`. Open http://localhost:3000 and http://localhost:3000/admin in separate browser profiles. Enable Direct UPI and COD in admin payment settings and supply your own merchant UPI ID. No Razorpay or external database is needed.
