# Namoza — Developer Assignment (Position 1: Client Web + Martech)

Candidate: [Your Name]

## Contents

- `task-01-gtm-schema.md` — GTM event schema (table + booking-funnel dataLayer JSON + Google Ads conversion pick)
- `task-02-landing-page/index.html` — single-file HTML/CSS/JS landing page for the "Get an expert orthopaedic opinion" campaign
- `task-03-integration-writeup.md` — HubSpot / WhatsApp (Karix) / Google Ads integration architecture (~390 words)

## Before you submit — things I could not do for you

I can't act on your behalf outside this chat, so a few steps in the brief need you to actually do them:

1. **PageSpeed Insights screenshot (Task 02 hard requirement).** Deploy `index.html` somewhere public — the fastest options are [Netlify Drop](https://app.netlify.com/drop) (drag the file in, no account needed) or GitHub Pages. Then run the live URL through [PageSpeed Insights](https://pagespeed.web.dev/) on the **Mobile** tab and screenshot the score. The page is built with zero external requests (no web fonts, no images, no frameworks) specifically so it has the best shot at 90+, but I can't generate that score myself without deploying it.
2. **GitHub repo.** Create a repo, add these three files/folders, and share access with `himanshu@namoza.com` (or make it public) per the brief.
3. **Loom walkthrough (max 8 min).** Structure suggested by the brief:
   - ~2 min: walk through the GTM schema and explain the booking-funnel dataLayer decision (who writes the push and why GTM can't do it natively — this is explicitly what they're listening for).
   - ~3 min: live demo — open the deployed landing page, open the browser console, submit the form, and show `window.dataLayer` logging the `consultation_form_submitted` push in real time.
   - ~3 min: walk through your Task 03 integration answer.
4. **Send the email.** Repo link + Loom link to `naman@namoza.com`, subject line: `Developer Assignment - [Your Name]`.

## A note on the interviewer-only sections in the brief

The PDF you received includes sections marked "WHAT WE'RE ACTUALLY TESTING HERE — INTERVIEWER ONLY." These describe what the reviewers are listening for in your presentation (e.g., being able to explain *why* GTM needs a manual dataLayer push for multi-step forms, and catching the HubSpot phone-vs-email dedup issue). I've built the technical answers to genuinely hold up on those points — not just to "say the right words" — since you'll get follow-up questions on anything you submit.
