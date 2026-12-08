PROJECT_NAME: village-veterinary-hospital-kilkenny
REPO_NAME: village-veterinary-hospital-kilkenny-site
CLIENT_NAME: Village Veterinary Hospital Kilkenny
CLIENT_TYPE: Veterinary Hospital & Pet Care Clinic
CLIENT_CITY: Kilkenny, Ireland
CLIENT_ADDRESS: Cashel House, Kells Rd, Cashel, Kilkenny, R95 PY72, Ireland
CLIENT_URL: http://www.villagevet.ie/
CLIENT_EMAIL: info@villagevet.ie
CLIENT_PHONE_DISPLAY: 056-7762674
CLIENT_PHONE_INTL: +353 56 776 2674
WHATSAPP_NUMBER: 353567762674
LANGUAGE: English

CURRENT_SITE_WEAKNESSES:
- Current site runs over plain HTTP (not HTTPS), has an "Untitled Document" title, displays a "Website under refurbishment" message, and presents appointment windows in a fragmented way that is hard for pet owners on mobile to scan quickly.
- Strong local reputation (4.8 stars across 390 reviews on Google Maps) deserves a clean, trustworthy, modern site with clear appointment requests, services/pet care info, travel/health guidance, and 24/7 out-of-hours emergency instructions.

BUSINESS_DETAILS:
- Reputation: 4.8 out of 5 across 390 Google Maps reviews in Kilkenny, Ireland.
- Hours & Appointments:
  - Google Maps Hours: Mon–Fri 8:30 AM – 6:45 PM, Sat 9:00 AM – 5:00 PM, Sun Closed
  - Current Site Appointment Windows: 9:00 AM – 12:45 PM, 2:00 PM – 4:45 PM, 6:00 PM – 6:45 PM (by appointment, with urgent veterinary cases prioritized and out-of-hours emergency assistance via 056-7762674)
- Services & Care Areas to Organize Clearly:
  - Routine Consultations & Appointments (clear appointment request flow + urgent case prioritization)
  - Pet Health & Preventive Care
  - Pet Travel & Pet Passport Guidance (international travel requirements)
  - Out-of-Hours Emergency Care (clear callout to call 056-7762674 outside regular hours)
  - Helpful Pet Owner FAQ Accordion (booking appointments, appointment windows, pet travel/passports, out-of-hours emergencies, location & directions in Kilkenny)

INTERACTIVE_BOOKING_AND_MEDIA_RULES:
- Crawl `http://www.villagevet.ie/` and its subpages (`/facilities.html`, `/location.html`, `/pet_health.html`, `/pet_travel.html` if accessible) during `client-research` to inspect/download any real logo or clinic photos into `public/images/client/`, marking every asset truthfully as `[REAL]` or `[GENERIC_STOCK]` in `CLIENT_RESEARCH.md`.
- Build a modern, mobile-first veterinary hospital website in `public/` (`public/index.html` + `public/data/content.json`) for Village Veterinary Hospital Kilkenny featuring clear service cards, appointment time slots & booking request form (routing to WhatsApp `353567762674` and one-click call `+353 56 776 2674` / `056-7762674`), an interactive FAQ accordion, and Google Maps location info for `Cashel House, Kells Rd, Cashel, Kilkenny, R95 PY72, Ireland`.
- Do NOT create `public/admin.html`.

OUTREACH_AND_DEPLOYMENT:
- Deploy `public` strictly to Cloudflare Pages (`https://village-veterinary-hospital-kilkenny.pages.dev` — NEVER `*.workers.dev`).
- Create Gmail outreach draft to `info@villagevet.ie` strictly following `High-Reply Human Outreach Draft Rules` in `ship-notify-log/SKILL.md`:
  - Highlight their strong 4.8-star reputation across 390 reviews in Kilkenny, gently note that their current site is on HTTP rather than HTTPS and still shows a refurbishment/unfinished state that makes appointment windows and services harder to scan on phones, and present `https://village-veterinary-hospital-kilkenny.pages.dev` with clear appointment requests, services, and FAQs.
  - Honestly state whether real images/logo from their site were used or temporary placeholders.
  - NO em-dashes, NO bullet lists, NO pricing or admin panel mentions, and end with the exact Anis / Founder, Anixis signature.
