# Silver Garden Hotel and Suites — Website + Online Booking

A single-page hotel site with a working (test-mode-ready) payment flow via Paystack, built to deploy on Netlify.

## What's inside
```
index.html                        Home page (hero, front view, rooms, highlights, testimonials, gallery, booking, contact)
about.html                        About Us page (story + full services list)
css/style.css                     All styling
js/main.js                        Nav, mobile menu, testimonial carousel, Google review links
js/booking.js                     Booking form logic + Paystack checkout
netlify/functions/verify-payment.js   Server-side payment verification + Airtable logging + confirmation email
netlify.toml                      Netlify config so the function routes correctly
```

## 1. Get your Paystack keys
1. Create a free account at paystack.com
2. Go to **Settings → API Keys & Webhooks**
3. Copy your **Test Public Key** (`pk_test_...`) and **Test Secret Key** (`sk_test_...`)
   - Use test keys first. Switch to live keys (`pk_live_`, `sk_live_`) only once KYC/business verification is approved and you're ready to accept real payments.

## 2. Add your public key to the frontend
Open `js/booking.js` and replace the placeholder near the top:
```js
const PAYSTACK_PUBLIC_KEY = "pk_test_REPLACE_WITH_YOUR_PAYSTACK_PUBLIC_KEY";
```
The public key is safe to expose in frontend code — it can only *start* a payment, not confirm one.

## 3. Deploy to Netlify
**Easiest way (drag and drop):**
1. Go to app.netlify.com → "Add new site" → "Deploy manually"
2. Drag the whole `silver-garden-hotel` folder in
3. Netlify gives you a live URL immediately

**Better way (connected to GitHub, so future edits auto-deploy):**
1. Push this folder to a new GitHub repo
2. In Netlify: "Add new site" → "Import an existing project" → pick the repo
3. Build settings: leave blank (this is a static site with functions — netlify.toml handles it)

## 4. Add your SECRET key to Netlify (required for payments to verify)
The secret key must **never** go in your code — it's added directly in Netlify:
1. Netlify dashboard → your site → **Site configuration → Environment variables**
2. Add: `PAYSTACK_SECRET_KEY` = `sk_test_...` (your secret key)
3. Redeploy the site (Netlify → Deploys → Trigger deploy)

Once this is set, `netlify/functions/verify-payment.js` can confirm every payment directly with Paystack before treating a booking as successful.

## 5. Connect Airtable (so bookings are actually saved)
1. Create a free account at airtable.com
2. Create a new base, name it "Silver Garden Hotel and Suites"
3. Inside it, create a table called **Bookings** with these fields (exact names matter, types shown for reference):

| Field name | Type |
|---|---|
| Full Name | Single line text |
| Email | Single line text |
| Phone | Single line text |
| Room Type | Single line text |
| Check-in | Single line text |
| Check-out | Single line text |
| Nights | Number |
| Amount Paid (NGN) | Number |
| Payment Reference | Single line text |
| Status | Single line text |
| Booked At | Single line text |

4. Get your **Base ID**: open the base, go to Help → API documentation (or visit airtable.com/api and pick this base) — the base ID starts with `app...`
5. Get a **Personal Access Token**: airtable.com/create/tokens → create a token with `data.records:write` scope, and access to this specific base
6. In Netlify: **Site configuration → Environment variables**, add:
   - `AIRTABLE_API_KEY` = your personal access token
   - `AIRTABLE_BASE_ID` = your base ID (starts with `app`)
   - `AIRTABLE_TABLE_NAME` = `Bookings`
7. Redeploy the site (Netlify → Deploys → Trigger deploy)

Once these three variables are set, every verified payment automatically creates a new row in your Bookings table — name, room, dates, amount, and the Paystack reference, so you can always match a booking back to its payment. If Airtable isn't set up yet, checkout still works fine; the booking just won't be logged anywhere until you add the keys.

## 6. Connect confirmation emails (Resend)
1. Create a free account at resend.com
2. **API Keys** → create a key, copy it
3. For sending: while testing, you can send from `onboarding@resend.dev` with no setup. To send from your own address (e.g. `Silvergardenhotel@gmail.com`), go to **Domains** → add and verify your domain (a few DNS records, takes a few minutes to a few hours to verify)
4. In Netlify: **Site configuration → Environment variables**, add:
   - `RESEND_API_KEY` = your Resend API key
   - `RESEND_FROM_EMAIL` = `Silver Garden Hotel and Suites <onboarding@resend.dev>` while testing, or `Silver Garden Hotel and Suites <reservations@yourdomain.com>` once your domain is verified
5. Redeploy the site (Netlify → Deploys → Trigger deploy)

Once set, every verified payment sends the guest a confirmation email with their room, dates, amount paid, and reference number. If Resend isn't configured yet, checkout still works fine; the guest just won't get an email until you add the keys.

## 8. Add your Google Business Profile links
1. Open Google Business Profile (business.google.com) for Silver Garden Hotel and Suites
2. Copy your **public profile link** (the one that shows your listing and reviews)
3. In the same dashboard, go to **Ask for reviews** and copy your **direct review link**
4. Open `js/main.js` near the top and paste both:
```js
const GOOGLE_PROFILE_LINK = "https://your-profile-link-here";
const GOOGLE_REVIEW_LINK = "https://your-review-link-here";
```
5. Save and redeploy — the "Read reviews on Google" and "Leave us a review" buttons on the homepage will pick these up automatically. Until you add them, both buttons are inactive placeholders.

## 9. Test it
1. Open your live Netlify URL
2. Scroll to "Reserve your room", fill the form, click **Pay & reserve**
3. Use a Paystack test card (find current test card numbers on Paystack's docs) — no real money moves in test mode
4. You should see "Payment confirmed" after the popup closes

## What's still placeholder / next steps
- **Front view photo** — the homepage has a placeholder block right under the hero for the hotel's exterior. Replace it with a real photo before launch (see `.exterior__frame` in `index.html`).
- **Photos** — the gallery and room cards currently show text placeholders. Swap in real photography of the property (recommended: 1600px wide, compressed).
- **Testimonials** — the 20 reviews on the homepage are sample placeholders written to show the layout. Replace them with real guest feedback before launch — presenting invented reviews as real ones on a live site isn't something to ship as-is.
- **Google Business Profile links** — buttons are wired up but inactive until you add your real links (see step 8 above).
- **Real contact details** — phone number and email in the footer are placeholders.
- **Domain** — Netlify gives a free `*.netlify.app` subdomain; you can attach a custom domain (e.g. silvergardenhotels.com) for free in Site configuration → Domain management.

## Going live checklist
- [ ] Real photos added
- [ ] Real phone/email/address added
- [ ] Switched Paystack keys from test to live
- [ ] Business KYC approved on Paystack (required to withdraw real funds)
- [ ] Airtable connected and tested with a real test booking
- [ ] Confirmation email connected and tested (check spam folder on first test)
- [ ] Google Business Profile links added in `js/main.js`
- [ ] Sample testimonials replaced with real guest reviews
- [ ] Front view photo added
