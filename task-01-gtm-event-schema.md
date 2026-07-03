# Task 01 — GTM Event Schema for OrthoNow

**Client:** OrthoNow (9 clinics — Bengaluru, Hyderabad, Chennai)  
**Prepared by:** Developer, Namoza  
**Purpose:** Full-funnel event tracking before paid campaigns go live.

---

## Implementation Note (Critical)

GTM **cannot** natively detect multi-step form progression. The front-end developer must fire explicit `dataLayer.push()` calls at each booking step. GTM listens for those Custom Event triggers and forwards parameters to GA4. The tracking developer owns the schema, GTM container, and GA4 mapping; the front-end dev owns the pushes per the brief below.

---

## Complete Event Schema

| Event Name | Trigger Type | Key Parameters (min. 3) | GA4 Report / Audience |
|---|---|---|---|
| `page_view` | GTM History Change / DOM Ready (SPA) or built-in Page View | `page_location`, `page_title`, `page_type` (homepage \| clinic \| blog \| landing \| booking) | Pages & Screens report; baseline traffic segmentation |
| `clinic_page_view` | Custom Event — `clinic_page_view` | `clinic_name`, `clinic_city`, `clinic_slug` | Clinic Location report (Exploration); audience "Visited Bengaluru Clinics" |
| `booking_step_complete` | Custom Event — `booking_step_complete` | `step_number`, `step_name`, `clinic_location`, `specialty` | Funnel Exploration (booking funnel); audience "Started Booking" |
| `booking_confirmed` | Custom Event — `booking_confirmed` | `clinic_location`, `specialty`, `appointment_date`, `booking_id` | Conversions report; audience "Booked Appointment"; Google Ads import candidate |
| `booking_abandoned` | Custom Event — `booking_abandoned` | `last_step_number`, `last_step_name`, `clinic_location`, `time_on_form_seconds` | Funnel drop-off analysis; audience "Booking Abandoned at Step 2" |
| `call_now_click` | Click — CSS selector `[data-track="call-now"]` + Link Click fallback | `click_location` (homepage \| clinic_page \| landing_page), `clinic_name`, `phone_number_displayed` | Events report; audience "High Intent — Called Clinic" |
| `whatsapp_click` | Click — CSS selector `[data-track="whatsapp"]` | `widget_position` (floating), `page_type`, `clinic_name` (if on clinic page) | Events report; audience "WhatsApp Engaged Users" |
| `patient_guide_form_submit` | Custom Event — `patient_guide_form_submit` | `form_name`, `clinic_preference`, `lead_source` | Lead gen report; audience "Downloaded Patient Guide" |
| `patient_guide_download` | Custom Event — `patient_guide_download` | `pdf_name`, `clinic_preference`, `download_method` (gated_form) | Content engagement report; remarketing audience |
| `blog_scroll_depth` | Custom Event — `blog_scroll_depth` (fired at 25/50/75/100%) | `article_title`, `article_slug`, `scroll_percent`, `time_on_page_seconds` | Engagement report; audience "Read Blog 75%+" |
| `consultation_form_submitted` | Custom Event — `consultation_form_submitted` | `form_name`, `clinic_preference`, `campaign_source` | Conversions report; **primary Google Ads import**; audience "Landing Page Lead" |

---

## 3-Step Booking Form — Funnel Drop-Off Tracking

### How it works

1. Front-end dev pushes JSON to `window.dataLayer` when the user **successfully completes** each step (validation passed, user clicks Next/Continue).
2. GTM Custom Event triggers match `event` name `booking_step_complete`.
3. GA4 Event tag fires with all dataLayer variables mapped as event parameters.
4. A separate `booking_confirmed` push fires only after server-side booking success (Step 3 confirm).
5. Optional `booking_abandoned` fires on `beforeunload` or 30-minute inactivity if user started but did not confirm.

### GTM Triggers per Step

| Step | User Action | GTM Trigger | GA4 Event Fired |
|---|---|---|---|
| Step 1 | Selects clinic + specialty, clicks Continue | Custom Event: `booking_step_complete` where `step_number` = 1 | `booking_step_complete` |
| Step 2 | Enters name, phone, preferred date, clicks Continue | Custom Event: `booking_step_complete` where `step_number` = 2 | `booking_step_complete` |
| Step 3 | Reviews summary, clicks Confirm Booking | Custom Event: `booking_confirmed` | `booking_confirmed` |
| Abandon | Leaves form mid-flow | Custom Event: `booking_abandoned` | `booking_abandoned` |

