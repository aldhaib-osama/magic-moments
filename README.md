# Magic Moments Events — demo site (website + installable app + auto-reply assistant)

Single-page bilingual (Arabic / English) site for Magic Moments Events, built to show the company
a working version before they approve prices and content.

## What is here
- `index.html` — one page: hero, services, packages, gallery slots, how booking works, assistant.
- `styles.css` — styling (dark plum + gold), Arabic RTL and English LTR.
- `data.js` — all content in Arabic and English: services, packages, prices, placeholders.
- `app.js` — language switch, package cards, booking sheet, demo assistant, install button.
- `manifest.webmanifest`, `sw.js`, icons — makes the site installable on a phone (PWA).
- Works offline after the first visit.

## What is NOT approved yet (placeholders on purpose)
- Prices and package inclusions come from the company's internal draft manual (VERIFY status).
  They are marked as indicative on the page.
- Photos: the gallery shows labelled empty slots, no stock images pretending to be the company's work.
- Policies: payment terms (30% advance / 70% on arrival) are described as historical, to be confirmed.
- The company WhatsApp number is not set (`WHATSAPP_NUMBER` in `data.js`). Until it is,
  the booking button opens WhatsApp's share sheet with the request written out.

## Before going live
1. Get the approved package list, prices and VAT basis from management.
2. Get the real WhatsApp number and set `WHATSAPP_NUMBER` in `data.js`.
3. Add approved photos with consent for the gallery.
4. Replace the assistant's rule-based replies with the approved scripts / live data if required.

Built as a demonstration. No booking, payment or availability claim is made by this site.
