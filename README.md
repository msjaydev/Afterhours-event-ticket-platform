# AFTERHOURS

AFTERHOURS is an event discovery and ticketing site with organizer accounts, persistent event listings, ticket inventory and Paystack checkout.

## Requirements
- Node.js 22.13 or newer (uses built-in node:sqlite).
- A persistent writable disk for the SQLite database.
- A Paystack merchant account and API keys for live payments.

## Run locally
1. Copy .env.example to .env.
2. Add a Paystack test secret key to PAYSTACK_SECRET_KEY. Leave the placeholder to keep checkout disabled.
3. Run npm start and open http://localhost:4174.

The database schema is created automatically. Demo events are seeded once into an empty database. Organizer accounts and new events remain saved in data/afterhours.sqlite across server restarts.

## Organizer features
- Registration and login with scrypt password hashes and HttpOnly SameSite session cookies.
- Create events and set Standard and VIP ticket capacities.
- Review sold, reserved and available stock; update capacity without reducing it below sold/reserved tickets.
- Checkout reserves inventory transactionally. Pending reservations expire after 30 minutes. Late successful payments are rechecked against remaining stock and flagged for refund review if stock cannot be allocated.

## Customer and admin dashboards
- Visitors can create a customer account from **My account**. Customers can view their booking history, ticket line items, payment status and total confirmed spend.
- Organizer accounts retain the event publishing and ticket-inventory dashboard.
- Admin accounts have a separate control room with platform totals, paid revenue, event publishing moderation, user-role management and recent orders. Admin API routes enforce the `admin` role on the server.
- Bootstrap the first admin by setting `ADMIN_EMAIL` and a strong `ADMIN_PASSWORD` (at least 16 characters) in the private `.env` file before starting the server. The password is scrypt-hashed in SQLite; it is never returned by an API. If that email already exists, startup promotes it to admin and resets its password to the configured value. Keep `.env` private and rotate the password by changing it there.
- Example local admin email: `admin@afterhours.local`. Use the password you set in `ADMIN_PASSWORD`; do not use this example email on a public deployment.

## Admin homepage management
- Open `/admin/dashboard` and sign in with an administrator account.
- The **Home page management** section controls the homepage headline, introduction, hero image, four category images, and up to eight additional feature cards. Feature cards can be hidden or removed.
- The **Event prices and images** section lets admins update event starting prices, individual ticket-type prices, and event artwork. New prices apply to future checkouts; existing orders and pending reservations retain their original locked amounts.
- Images can be supplied as HTTPS URLs or uploaded as JPG, PNG or WebP files up to 4 MB. Uploaded images are stored in `data/uploads`; keep the data directory on persistent storage and include it in backups.
- Admin-only APIs: `GET /api/admin/site-content`, `PUT /api/admin/site-content`, `POST /api/admin/uploads`, and `PATCH /api/admin/tickets/:id`. Public homepage content is read from `GET /api/site-content`.

## Paystack test setup
1. Sign in to the Paystack Dashboard and switch to **Test Mode**.
2. Open Settings → API Keys & Webhooks (or Developers → API configuration) and reveal/copy the **Test Secret Key** (`sk_test_...`). Keep it private.
3. In the project root, copy `.env.example` to `.env` and set `PAYSTACK_SECRET_KEY=sk_test_...`. Keep `.env` out of Git and never paste the key into chat or browser code.
4. Set `APP_URL` to the current app origin. For localhost checkout callbacks, `http://localhost:4174` is sufficient.
5. Restart the server with `npm start`, then run a checkout from the public event page. Paystack redirects back to `/?payment=callback&reference=...`; the server verifies the reference directly with Paystack before tickets are marked sold.
6. For webhook testing, expose the local server through a public HTTPS tunnel (for example, ngrok) and set the Test Mode webhook URL to `https://YOUR_TUNNEL/api/payments/webhook`. Configure the test webhook signing secret as `PAYSTACK_WEBHOOK_SECRET=whsec_...` when provided by your Dashboard. Restart the server after changing `.env`.

Use Paystack's official test card for a successful payment: `4084 0840 8408 4081`, CVV `408`, any future expiry date. Use the documented declined card `4084 0800 0000 5408`, CVV `001`, to test failure handling. These cards only work in Test Mode; no real money moves.

Checkout initializes NGN payments in kobo, reserves inventory, verifies exact amount/currency/reference and marks tickets sold only after Paystack confirmation. Webhooks support the current timestamped `Paystack-Signature` using the webhook signing secret, plus the legacy `x-paystack-signature` header. The secret key is never sent to browser code. Without PAYSTACK_SECRET_KEY, checkout is intentionally disabled.

## Deployment notes
- Run npm start behind HTTPS.
- Mount a persistent volume and set DATA_DIR to it. Do not use ephemeral storage or the database will be lost on redeploy.
- Back up SQLite consistently. For multi-instance/high-volume use, migrate to managed PostgreSQL.
- Set NODE_ENV=production so session cookies use Secure.
- Keep .env and real keys out of Git and logs.
- Email delivery is not connected yet; confirmation is shown in the browser only.

## API
GET /api/events, GET /api/health
POST /api/auth/register (organizer), POST /api/auth/customer/register, POST /api/auth/login, POST /api/auth/logout, GET /api/auth/me
GET /api/customer/dashboard; GET /api/admin/dashboard; PATCH /api/admin/events/:id; PATCH /api/admin/users/:id
POST /api/events, GET /api/organizer/events, PATCH /api/organizer/tickets/:id
POST /api/checkout/initialize, GET /api/payments/verify?reference=..., POST /api/payments/webhook

## Checks
npm test and npm run build run JavaScript syntax checks for the frontend and backend.
