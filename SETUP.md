# CARDOS — Setup Guide

Everything you need to get the storefront live on Vercel.

## 1. File structure

```
cardos/
├─ public/
│  ├─ index.html
│  └─ app.js
├─ private/
│  └─ Shopify_Clothing_Store_AI_Kit.pdf   ← add this yourself, not tracked in git
├─ server.js
├─ package.json
├─ vercel.json
├─ .env.example
└─ supabase.sql
```

## 2. Add your product file

Drop your real `Shopify_Clothing_Store_AI_Kit.pdf` into `private/`. It's served only
through the signed `/downloads/:uuid` route after verification — never linked publicly.

## 3. Create the Supabase project

1. Create a free project at https://supabase.com.
2. Open the SQL editor and run the contents of `supabase.sql`.
3. Go to Project Settings → API and copy the **Project URL** and the
   **service_role key** (needed so the server can write purchase rows).

## 4. Get a Claude API key

1. Go to https://console.anthropic.com/settings/keys and create a key.
2. This powers the screenshot verification (`/verify-payment`).

## 5. Get a Resend API key

1. Sign up free at https://resend.com.
2. Verify a sending domain, or use Resend's shared test domain while developing.
3. Create an API key under **API Keys**.
4. Update `SENDER_EMAIL` in `server.js` if you verify a different sending address —
   Resend requires the "from" address to belong to a domain you've verified.

## 6. Set environment variables

Copy `.env.example` to `.env` for local dev:

```bash
cp .env.example .env
```

Fill in `CLAUDE_API_KEY`, `RESEND_API_KEY`, `SUPABASE_URL`, `SUPABASE_KEY`.

## 7. Install dependencies and run locally

```bash
npm install
npm start
```

Visit http://localhost:3000.

## 8. Deploy to Vercel

```bash
npm install -g vercel
vercel
```

Then add the same environment variables in the Vercel dashboard
(Project → Settings → Environment Variables) and redeploy:

```bash
vercel --prod
```

## 9. Test the flow end-to-end

1. Open the deployed URL.
2. Scan the QR / note the UPI ID, send a real or test ₹99 payment.
3. Upload the payment screenshot and your email.
4. Confirm you land on the success state and receive the email with the download link.

## Notes on the verification logic

- Claude Vision reads the screenshot and extracts the UPI ID, amount, and timestamp.
- A payment only passes if the UPI ID contains `paridacardos`, the amount is
  **≥ ₹99**, and (when a timestamp is visible) it's recent.
- Screenshots are processed in memory and are not stored — only the resulting
  purchase record (email, verified amount, download token) is written to Supabase.
- Download links expire after 7 days (`expires_at` in the `purchases` table).
