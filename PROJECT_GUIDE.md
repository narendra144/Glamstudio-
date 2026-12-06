# PROJECT_GUIDE.md — Glam Studio by Mansi (AI Self-Healing & Maintenance Guide)

> **Instructions for any AI Coding Agent (Cursor / Claude Code / Gemini):**
> Read this entire file before editing any code in this repository. Preserve all business rules, safety constraints, design tokens, and n8n webhook payload fields unless the owner explicitly asks to change them.

---

## 1. Business Overview & Brand Rules
- **Brand:** Glam Studio by Mansi
- **Location:** Haldwani, Uttarakhand (Pin: 263139)
- **Artist:** Mansi — VLCC Certified Cosmetologist & Makeup Artist (5+ years experience, ex-Yes Madam & Makeover The Beauty Lounge)
- **Strict Policy:** **Strictly Female Clients / Family Homes Only.** Never remove the safety declaration checkbox or WhatsApp verification step (10-sec voice note / video call).
- **WhatsApp Business Number:** `+91 7830666281` (Do NOT replace unless instructed by owner).
- **Working Hours:** 9:30 AM – 7:00 PM (60-minute travel buffer between bookings).
- **Growth Rule:** Do NOT add society referral discount popups (tested in Haldwani, did not convert).

---

## 2. Hosting & Deployment Architecture
- **Current Host:** Hostinger VPS (`KVM 1`, India) running **Easypanel**.
- **Deployment Method:** Connected directly to this GitHub repository (`main` branch). Any commit pushed to `main` can be redeployed in Easypanel with 1 click.
- **Automation Backend:** Self-hosted **n8n** inside the same Easypanel project (`glamstudio`).
- **Portability:** Zero hardcoded server paths. Moving to a new Hostinger account only requires reconnecting this GitHub repo in the new Easypanel and updating `CONFIG.N8N_BOOKING_WEBHOOK_URL` / `CONFIG.N8N_CHAT_WEBHOOK_URL` inside `index.html`.

---

## 3. Design System (Luxury Boutique UI/UX)
Never alter the default luxury palette unless adding a new festival theme inside `THEMES`:
- **Ivory Background:** `#FAF8F5`
- **Sand Surface:** `#F2ECE3`
- **Champagne Gold Accent:** `#B68F4C`
- **Espresso Ink / Primary:** `#1F1A17`
- **Typography:** `Cormorant Garamond` (headings) + `Plus Jakarta Sans` (body/UI)
- **Mobile-First PWA:** Must keep sticky bottom mobile navigation (`Home`, `Packages`, `Cart`, `Bookings`) and `manifest.json` + `sw.js` intact.

---

## 4. Key Configuration Variables (Top of `<script>` in `index.html`)
Edit ONLY these values when connecting n8n, UPI, or changing rules:
- `N8N_BOOKING_WEBHOOK_URL`: Paste your live n8n Booking Webhook POST URL here.
- `N8N_CHAT_WEBHOOK_URL`: Paste your live n8n AI Chat Webhook POST URL (Gemini Free API) here.
- `WHATSAPP_NUMBER`: `"917830666281"`
- `UPI_ID`: Owner's UPI ID for ₹100 optional booking token (e.g., `"mansi@upi"`).
- `MIN_ORDER`: `499` (Minimum doorstep visit bill in INR).
- `OWNER_PIN`: `"2026"` (PIN for the no-code Owner Mode drawer in footer).

---

## 5. n8n Webhook JSON Contract (Do Not Break Field Names)
### A. Booking Webhook (`POST CONFIG.N8N_BOOKING_WEBHOOK_URL`)
```json
{
  "booking_id": "GSM-4821",
  "created_at": "2026-12-05T14:30:00.000Z",
  "customer_name": "Priya Joshi",
  "phone": "9876543210",
  "preferred_language": "Hinglish",
  "locality": "Mukhani",
  "address": "Near Mukhani Chauraha, Haldwani",
  "date": "2026-12-06",
  "time_slot": "12:00 PM",
  "product_mode": "sealed_kit",
  "items": [
    { "id": "f1", "name": "O3+ Bridal Glow Mono-Dose Facial", "variant": "Normal / Glow", "qty": 1, "price": 1199 }
  ],
  "subtotal": 1199,
  "slab_discount": 60,
  "afternoon_discount": 50,
  "coupon_code": "FIRST100",
  "coupon_discount": 100,
  "final_total": 989,
  "payment_method": "Pay After Service",
  "token_amount": 0,
  "verification_method": "10-Sec WhatsApp Voice Note",
  "female_only_confirmed": true,
  "reminder_28_day_opt_in": true
}
```

### B. Multilingual AI Chat Webhook (`POST CONFIG.N8N_CHAT_WEBHOOK_URL`)
- **Request:** `{ "message": "...", "language": "Hindi | Hinglish | English", "session_id": "..." }`
- **Expected Response:** `{ "reply": "..." }`

---

## 6. How to Add New Features Safely Later
1. **Add a New Service:** Add an object to the `DEFAULT_SERVICES` array in `index.html` with `id`, `cat`, `name`, `brand`, `duration`, `kitPrice`, `ownPrice`, `parlourPrice`, `variants`, `desc`, and `highlights`.
2. **Add a New Coupon:** Add an entry to `COUPONS` in `index.html`.
3. **Add a New Haldwani Area:** Append to `LOCALITIES` array.
4. **Before Major Edits:** Take a Hostinger VPS Snapshot or commit a clean checkpoint on GitHub so you can roll back in 1 click.
