# Task 01 — GTM Event Schema: OrthoNow

## Full Event Schema

| Event Name | Trigger Type | Key Parameters | GA4 Report / Audience it feeds |
|---|---|---|---|
| `booking_form_started` | Custom Event (dataLayer push on step-1 container becoming visible / form opened) | `form_location` (page URL), `entry_point` (e.g. `homepage_hero_cta`, `clinic_page_cta`), `timestamp` | Engagement report; seeds a "Started Booking" audience for remarketing |
| `booking_step_complete` (step 1) | Custom Event — dataLayer push fired by front-end on "Next" button click | `step_number: 1`, `step_name: "location_specialty_selected"`, `clinic_location`, `specialty` | Funnel Exploration (step 1 → step 2 drop-off) |
| `booking_step_complete` (step 2) | Custom Event — dataLayer push fired by front-end on "Next" button click | `step_number: 2`, `step_name: "contact_details_entered"`, `clinic_location`, `preferred_date` | Funnel Exploration (step 2 → step 3 drop-off) |
| `booking_confirmed` | Custom Event — dataLayer push fired by front-end on final "Confirm" click, after successful form validation/submission | `step_number: 3`, `clinic_location`, `specialty`, `booking_id` | Primary conversion event; feeds Google Ads conversion import |
| `call_now_click` | GTM Click Trigger — Just Links, matches `tel:` href pattern | `button_location` (`homepage`, `clinic_page`, `landing_page`), `clinic_name` (blank if not clinic-specific), `phone_number` | Engagement report; "High Intent — Call" audience |
| `whatsapp_widget_click` | GTM Click Trigger — Just Links, matches href containing `wa.me` | `page_location`, `device_category`, `widget_position` (`floating_bottom_right`) | Engagement report; "High Intent — Chat" audience |
| `patient_guide_download` | Custom Event — dataLayer push fired after gated form (name + phone) validates successfully and PDF download initiates | `form_name: "patient_guide_gate"`, `lead_source` (page it was gated on), `page_location` | Lead-gen funnel; "Guide Downloaders" nurture audience |
| `clinic_page_view` | GTM Page View Trigger (History Change + Page View combined), condition: Page Path matches `/clinics/*` | `clinic_name`, `clinic_city`, `page_path` | Location-level engagement report; feeds per-clinic performance comparison |
| `blog_scroll_depth` | Built-in GTM Scroll Depth Trigger — vertical thresholds 25/50/75/90% | `percent_scrolled`, `article_title`, `page_path` | Content engagement report; qualifies "Engaged Reader" audience for retargeting |

Notes on trigger design:
- `call_now_click` and `whatsapp_widget_click` use native GTM click listening because they're simple anchor-tag interactions — no custom dataLayer work needed from the dev team.
- `clinic_page_view` and `blog_scroll_depth` are also natively handled by GTM's built-in triggers (Page View / Scroll Depth) since they're DOM- and URL-based, not app-state-based.
- The booking funnel is different — covered below.

---

## Booking Form Funnel — Tracking Drop-off Between Steps

**The core issue:** OrthoNow's booking form is a 3-step, single-page (likely JS-driven, no page reload between steps) form. GTM's native triggers — Click, Page View, Form Submission — cannot detect "user moved from step 2 to step 3" inside a component that doesn't reload the page or fire a native `submit` event per step. GTM only sees what the DOM or the dataLayer tells it. For per-step tracking, **the front-end developer has to manually push a dataLayer event at each step transition** — GTM cannot infer this on its own.

**Who writes the push:** the front-end dev, not the GTM/analytics person. My job as the person implementing GTM is to specify exactly what to push, when, and with what shape — then the dev wires it into the button handlers.

**What I'd brief the front-end dev to do**, step by step:

1. On the `onClick` handler of the "Next" button at the end of Step 1 (after client-side validation passes, before advancing state), push:

```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar - Bengaluru",
  "specialty": "Knee & Joint Care"
}
```

2. On the `onClick` handler of the "Next" button at the end of Step 2:

```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "contact_details_entered",
  "clinic_location": "Indiranagar - Bengaluru",
  "preferred_date": "2026-07-10"
}
```

3. On the `onClick` handler of "Confirm Booking" at Step 3, **after** the backend confirms the booking was actually created (not just on click — this avoids counting failed submissions as conversions):

```json
{
  "event": "booking_confirmed",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "Indiranagar - Bengaluru",
  "specialty": "Knee & Joint Care",
  "booking_id": "ON-20260703-0472"
}
```

**GTM trigger setup for each:** a single Custom Event trigger per event name (`booking_step_complete`, `booking_confirmed`), with a Data Layer Variable for `step_number` used to differentiate step 1 vs step 2 inside the same trigger where needed, or split into two triggers filtered on `step_number` if step-specific tags are required downstream.

**Surfacing drop-off in GA4 Funnel Exploration:**
- Build a Funnel Exploration with an **open funnel**, steps defined as: Step 1 = `booking_step_complete` where `step_number = 1` → Step 2 = `booking_step_complete` where `step_number = 2` → Step 3 = `booking_confirmed`.
- Turn on "show elapsed time" to see how long users take between steps — useful for spotting whether Step 2 (entering personal details) is a time-drop rather than an abandonment.
- Break the funnel down by `clinic_location` and `specialty` as secondary dimensions to see if drop-off is concentrated in specific clinics (could indicate availability/scheduling friction) or specialties.
- The gap between Step 1 completion and Step 2 completion is the one to watch first — that's where users move from low-commitment (browsing) to high-commitment (giving personal contact info), and is typically the highest-drop-off transition in healthcare lead forms.

---

## Conversion Action to Import into Google Ads

**Import `booking_confirmed`, not `booking_step_complete`, `call_now_click`, or `whatsapp_widget_click`.**

Why this one over the others:
- It's the only event that represents a **completed, backend-confirmed action** — an actual appointment on the books, not just engagement or intent. Google Ads' bidding algorithms (Target CPA / Maximize Conversions) optimize toward whatever conversion action is imported; feeding it partial-funnel signals (like step 1 completion) will train the algorithm to chase people who start filling a form but never finish, which inflates cost without producing bookings.
- `call_now_click` and `whatsapp_widget_click` are valuable engagement signals but not verifiable conversions — a clicked `tel:` link doesn't confirm a call actually happened or that it resulted in a booking, so importing it risks optimizing spend toward clicks rather than patients.
- `booking_confirmed` is the closest proxy to real business value (a scheduled consultation), which is what the performance marketing team actually needs the algorithm to chase.
