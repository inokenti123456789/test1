# NOIRÉ — Contemporary European Restaurant

A full-stack, multi-page website for **NOIRÉ**, a fictional premium restaurant on Amsterdam's eastern waterfront.
Frontend and backend live in one Next.js app: React UI, API routes, Prisma ORM and a SQLite database.

> NOIRÉ, its address, phone numbers, team and dishes are fictional. Photography is from Unsplash (free licence), stored locally in `public/images`.

---

## Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router), React 19, TypeScript (strict) |
| Styling | Tailwind CSS v4 with design tokens in `src/app/globals.css` |
| Motion | Framer Motion: scroll reveals, word-by-word headings, clip-path image reveals, parallax, page transitions, layout animations |
| 3D | Three.js + React Three Fiber + drei: an interactive silver cloche in the hero, with procedural lighting and no downloads |
| Data | Prisma 6 ORM on SQLite (can switch to PostgreSQL) |
| Validation | Zod schemas, shared by the forms (client) and the API (server) |
| Client state | Zustand, saved to localStorage: cart, saved dishes, order/booking history |

---

## Quick start

Requirements: **Node.js 20+** (tested with 22 LTS) and npm.

```bash
npm install          # installs dependencies and generates the Prisma client
npm run setup        # creates the SQLite database and seeds the demo data
npm run dev          # http://localhost:3000
```

Production build:

```bash
npm run build
npm start
```

The frontend and the backend (API routes) run in the same process. There is no separate server to start.

### Database scripts

| Command | What it does |
|---|---|
| `npm run db:push` | Creates or updates the tables from `prisma/schema.prisma` |
| `npm run db:seed` | Seeds 6 categories, 24 dishes and demo reservations (safe to re-run) |
| `npm run db:reset` | Drops everything, recreates it and re-seeds |
| `npx prisma studio` | Opens a browser UI for the stored reservations, orders and messages |

The seed fully books **next Saturday at 20:00**, so you can see the availability logic.
It also creates a booking you can look up: code **`NR-DEMO42`**, email **`guest@example.com`**.

### Using PostgreSQL instead of SQLite

1. In `prisma/schema.prisma`, set `provider = "postgresql"`.
2. In `.env`, set `DATABASE_URL="postgresql://user:pass@localhost:5432/noire"`.
3. Run `npm run setup`.

---

## Pages

| Route | Contents |
|---|---|
| `/` | Hero with the 3D cloche (hover or tap lifts it), philosophy, signature dishes (an index you can hover), popular dishes rail, atmosphere (dark section), what sets the restaurant apart, reservation call to action, contact block with map |
| `/menu` | Category tabs, live search (debounced, goes through the API), sorting, a "Saved" filter, quick-view modal, add to cart. Filters are kept in the URL so it can be shared |
| `/menu/[slug]` | A full page for each dish: photo, story, ingredients, allergens, preparation time, quantity, add to cart, save, similar dishes. Examples: `/menu/truffle-risotto`, `/menu/seared-salmon`, `/menu/royal-dessert` |
| `/reservations` | Calendar (past days, Mondays and dates more than 90 days ahead are disabled), party size, time slots with live availability, validated form, confirmation screen with a booking code |
| `/reservations/status` | Look up a booking by code and email; cancel it after confirming |
| `/cart` | Change quantities, remove dishes, clear the cart (with confirmation), totals update automatically, progress bar toward free delivery, empty state |
| `/checkout` | Collection or delivery, time, contact details, validation, demo payment notice |
| `/orders`, `/orders/[number]` | Orders placed from this browser; receipt and order status |
| `/about` | History timeline, kitchen philosophy, sourcing, team, atmosphere |
| `/contact` | Address, phone, email, opening hours, location map, contact form, social links |

Every page also has: a mini-cart drawer, toast notifications, loading, empty, error and success states, a full-screen mobile menu, a 404 page and an error page.

---

## API

All responses have the form `{ data }` or `{ error: { message, fields? } }`.

