# Indian Snacks 🥟

An online ordering app for an Indian snacks shop: customers browse the menu with photos, build a basket, check out for pickup or delivery and watch their order progress live. A password-protected kitchen screen shows who ordered what and lets you move each order along.

## Features

**Customers**
- Menu with photos, categories and a unit under each price (per piece, per box, per kg, 20 pieces...)
- Required spice selection on each item: Mid, High or Super High
- Optional item customization (sizes, paid extras, free removals) when an item defines them in `data/menu.json`
- Up to 100 of any item per order
- Basket with quantity controls, saved between visits
- Pickup or delivery, with a delivery fee, a free-delivery threshold and a minimum order
- Checkout with name, phone, address (delivery), kitchen notes and cash/card/Bizum payment choice
- Live order tracker (Received → Preparing → Ready / On its way → Done) that updates by itself
- Works on phones and desktops

**Kitchen** (`/admin.html`)
- Password login
- Live board of orders, refreshed every 5 seconds, with a beep for new orders
- One-tap status buttons, cancel and reopen
- Per-item in-stock/out-of-stock controls, saved persistently in Postgres (or the local file store)
- Active / Done / All filters
- Payment received / not received control on every order
- Manager-only pickup and customer delivery OTPs after an order is sent out

**Delivery drivers** (`/driver.html`)
- Separate driver password (`DRIVER_PASSWORD`, at least 12 characters)
- Delivery jobs appear automatically while the page refreshes every five seconds
- Driver confirms pickup with the manager-issued pickup OTP
- Driver confirms delivery with the customer-issued delivery OTP
- The driver API never returns the customer delivery OTP; the manager must share it directly with the customer
- Incorrect handover codes are rate-limited

**Order options**
- Customers can choose takeaway, eat here, or delivery

**Security basics**
- Prices are always calculated on the server; anything the browser sends about price is ignored
- Quantities, add-ons and removals are validated against the menu
- Customers can only see their own order's items and status, never other customers' details
- Everything shown on screen is HTML-escaped
- Admin password compared in constant time

## Run it on your computer with Docker (recommended)

Orders are stored in a **Postgres database** that runs in Docker next to the app, and they survive restarts and updates.

You need [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows/Mac) or Docker Engine (Linux).

1. Copy the settings file and choose two passwords:
   - Windows PowerShell: `Copy-Item .env.example .env`
   - Mac/Linux: `cp .env.example .env`

   Open `.env` in a text editor and change `ADMIN_PASSWORD` (kitchen screen), `DRIVER_PASSWORD` (driver page) and `POSTGRES_PASSWORD` (database). Letters and numbers are safest.
2. Start everything:
   ```
   docker compose up --build
   ```
3. Open http://localhost:3000. The kitchen screen is http://localhost:3000/admin.html.

Useful commands:
- Stop: `Ctrl+C`, or `docker compose down` (orders are kept)
- Start again in the background: `docker compose up -d`
- See logs: `docker compose logs -f app`
- **Delete all orders and start fresh:** `docker compose down -v`
- Look inside the database: `docker compose exec db psql -U spicesmash -c "SELECT id, status, created_at FROM orders ORDER BY created_at DESC LIMIT 10"`

## Run it without Docker (quick tryout)

Requires Node.js 18 or newer. With no database settings, orders are kept in a local file (`data/orders.json`).

```bash
npm install
ADMIN_PASSWORD=choose-a-password npm start
```

To use Postgres without Docker for the app, set `DATABASE_URL=postgres://user:password@host:5432/dbname` (or the standard `PGHOST`, `PGUSER`, `PGPASSWORD`, `PGDATABASE`) before `npm start`. The `orders` table is created automatically.

If port 3000 is busy, set another one: `$env:PORT=3001` (PowerShell) or `PORT=3001` (Mac/Linux) before `npm start`.

Run the automated tests with `npm test` (add `DATABASE_URL=...` to test against Postgres).

