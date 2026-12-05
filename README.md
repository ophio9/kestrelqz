# Kestrelqz Logistics Platform

A clickable prototype of a logistics web platform for East Africa. It has a public website, an instant quote and booking wizard, a client portal for each customer account, and an operations console for Kestrel staff.

It covers four services:

- **Transportation:** road freight between all 47 Kenyan counties, plus Kampala, Kigali and Dar es Salaam
- **Warehousing & Inventory:** pallet space at Nairobi, Mombasa and Kampala, with live stock levels
- **Order Fulfillment:** pick, pack and dispatch
- **Reverse Logistics:** customer returns, inspection and restocking

> **Status: prototype / demo.** The whole app is one HTML file with no backend. Data is stored in the visitor's browser (localStorage). See [Going to production](#going-to-production) before using it with real clients.

---

## Features

### Public website (`#home`)
- Hero section with a quick-quote form that prices as you type
- Headline performance figures and the four service cards
- Call-to-action into the full quote wizard

### Quote & booking wizard (`#quote`)
- Four steps: service → cargo or inventory details → pickup and options → review
- Line-by-line cost estimate in **Kenya shillings (KSh)**, with VAT (16%) shown separately
- Origin and destination cover the main town of every Kenyan county, plus cross-border hubs
- When a client is signed in, saving a quote **books it**: a transport quote creates a shipment, and a warehousing quote creates a space request

### Accounts
- **Register (`#register`):** company details, KRA PIN, county, main contact, services needed and pallet space requested. The form checks KRA PIN and phone formats and rejects duplicate emails or PINs.
- **Sign in (`#login`):** clients go to their portal and staff go to the console. Accounts still awaiting approval, and declined accounts, cannot sign in.

### Client portal (`#dashboard`)
Every client sees only their own data:
- Shipments on a regional map and a timeline (Booked → Picked up → In transit → At border → Delivered)
- Contracted warehouse space per site, and **Request more space**
- Stock levels against reorder points, low-stock alerts and **Raise PO**
- **Send stock to warehouse** (inbound notice), refused if it won't fit in the contracted space
- **New order** for fulfillment; on-hand stock drops when an order is created
- Returns: start a return and follow its progress

### Staff console (`#ops`, staff only)
- **Client accounts:** review registrations, approve or decline them, and allocate or edit pallet space
- **Space requests:** approve or decline extra space that clients ask for
- **Preview portal:** see exactly what any client sees
- Capacity for every site (m², cold rooms, pallets contracted to clients)
- Floor actions: move shipments and orders to the next stage, receive returns, and grade them A/B/C (A puts the units back in stock)
- **Reset demo data**

---

## Demo accounts

| Role | Email | Password |
|---|---|---|
| Client: Savanna Home Goods | `ops@savannahome.co.ke` | `demo123` |
| Client: Rift Valley Agro | `logistics@rvagro.co.ke` | `demo123` |
| Client: Lakeside Pharma | `dispatch@lakesidepharma.co.ke` | `demo123` |
| Client: Mara Textiles | `stores@maratextiles.co.ke` | `demo123` |
| Kestrel staff | `admin@kestrel.co.ke` | `staff123` |

**To try onboarding a new client:** register a company → sign in as staff → approve it under *Client accounts* → sign out → sign in with the new company's email.

All companies, people and figures are fictional sample data.

---

## Getting started

No build step and no dependencies.

```bash
git clone https://github.com/YOUR-USERNAME/kestrel-logistics.git
cd kestrel-logistics
```

Then open `index.html` in a browser. If your browser restricts local files, serve the folder instead:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

### Deploy to GitHub Pages
1. Push the repository to GitHub.
2. Go to **Settings → Pages → Build and deployment**.
3. Set Source to **Deploy from a branch**, choose **main** and **/ (root)**, then click **Save**.
4. The site goes live at `https://YOUR-USERNAME.github.io/kestrel-logistics/`.

---

## Project structure

```
kestrel-logistics/
├── index.html   # The whole app: HTML, CSS and JavaScript
└── README.md
```

Inside `index.html` the sections run in this order: landing page → quote wizard → sign in / register → dashboard → modals → script.

The script is split into commented blocks:

| Block | What it holds |
|---|---|
| `FX`, `ksh()` | Currency conversion and formatting |
| `LOCS`, `km()` | The 47 county towns and cross-border hubs, and the distance estimate |
| `price()` | Quote pricing rules |
| Quote wizard | Steps, checks and booking (`afterQuote`) |
| `seed()`, `DB` | Sample data and the localStorage store |
| `route()` | Hash routing and access checks for each view |
| `render*` functions | Dashboard sections |

---

## Configuration

| What | Where | Notes |
|---|---|---|
| Exchange rate | `const FX=129` | Base rates are in USD and shown in KSh. Update it to the current rate. |
| Rates and surcharges | `price()` | Per-km rates, fuel surcharge, border fee, storage, pick & pack, inspection |
| Locations | `LOCS` | `[code, town, county, lat, lon]`; a 6th value of `1` marks a cross-border hub |
| Distances | `km()` | Straight-line distance × 1.3 road factor. Replace with real road distances for exact pricing. |
| Warehouse sites | `SITES`, `WH` | Site names, floor area and cold-room levels |
| Staff logins | `STAFF` | Demo only |
| Sample data | `seed()` | Clients, contracts, shipments, stock, orders, returns |

To clear stored data: use **Reset demo data** in the staff console, or remove the browser's localStorage keys `kestrel-demo-v2` and `kestrel-session-v2`.

---

## Going to production

This prototype shows the design and the workflows. It is **not secure**, and its data is **not shared between devices**. Before onboarding real clients:

1. **Backend and database.** Move `DB` to a server with a database (for example PostgreSQL with Node/Express or Django, or a hosted option such as Supabase or Firebase). Registrations, bookings and stock must be stored centrally.
2. **Authentication.** Hash passwords (bcrypt or argon2), use secure sessions or tokens, and add password reset and email verification.
3. **Server-side access control.** A client's session must only ever receive that client's rows. Staff-only data (site capacity, other clients, pricing) must never be sent to client browsers. Hiding it in the page is not enough.
4. **Pricing on the server.** `price()` and the rate card can currently be read in the page source. The browser should send quote inputs and receive only the line items.
5. **KRA PIN check.** Verify PINs against KRA (iTax) during approval.
6. **Notifications.** Email or SMS for approvals, bookings, delays and low stock.
7. **Real tracking.** Feed shipment positions from GPS or telematics, and draw them on a real map library such as Leaflet or Mapbox.
8. **Integrations.** ERP or e-commerce order import, M-Pesa or card payments, and eTIMS invoicing.

`PRODUCTION:` comments in the code mark the places that need changing.

---

## Tech stack

- HTML5, CSS3 (custom properties, light and dark themes), vanilla JavaScript (ES2020)
- Google Fonts: Barlow Condensed, IBM Plex Sans, IBM Plex Mono
- No frameworks, build tools or external libraries

## License

Add a license of your choice (for example MIT) before publishing publicly.
