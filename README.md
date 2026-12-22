# Nami — Barrio Web restaurant template (premium redesign v2)

Fictional Spanish-language restaurant concept for Bogotá. All prices are sample COP amounts; photos are AI-generated illustrations, not photos of an actual restaurant. Replace them with the client's verified details and authorized photos before launch.

## What changed in v2
A new full-bleed dining-room hero, original editorial About section, featured dishes, separate food and beverage sections, redesigned gallery and reviews layout. The review examples are explicitly fictional. All menu IDs, prices, reservation fields, ordering/payment choices, gallery API and owner dashboard remain compatible with v1. The hero and chef are static site assets; the public gallery remains managed from the Node admin.

## Start in VS Code
1. Extract into its own folder and open that folder in VS Code.
2. Open index.html with Live Server for the static version. No frontend build or dependencies.
3. For a GitHub Pages portfolio demo, upload this folder's extracted contents at the root of a repository and enable Pages under Settings > Pages. Never upload .env, customer data or private keys. The redesigned archive is ready for the existing GitHub Pages repository; upload the extracted contents to the root and commit. The live site is not updated automatically.
4. Edit index.html for names, SEO title/description, prices, location and hours. Edit css/style.css design variables at the top for branding. Replace assets/photo-*.webp, assets/dining-room.webp and assets/chef-craft.webp with verified business images, and update their descriptive alt text.
5. Edit js/config.js: enter the actual international WhatsApp number (digits only); empty = no message is sent. Replace the example Maps link and address in index.html with the client's exact verified location. Configure real contact info and update privacy.html. Set reviewsUrl to the real Google review/profile link (HTTPS) if the owner wants that button; it remains hidden while blank. Replace all three illustrative testimonials with genuine authorized reviews and remove the demonstration label only after verification. Test on mobile and desktop.

## Accessibility
Semantic sections, Spanish language, visible focus, native form labels and buttons, keyboard navigation, skip link, descriptive image alt text, status announcements, reduced motion and responsive CSS. Test with NVDA/VoiceOver and verified client content before launch; no formal conformance certification.

## Photo credits
The original AI-generated food and gallery photographs are retained. The updated premium design includes two new AI-generated editorial photographs (dining room and chef) optimized into local WebP assets. They are illustrative, not actual business photographs. No external image requests.


## Node.js server — live gallery, reservations and orders
Node.js 22+ is required. No npm packages or database services.
1. Copy .env.example to .env (Windows PowerShell: Copy-Item .env.example .env; macOS/Linux: cp .env.example .env).
2. Set ADMIN_PASSWORD to a unique private password of at least 16 characters. Set PORT to a free port (default 3000).
3. Run npm start. Open http://localhost:3000; admin: http://localhost:3000/admin.html.
4. Login to admin, upload JPG/PNG/WebP up to 5 MB, enter useful alt text and caption. Edit/photo delete including sample gallery entries. Public gallery refreshes about every 10 seconds; the hero remains an index.html asset. Photos persist after restart; deleting a sample removes it from the live gallery, not from the static demo.
5. Add menu items, choose pickup/delivery and payment preference, fill the order form and submit. A request appears in admin. Reservation requests include date, time and party size. The owner checks availability/capacity, contacts the guest and changes status manually. The backend does not guarantee capacity, notify the customer, collect payment or verify a booking automatically.
6. Admin can update order/reservation status, record manually verified payment status and delete request data. All customer details are private to the password-protected API. Back up data/ securely; use the delete buttons and set a client-specific retention schedule.
7. Update the menu items and prices in index.html AND catalog.json together (IDs, names, prices and alcohol flags must agree). The server calculates the amount from catalog.json, never client-submitted prices. Menu editing in the admin dashboard is not included. Update deliveryFee in js/config.js and catalog.json and reservation hours in both index.html and catalog.json. Restart after catalog changes.
8. To initialize another client gallery, edit catalog.json gallery before starting with a fresh private DATA_DIR. Do not delete an active data directory.

## Payment workflow
Customers can select cash on receipt, card on receipt (if supported), or request a secure payment link. Confirm availability and final cost, including delivery coverage, and send the client's real hosted checkout/payment link externally. Mark paid only after verification in the provider or point of sale. No gateway is integrated, no card data is collected, and no payment or messaging is automatic. Demo alcoholic drinks are display-only for on-premises consumption; no alcohol checkout. Adapt local rules with the client.

## Hosting
GitHub Pages is static: menu/gallery appear; requests only show demo feedback, or prepare WhatsApp messages if a real number is configured. No live admin/backend there. Host the full project on a Node-capable provider, with HTTPS, persistent private DATA_DIR, reverse proxy/rate limiting, backups, access controls, monitoring, and a production privacy/security review. The sample uses one process and a local JSON file, not a scalable multi-server production DB. Do not deploy customer data or credentials to GitHub.
