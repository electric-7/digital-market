# ElectroMart Nepal – Advanced Electronics Marketplace

Modern electronics marketplace tailored for Nepal with NPR (रु) pricing, Nepal province/district checkout, Cash on Delivery & Bank Transfer flows, English/Nepali UI toggle, interactive 3D PCB & processor showcase (Three.js), customer accounts, and an admin dashboard backed by Firebase Auth and Cloud Firestore.

## Key Features
- **Interactive 3D Hero**: Multi-layer PCB, processor die/lid, instanced gold pins & SMD components, copper inductor, orbital rings, signal pulses, exploded-view slider, camera presets, and automatic WebGL fallback.
- **Full Product Catalogue**: 6 main categories (Electronic Components, Development Boards, Repair Tools & Instruments, Electronic Devices, Power & Accessories, Robotics & Automation) with clearly labelled sample/demo inventory until real supplier stock is imported.
- **Search, Filtering & Compare**: Live search suggestions (name, SKU, brand, category), NPR price filter, brand/rating/availability filters, sorting, pagination, wishlist, recently viewed, and side-by-side specification comparison.
- **Open in New Tab**: Product details and category links provide dedicated new-tab actions while cart and checkout stay smoothly in-app.
- **Nepal Checkout & Payments**: 7 provinces & all districts, `+977` validation, dynamic Kathmandu Valley vs. outside-valley delivery fee, Cash on Delivery, and Bank Transfer (`Awaiting Verification`). eSewa and Khalti are clearly labelled **Not Configured / Coming Soon** until live merchant keys and server-side verification are connected.
- **Customer Accounts & Admin Dashboard**: Google Sign-In, saved delivery addresses, order history & cancellation, product reviews, Recharts inventory analytics, product CRUD, order/payment management, printable invoices, banner & coupon management, support inquiries, newsletter list, and immutable admin audit logs.
- **Security Rules**: Hardened `firestore.rules` implementing default deny, strict schema/key checks, PII isolation, server timestamp enforcement, and verified admin access.

## Local Development
1. Install dependencies: `npm install`
2. Start dev server: `npm run dev`
3. Build production bundle: `npm run build`
4. Type-check: `npm run lint`

## First Admin Setup
- Sign in using the configured administrator email (`electricrepair601@gmail.com`) via Google Sign-In.
- Open **Admin Dashboard** and click **Seed Demo Catalogue to Firestore** to populate sample products, storefront settings, and coupon `NEPAL10`.
- Replace demo products with verified supplier SKUs, specifications, and inventory before launching commercially.

## Required Production Configuration
Before commercial deployment:
1. Configure real supplier catalogue data, images, and stock.
2. Add live **eSewa** / **Khalti** merchant keys in a server-side backend and verify payment status server-to-server before marking orders `Paid`.
3. Configure an email delivery service (e.g., Resend, SendGrid, or SES) on the backend for order confirmations.
4. Review and test `firestore.rules` thoroughly with your organization's admin list.
