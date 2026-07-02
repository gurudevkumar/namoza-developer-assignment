# Task 03 — Integration Design (Written, ~360 words)

**Architecture:** I'd route the form submit through a lightweight serverless function (e.g. a Vercel or AWS Lambda endpoint) rather than Zapier or Make. The form POSTs directly to this endpoint, which makes three synchronous API calls in sequence:

1. **HubSpot Contacts API (direct call)** — I search first by phone using the CRM Search API on a custom `phone_dedupe_key` property, then create-or-update. I avoid the native HubSpot embed or Forms API because neither gives a hook to chain the WhatsApp and Google Ads steps in the same request — I'd have to wait on a HubSpot workflow firing afterward, adding latency.
2. **Karix WhatsApp Business API** — fired immediately after the HubSpot write succeeds, sending the confirmation template.
3. **Google Ads conversion** — the client-side `consultation_form_submitted` dataLayer event fires the browser conversion tag for standard tracking, and the function also uploads an Enhanced Conversion for Leads (matched on hashed phone) as a server-side backstop if the client-side tag is blocked.

I chose direct serverless over Zapier/Make specifically because of the 2-minute WhatsApp SLA: polling-based automation tools introduce trigger latency that can eat a large chunk of that window before the message even starts sending. A synchronous chain keeps the sequence to seconds.

**Biggest failure point:** HubSpot's default deduplication is on **email**, not phone — and this form only collects phone. Two different patients submitting the same number (common in Indian healthcare leads, where a family shares one mobile) will otherwise get silently merged, overwriting one patient's record with another's. My fallback: dedupe on a custom `phone_dedupe_key` property via the Search API before writing. If a phone already exists under a different name, I don't overwrite — I create a new contact, flag both with `shared_phone_flag`, and log the conflict for human review rather than trusting an automatic merge.

**What could break the WhatsApp SLA and how I'd monitor it:** Karix rate limits or downtime, serverless cold starts, or template approval delays are the likely culprits. I'd log a timestamp at each step (form received → HubSpot write complete → Karix sent → delivery confirmed) and alert on any request exceeding 90 seconds, leaving buffer before the 2-minute SLA breaches. If Karix fails outright, the function falls back to SMS via the same account so the patient still gets a confirmation.
