# Coach T Flatrock — Tennis Lesson App

A mobile-first, responsive site for Coach T / Beat The Odds Tennis, built from Coach T's Thumbtack listing (McDonough, GA), accessed December 27, 2026. The app is live at:

`https://henrimety.github.io/coach-t-flatrock/`

## What is wired

- **Request a lesson** — a validated form that posts to FlowForm and emails the submission to the site owner. On success it shows a sent confirmation with the submitted summary. If the request fails, it keeps the user's values, shows an error, and offers the Thumbtack listing as a fallback.
- **Coach T Assistant** — an AI chat assistant powered by Pollinations.ai's free OpenAI-compatible text API. It uses a system prompt with the listing facts and strict rules: it cannot book, hold a time, or send messages, and it points users to the request form or Thumbtack. If the AI service is unavailable, it falls back to scripted answers.
- **Talk to a person / callback** — after an explicit request for a human, or when the assistant escalates, a callback form appears. It posts to FlowForm and emails the name, contact, preferred time, and note to the site owner.
- **Thumbtack** — the marketplace profile and backup handoff. The app does not book, charge, or hold a time.

The site is still a prototype: the forms send email, but they do not create a booking, process payment, or reserve a court. Coach T confirms availability and payment separately.

## Data flows and privacy

- Request and callback submissions are sent to FlowForm (`flowform.to`), which emails them to `henrimetty@yahoo.com`. The FlowForm endpoint URL contains that destination address; this is public by design in generic mode. If you want the address hidden from page source, use a form provider that issues a form ID or access key instead, and update `FORM_ENDPOINT`.
- Chat messages are sent to Pollinations.ai (`text.pollinations.ai`) to generate a reply. The service is anonymous/free and may rate-limit or change. Do not send payment card numbers, government IDs, health information, or other sensitive data in the chat. The chat notice states this in the interface.
- The app does not store submissions in a database. Form service retention is governed by FlowForm's policy; chat history lives only in the browser tab's memory and is cleared when the page closes or the tab is discarded.
- The request form explicitly asks users not to include payment card numbers. The app does not collect payment data.

## Services and limits

- **FlowForm** — free generic form endpoint, no account or API key for the site visitor. Posts are limited to about 30 per minute per server instance, 200 fields, and 1 MB of text. It includes a `_gotcha` honeypot. The app sends JSON and checks for `success: true`.
- **Pollinations.ai** — free anonymous OpenAI-compatible text API. The app posts `{model: "openai", messages: [...]}` and reads `choices[0].message.content`. It has a 20-second timeout and falls back to scripted answers on failure, empty replies, or abort. For a production business, use a provider with an API key and a server-side proxy so the key is not exposed in the browser.
- **GitHub Pages** — static hosting. There is no server-side code in this deployment.

## Verification performed

- Request form: valid submission produced "Request sent to the site owner" and a summary; failed submission kept the values and showed an error without a false confirmation.
- Callback form: valid submission produced "Callback request sent by email" and reset the form.
- Chat: a pricing question returned "$55 per session"; a booking question correctly said it cannot book and pointed to the request form/Thumbtack; a simulated AI outage returned the scripted hours fallback.
- Responsive: checked at 390 px and 1440 px; no horizontal overflow. The chat panel stays above the mobile tab bar.
- Test submissions were sent to the site owner's inbox during verification (`wire-test@example.com`, `live-wire@example.com`, and `live-chat@example.com`). `fail-test@example.com` was blocked by the simulated failure. Delete any test leads you do not need.

## Files

- `index.html` — the complete app, including embedded images, CSS, and both JavaScript blocks.
- `README.md` — this file.
- `coach-avatar.jpg`, `court-1.jpg` — source images from the Thumbtack listing, embedded as data URIs in `index.html`.
- `preview-desktop.png`, `preview-mobile-home.png`, `preview-mobile-form.png` — screenshots.

## Customizing

- The form endpoint is set in the first script block as `FORM_ENDPOINT`. Change it to a different FlowForm URL (or another provider that accepts the same JSON and returns `success: true`).
- The chat endpoint is set as `CHAT_ENDPOINT`. If you replace it, keep the OpenAI-style request shape (`model`, `messages`) and the `choices[0].message.content` response shape, or update `askBot`.
- Update `THUMBTACK_URL` if the profile changes.
- Update the bio, reviews, hours, pricing, and service area to match the current Thumbtack listing before publishing.
- The app title uses "Coach T Flatrock" as requested. The source listing is in McDonough and serves metro Atlanta. If Flatrock is a separate location or brand, update the hero and footer copy accordingly.

## Prototype boundaries

The site is a prototype, not a confirmed booking system. The forms send email to the site owner, but they do not hold a time, take payment, or guarantee a lesson. Coach T reviews each request and confirms availability. If a customer hires through Thumbtack, the Thumbtack Guarantee may apply. Contact is through the Thumbtack profile for marketplace disputes; the site's forms are the direct route for new requests.