| Method & path | Purpose |
|---|---|
| `GET /api/menu?category=&q=&sort=` | Menu with filters. `sort` is one of `featured`, `price-asc`, `price-desc`, `name`, `prep` |
| `GET /api/menu/:slug` | One dish plus similar dishes |
| `GET /api/availability?date=YYYY-MM-DD&guests=N` | Time slots with remaining capacity |
| `POST /api/reservations` | Create a booking |
| `GET /api/reservations/:code?email=` | Get a booking (the email acts as the secret) |
| `PATCH /api/reservations/:code` | `{ email, action: "cancel" }` |
| `POST /api/orders` | Create a demo order |
| `GET /api/orders?numbers=NO-…,NO-…` | List orders |
| `GET /api/orders/:number` | Get one order |
| `POST /api/contact` | Save a contact message; also used for the newsletter sign-up |

### Server-side rules and safety

- **Validation:** every request body is checked with Zod. The API rejects bodies that are not JSON, bodies over 32 KB, and malformed JSON.
- **Booking rules** (`src/lib/availability.ts`):
  - No past dates, and no bookings more than 90 days ahead.
  - Closed on Mondays.
  - Only real time slots for that day, and same-day bookings need at least 60 minutes' notice.
  - Each slot allows at most 24 guests and 8 tables.
  - One active booking per email per day.
  - The capacity check and the insert run in one transaction, so two people cannot take the last table at once.
- **Booking codes:** unique and generated with a cryptographic random generator (`NR-XXXXXX`). Looking up a code with the wrong email returns the same response as a code that doesn't exist.
- **Orders:** the server recalculates prices from the database, so prices sent from the browser are never trusted.
- **Abuse protection:** a simple in-memory rate limiter applies per IP, and the contact form has a hidden honeypot field.
- **Security headers:** `nosniff`, `X-Frame-Options`, `Referrer-Policy` and `Permissions-Policy`.

---

## Data model (`prisma/schema.prisma`)

`Category` · `MenuItem` · `Reservation` · `Order` · `OrderItem` · `ContactMessage`

SQLite has no array type, so ingredient and allergen lists are stored as JSON strings and converted into typed objects in `src/lib/menu.ts`.

## Project structure

```
prisma/            schema, seed content (data.ts) and seed script
public/images/     photos of dishes, interior, team and produce
src/app/           routes, API handlers, layout, page transitions (template.tsx), SEO (sitemap, robots)
src/components/    ui/ (button, field, modal, icons), motion/, three/, home/, menu/, cart/, checkout/, reservations/, orders/, contact/, layout/
src/lib/           domain logic: availability, pricing, menu, reservations, orders, validation, API helpers
src/stores/        Zustand stores: cart, favourites and history, toasts
```

## Accessibility, performance and SEO

- Semantic markup, a "skip to content" link, labelled controls, `aria-invalid` and `aria-describedby` on form errors, a focus trap in modals, keyboard support and visible focus rings.
- With `prefers-reduced-motion`, the 3D scene stops moving on its own, parallax is turned off, reveals become simple fades, and the intro animation is skipped.
- The 3D scene loads lazily, renders only while it is on screen, caps the device pixel ratio, and falls back to a photo when WebGL is not available.
- `next/image` serves AVIF/WebP and responsive sizes.
- Each page has its own metadata and Open Graph tags. The site includes JSON-LD (`Restaurant`, `MenuItem`), a sitemap and a robots file.

---

## Not connected (demo limitations)

| Feature | What happens now |
|---|---|
| **Payments** | No payment provider. Checkout only creates an order and a confirmation, and it never asks for card details |
| **Email / SMS** | No confirmation emails are sent. Bookings, orders and messages are saved to the database only |
| **Map** | A styled SVG map plus a "Directions" link to Google Maps. A live map needs an API key (Mapbox or Google) |
| **Newsletter** | Sign-ups are saved as `ContactMessage` records. There is no mailing service |
| **Auth / admin** | No user accounts or staff dashboard. Order and booking status can be changed in `npx prisma studio` |
| **Rate limiting** | In-memory, per process. Use Redis or similar for multiple instances |
| **Social links** | Point to the platforms' home pages as placeholders |
