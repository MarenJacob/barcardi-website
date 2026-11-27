# Barcardi Digital Experience — Demo

A responsive React + Vite restaurant/café experience with:
- Premium espresso and saffron visual direction
- Horizontal, filterable menu
- Add-to-bag toast with checkout action
- Cart quantity controls and pickup/delivery choice
- WhatsApp order handoff
- Reservation / VIP / café-workspace enquiry form
- Responsive layouts and reduced-motion support

## Run locally
Requirements: Node.js 18+

```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## Build
```bash
npm run build
npm run preview
```

## Before presenting / launching
This is a sales demo, not a live restaurant system. Menu items, descriptions and prices are illustrative placeholders and must be replaced with Barcardi-approved information. Stock photography is loaded from Unsplash and needs an internet connection.

Check and update:
- `WA_NUMBER` in `src/App.jsx` (currently a public listing number; confirm it belongs to Barcardi and is WhatsApp-enabled)
- Instagram URL and business address in `src/App.jsx`
- Google Maps destination
- Current logo and approved brand colors
- Menu, prices, availability, delivery zones, fees and opening hours

## Paystack
The checkout is intentionally a WhatsApp handoff prototype. No payment is collected. For a production Paystack integration, create a server-side payment initialization endpoint, use Paystack's public key in the frontend only, verify transactions server-side using the secret key, and only confirm an order after successful verification. Never put a Paystack secret key in frontend code.

## Notes
- The Barcardi wordmark is a typographic placeholder, not the official logo.
- Reservations are enquiries sent to WhatsApp, not confirmed bookings.
- Delivery tracking is not connected to a live courier system.