## Publish from GitHub

The workflow in [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) runs on every push to `main`:

1. **Tests** the app against a real Postgres.
2. **Builds** the Docker image and publishes it to GitHub's registry (`ghcr.io/h1612006/indianfood`).
3. **Deploys** it to your server over SSH and restarts it, then waits until the health check passes.

GitHub itself can only host static pages, not a server with a database, so step 3 needs **a server with Docker** (any small VPS works: Hetzner, DigitalOcean, AWS Lightsail, Oracle free tier...). Steps 1 and 2 work immediately; step 3 is skipped until you add the secrets below, so nothing breaks while you set up.

### One-time server setup

On a fresh Ubuntu/Debian server (as a user that can run Docker):

1. Install Docker: `curl -fsSL https://get.docker.com | sh`, then `sudo usermod -aG docker $USER` and log in again. The server also needs `curl`.
2. On your own computer, create a key just for deployments:
   ```
   ssh-keygen -t ed25519 -f deploy_key -N ""
   ```
   Add the contents of `deploy_key.pub` to `~/.ssh/authorized_keys` on the server.
3. Open ports **80** and **443** in the server's firewall. Caddy needs them to get the HTTPS certificate and serve the site.

### Add the secrets on GitHub

Repository → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**:

| Secret | Value |
|---|---|
| `DEPLOY_HOST` | The server's IP address or domain |
| `DEPLOY_USER` | The SSH user on the server |
| `DEPLOY_SSH_KEY` | The full contents of the private file `deploy_key` |
| `DEPLOY_PORT` | Optional. Only if SSH is not on port 22 |
| `ADMIN_PASSWORD` | Kitchen screen password (12+ characters) |
| `DRIVER_PASSWORD` | Separate driver page password (12+ characters) |
| `POSTGRES_PASSWORD` | Database password (letters and numbers) |
| `PUBLIC_URL` | Optional. `https://spice-smash.com` (this is the default) |

Then push to `main` (or open the **Actions** tab → *Test, build and deploy* → **Run workflow**). When it turns green, open `https://spice-smash.com` (see *Your own domain* below).

