# OrthoNow — Namoza Developer Assignment

**Candidate submission for:** Developer, Position 1  
**Client scenario:** OrthoNow (9 orthopaedic clinics, Bengaluru / Hyderabad / Chennai)

---

## Repo Contents

| File / Folder | Task | Description |
|---|---|---|
| [`task-01-gtm-event-schema.md`](task-01-gtm-event-schema.md) | Task 01 | Complete GTM event schema table, booking funnel JSON, GA4 Funnel setup, Google Ads conversion pick |
| [`task-02-landing-page/index.html`](task-02-landing-page/index.html) | Task 02 | Single-file consultation landing page (HTML/CSS/JS) |
| [`task-02-landing-page/screenshots/`](task-02-landing-page/screenshots/) | Task 02 | PageSpeed Insights mobile screenshot (add before submission) |
| [`task-03-integration-design.md`](task-03-integration-design.md) | Task 03 | HubSpot + Karix WhatsApp + Google Ads integration architecture (~380 words) |

---

## Task 02 — How to Test Locally

1. Open `task-02-landing-page/index.html` in Chrome (double-click or drag into browser).
2. Open DevTools → **Console**.
3. Fill in Name + Phone + Clinic, click **Book My Consultation**.
4. Confirm console shows: `[OrthoNow] dataLayer push: { event: 'consultation_form_submitted', ... }`
5. Confirm thank-you message appears without page reload.

---

## Task 02 — PageSpeed Screenshot

1. Go to [PageSpeed Insights](https://pagespeed.web.dev/)
2. Test URL: host the file locally or deploy to GitHub Pages / Netlify Drop.
   - **Quick local option:** `npx serve task-02-landing-page` then paste `http://localhost:3000`
3. Run **Mobile** analysis — target score **90+** (local Lighthouse scored **100**).
4. Save screenshot to `task-02-landing-page/screenshots/pagespeed-mobile.png`.

---

## Loom Walkthrough Checklist (max 8 min)

| Section | Time | What to show |
|---|---|---|
| GTM schema | ~2 min | Walk through `task-01-gtm-event-schema.md` — booking funnel JSON, who writes dataLayer pushes |
| Landing page demo | ~3 min | Open `index.html`, submit form, show `window.dataLayer` in console |
| Integration design | ~3 min | Walk through `task-03-integration-design.md` — phone dedup trap, WhatsApp SLA |

---

## Submission

- **GitHub:** Push this repo (public or invite `himanshu@namoza.com`)
- **Email:** naman@namoza.com — subject `Developer Assignment - [Your Name]`
- **Attach:** Repo link + Loom link
