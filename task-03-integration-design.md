# Task 03 — HubSpot + WhatsApp + Google Ads Integration Design

## End-to-End Architecture

On form submit, the landing page POSTs `{ name, phone }` to a **Namoza middleware** (Cloudflare Worker or AWS Lambda) — never directly to HubSpot. API keys stay server-side; one endpoint orchestrates all three outcomes.

**HubSpot (direct CRM API v3, not embed or Zapier):** Middleware upserts contacts using phone as the dedup key. HubSpot defaults to email dedup — useless here since we only collect phone. We normalize to E.164 (`+91XXXXXXXXXX`), search via `/crm/v3/objects/contacts/search`, then create or patch. Properties: `firstname`, `phone`, `clinic_preference` = "Bengaluru - Nearest Available" (campaign is geo-targeted), `hs_lead_status` = "New Enquiry", `lead_source` = "Google Ads - Consultation Landing Page". Direct API gives sub-second latency and full dedup control. If two patients submit the same phone with different names, the existing record updates (latest name wins) and a timeline note logs the duplicate — no split contacts.

**WhatsApp (Karix WABA API):** After HubSpot success, middleware calls Karix REST API with template `consultation_enquiry_confirm`. Runs in parallel with HubSpot where possible to protect the 2-minute SLA.

**Google Ads conversion:** Client-side `dataLayer.push({ event: 'consultation_form_submitted' })` fires on submit. GTM → GA4 → Google Ads import as primary conversion. Server-side offline conversion upload is a fallback if ad-blockers suppress the tag.

## Single Biggest Failure Point + Fallback

**Failure point:** Karix WhatsApp API downtime — patient gets no confirmation despite a valid HubSpot lead.

**Fallback:** Every submission enters a durable queue (Cloudflare Queues/SQS). Non-200 from Karix triggers 3 retries with exponential backoff over 15 minutes. After exhaustion, fallback SMS via Karix SMS API. If that fails, HubSpot workflow alerts the clinic coordinator on Slack with patient details for manual callback within 10 minutes.

## WhatsApp 2-Minute SLA — Risks & Monitoring

**What breaks it:** Karix rate limits, invalid phone formats, WABA template pause by Meta, middleware cold starts, sequential HubSpot-then-WhatsApp chaining adding latency.

**Mitigation:** Validate phone client-side and server-side. Run HubSpot and Karix in parallel. Pre-warm serverless functions during campaign hours.

**Monitoring:** Log `{ submission_id, hubspot_status, karix_status, latency_ms }` to Datadog. Alert if `karix_latency_ms > 90000` or failure rate exceeds 5% in 15 minutes. HubSpot backstop: if `whatsapp_sent != true` after 3 minutes, flag contact for manual follow-up.