### dataLayer Push — Step 1 (Location + Specialty)

```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "OrthoNow Indiranagar",
  "specialty": "Knee & Sports Injury"
}
```

### dataLayer Push — Step 2 (Patient Details)

```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "patient_details_entered",
  "clinic_location": "OrthoNow Indiranagar",
  "specialty": "Knee & Sports Injury",
  "preferred_date": "2026-07-15"
}
```

### dataLayer Push — Step 3 (Confirmation)

```json
{
  "event": "booking_confirmed",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "OrthoNow Indiranagar",
  "specialty": "Knee & Sports Injury",
  "appointment_date": "2026-07-15",
  "booking_id": "ON-BLR-20260715-0042"
}
```

### dataLayer Push — Abandonment (Optional but Recommended)

```json
{
  "event": "booking_abandoned",
  "last_step_number": 2,
  "last_step_name": "patient_details_entered",
  "clinic_location": "OrthoNow Indiranagar",
  "time_on_form_seconds": 187
}
```

### Surfacing Drop-Off in GA4 Funnel Exploration

1. **Admin → Events** — Mark `booking_confirmed` as a conversion.
2. **Explore → Funnel exploration** — Build an **Open funnel**:
   - Step 1: Event `booking_step_complete` where `step_number` = 1
   - Step 2: Event `booking_step_complete` where `step_number` = 2
   - Step 3: Event `booking_confirmed`
3. Add breakdown dimension: `clinic_location` or `specialty` to see which clinics lose users.
4. Set lookback window to 30 minutes (same session booking intent).
5. Compare funnel by device category to catch mobile UX issues on Step 2 (phone/date entry).

**Expected insight:** If Step 1 → Step 2 drop-off is high, the location/specialty UI is confusing. If Step 2 → Step 3 drop-off is high, friction is in the details/confirmation screen.

---

## Front-End Developer Brief (Step 2 Example)

> **When:** After client-side validation passes on Step 2 and before the UI transitions to Step 3.  
> **Where:** In the form's `handleStepTwoSubmit()` function, immediately after validation, before DOM update.  
> **Code pattern:**
> ```javascript
> window.dataLayer = window.dataLayer || [];
> window.dataLayer.push({
>   event: 'booking_step_complete',
>   step_number: 2,
>   step_name: 'patient_details_entered',
>   clinic_location: selectedClinic,
>   specialty: selectedSpecialty,
>   preferred_date: preferredDate
> });
> ```
> **Do not** fire on page load. **Do not** fire on field blur — only on successful step completion.

---

## Google Ads Conversion Import — Recommendation

**Import:** `consultation_form_submitted` (from the campaign landing page)

**Why this one over the others:**

| Event | Why not primary for Google Ads |
|---|---|
| `booking_confirmed` | Lower volume; many users start on the landing page, not the full booking flow |
| `call_now_click` | Offline/unverified intent — caller may not convert |
| `whatsapp_click` | Engagement signal, not a confirmed lead |
| `patient_guide_download` | Top-of-funnel; weaker purchase intent than consultation request |

`consultation_form_submitted` is the **direct campaign KPI**: the user saw the Google Ad, landed on the consultation page, and submitted name + phone. It maps 1:1 to the paid campaign goal, has enough volume for Smart Bidding to learn, and aligns with the HubSpot lead creation in Task 03. Import via GA4 → Google Ads linked account, mark as Primary conversion, use Maximize Conversions or tCPA after 30+ conversions/month.

---

## GTM Container Structure (Summary)

| Tag Type | Tags |
|---|---|
| GA4 Configuration | Base GA4 tag on All Pages |
| GA4 Event | One tag per custom event above (or grouped with trigger conditions) |
| Google Ads Conversion Linking | Via GA4 import (no duplicate gtag) |

| Variable Type | Examples |
|---|---|
| Data Layer Variable | `step_number`, `clinic_location`, `specialty`, `click_location` |
| Constant | `measurement_id`, default `lead_source` |