Notes:
- `POSTGRES_PASSWORD` is only used the first time the database is created. If you change it later, also run `docker compose down -v` on the server (this erases orders), or change the password inside Postgres.
- The first deploy may leave the package private. That is fine, because the server logs in with the workflow's token to pull it.
- **HTTPS is included.** `docker-compose.yml` runs [Caddy](https://caddyserver.com) in front of the app, so once the domain points at the server you get `https://spice-smash.com` with a free certificate that renews itself. Port 3000 is no longer public; it is only reachable from the server itself.
- Back up the database now and then: `docker compose exec -T db pg_dump -U spicesmash spicesmash > backup.sql`

### Install it as a phone app

Open the address on a phone. Android (Chrome): menu → *Install app*. iPhone (Safari): Share → *Add to Home Screen*. (Browsers only offer installation on `https://` addresses or `localhost`, so this works fully once HTTPS is set up.)

### Your own domain: spice-smash.com

Customers reach the site at **https://spice-smash.com**. There is no Render or other hosting service in the middle — the site runs on your server.

1. **Buy the domain.** `spice-smash.com` has to be registered first (any registrar works: Cloudflare Registrar, Namecheap, Porkbun...).
2. **Point it at the server.** In the registrar's DNS page, delete any existing records for `@` and `www`, then add:
   | Type | Name | Value |
   |---|---|---|
   | A | `@` | `YOUR-SERVER-IP` |
   | A | `www` | `YOUR-SERVER-IP` |
3. **Start the site** on the server (the GitHub workflow does this automatically once the deploy secrets are set):
   ```
   cd ~/spice-smash && docker compose up -d --build
   ```
4. Wait a minute or two for DNS to spread and Caddy to fetch the certificate, then open **https://spice-smash.com**.

Caddy proves the domain is yours and installs the certificate by itself, and renews it forever. The app is not reachable on port 3000 from the internet — only through Caddy on 80/443.

**Before the domain exists** you can still test on `http://YOUR-SERVER-IP` — the `Caddyfile` has a temporary block for that. It is **plain HTTP**, so customer passwords and the kitchen password are not encrypted. Use it only for a quick check and remove that block once the real domain works.

## Admin screen

Sign in as `admin` (password = `ADMIN_PASSWORD`). Tap the **three-line button** at the top left to open the menu: **Home, Account, Stock list, Menu, All staff, Client**. The only button on the right is **Log out**.

- **Home** shows the day's takings: money in, received vs still to collect, items sold, average order, delivery fees, how customers paid (cash / card / Bizum), order types, best sellers and the last 7 days. Pick another day with the date box or by tapping a bar. Kitchen orders are listed underneath.
- **Estimated profit** appears once dishes have a **Cost to make** (Menu → edit a dish). It only counts dishes that have a cost, and customers never see it. Day boundaries use `SHOP_TZ` (default `Europe/Madrid`).
- **Client** shows every comment customers send from the bottom of the menu page (stars and text, with a delete button) and a list of customers with their order counts and spending.
- Opening the plain site address (`/`) shows the login page. Customers who forget their password ask the shop; the owner sets a new one from **Account**.

## Take card payments into your bank account

Cards are handled by [Stripe](https://stripe.com), which holds the money safely and pays it out to **your bank account** (usually within a few days). Card numbers never touch this app or your server. Without the steps below, "Card" is only a choice the customer pays at pickup or delivery, and nothing breaks.

1. Create a Stripe account at https://dashboard.stripe.com/register, choose Spain, and finish "Activate payments" (business details and your **IBAN**, which is where the money will be paid).
2. In Stripe, open **Developers → API keys** and copy the **Secret key** (starts with `sk_test_` while testing, `sk_live_` for real money).
3. In Stripe, open **Developers → Webhooks → Add endpoint**:
   - URL: `https://YOUR-SITE/api/stripe/webhook`
   - Events: `checkout.session.completed` and `checkout.session.expired`
   - Copy the **Signing secret** (starts with `whsec_`).
4. Give the app three settings in the `.env` file on the server:
   - `STRIPE_SECRET_KEY` = the secret key
   - `STRIPE_WEBHOOK_SECRET` = the signing secret
   - `PUBLIC_URL` = your site address, `https://spice-smash.com`
5. Restart the app. Try it first with the `sk_test_` key and Stripe's test card `4242 4242 4242 4242` (any future date, any CVC). When it works, swap in the `sk_live_` key and the live webhook.

How it works: the customer chooses **Card**, is sent to Stripe's secure payment page, pays, and returns to the tracker, which shows **Paid online ✓**. The kitchen only sees a card order after Stripe confirms the payment, and the amount is checked against the server-side total. If the customer closes the payment page, no order reaches the kitchen. Bizum and cash stay as "pay at pickup or delivery" (Stripe does not offer Bizum).

## Change the menu, brand and prices

Everything is in [`data/menu.json`](data/menu.json): brand name, tagline, currency symbol, delivery fee, free-delivery threshold, minimum delivery order, categories and every item. Photos live in [`public/img/`](public/img/); the customer menu displays the complete image without cropping. After editing, commit and push; the hosting redeploys by itself (locally, restart the server).

One item looks like this:

```json
{
  "id": "samosa",
  "category": "fried",
  "name": "Samosa",
  "description": "Crisp pastry parcel with a spiced potato and pea filling.",
  "price": 1.30,
  "unit": "per piece",
  "emoji": "🥟",
  "image": "/img/samosa.jpg"
}
```

- `unit` is optional text shown after the price ("per piece", "per box", "20 pieces", "250 g").
- `image` is optional. Without it the `emoji` is shown instead. Put the full photo in `public/img/`; the page uses `object-fit: contain` so the image is not cropped.
- Optional extras: `"sizes": "standard"` (sizes are defined once under `sizes`), `"addons": [{"id","name","price"}]`, and `"removals": ["Onions"]`.
- `payments` lists accepted choices (`cash`, `card`, `bizum`). Card and Bizum are recorded as the customer-selected method only; no online payment is processed.
- Run `npm test` after editing: it checks every item for a missing name, bad price, unknown category or missing photo.

## Project structure

```
server.js          Express API, server-side pricing, admin routes
db.js              Order storage: Postgres (Docker) or a JSON file fallback
data/menu.json     Brand, menu and pricing (edit this)
public/img/        Menu photos
Dockerfile         Builds the app image
docker-compose.yml App + Postgres database + Caddy (with saved volumes)
Caddyfile          Automatic HTTPS for spice-smash.com (used by docker-compose)
.env.example       Copy to .env and set your passwords
.github/workflows/deploy.yml   Test, build image, deploy from GitHub
test/              Automated tests (npm test); fixtures/ holds a sample menu used by the API tests
public/index.html  Customer site
public/app.js      Menu, customization, basket, checkout, order tracker
public/admin.html  Kitchen screen
public/admin.js    Kitchen logic
public/styles.css  Styling
public/sw.js, manifest.webmanifest, *.png   Make it installable as a phone app
render.yaml        Legacy quick-demo config for Render (not used; kept for reference)
```

## API

| Method | Route | Purpose |
|---|---|---|
| GET | `/api/menu` | Menu and settings |
| POST | `/api/orders` | Place an order |
| GET | `/api/orders/:id` | Track an order (status and items only) |
| GET | `/api/admin/orders` | All orders (needs `x-admin-password` header) |
| PATCH | `/api/admin/orders/:id` | Change status; `out_for_delivery` generates two separate OTPs |
| PATCH | `/api/admin/orders/:id/payment` | Mark payment received or not received |
| GET | `/api/driver/orders` | Assigned/in-progress deliveries (driver password required) |
| POST | `/api/driver/orders/:id/handover` | Verify pickup or customer delivery OTP |

## What is intentionally simple (and how to grow it)

- **Payments are a demo.** "Card" records the choice but never charges anything. To take real payments, add Stripe Checkout (or Payment Element) in `POST /api/orders` and only mark the order as paid after Stripe confirms it.
- **Orders are in Postgres, but there is no automatic backup.** Schedule `pg_dump` (see above) or use your host's snapshot feature.
- **One shared admin password.** For several staff members, add proper accounts.
- **No rate limiting.** Add `express-rate-limit` before exposing it publicly.
- **Customer accounts, order history, promo codes and email/SMS notifications** are natural next steps.

## Email verification (production)

Customer, kitchen-staff and driver accounts must verify their email address with a six-digit code before signing in. Codes expire after 10 minutes, are single-use, and allow up to five attempts. The server stores only a hash of the code.

Email delivery supports Brevo or Resend. Brevo can use a verified Gmail sender address; Resend requires a verified sending domain. In the Render service environment, set these variables (never commit them to GitHub):

- `BREVO_API_KEY`: a Brevo transactional email API key (recommended if you want to use a verified Gmail sender address), or `RESEND_API_KEY` for Resend.
- `EMAIL_FROM`: the sender email address verified with your provider. With Resend, use a sender on a verified domain. With Brevo, verify the sender address in your Brevo account.
- `EMAIL_FROM_NAME`: optional sender display name; defaults to `Spice Smash`.
- `OTP_PEPPER`: a long random secret used to hash verification codes (recommended; if omitted, the configured admin password is used as the pepper).

The code is delivered to the account's email address, including Gmail addresses. Before enabling registration, verify the sender address in Brevo or verify your sending domain and DNS records in Resend. Automated tests set `EMAIL_TEST_MODE=true`; the test-only code is never returned in production.
