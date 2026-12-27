# Coach T Flatrock — Tennis Lesson App

A self-contained, mobile-first prototype site for Coach T / Beat The Odds Tennis. It is built from Coach T's Thumbtack listing (McDonough, GA), accessed December 27, 2026.

## Run it

Open `index.html` in a browser. There is no build step, server, or dependency.

To serve it locally instead:

```bash
cd CoachT-Flatrock
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## What is included

- Home view with the real listing details: 40+ years playing, D1 college tennis, USAF service, 25+ years coaching, Girls Head Coach at MidTown HS, background check, 35 reviews and a 5.0 average, and the $55 per-session rate with military discounts.
- Coach view with the biography, credentials, levels, what a session includes, and what to bring.
- Request form with validation, a live summary, a drafted-request confirmation, a copy button, and a link to Coach T's Thumbtack listing.
- Responsive mobile layout with a bottom tab bar and a desktop layout with a top nav.
- Embedded photos and no external runtime dependencies.

## Prototype boundaries

The request form is a prototype. It keeps the request in the current tab, does not send it, does not store it, and does not hold a time. The real handoff is Coach T's Thumbtack profile. The confirmation page says this plainly and provides a copy button plus the Thumbtack link.

Contact is through the Thumbtack profile; the source listing does not publish a separate phone number or email address.

## Files

- `index.html` — the complete app, including embedded images and CSS/JS.
- `coach-avatar.jpg` — source profile image from the Thumbtack listing.
- `court-1.jpg` — source project image from the Thumbtack listing.
- `preview-desktop.png` — desktop screenshot.
- `preview-mobile-home.png` — phone screenshot of the home view.
- `preview-mobile-form.png` — phone screenshot of the request form.

## Customizing

- Update the Thumbtack URL in `index.html` if the profile changes.
- Replace the embedded photos by re-adding them as data URIs or serving them locally.
- Update the bio, reviews, hours, and pricing to match the current Thumbtack listing before publishing.
- The app title uses "Coach T Flatrock" as requested. The source listing is in McDonough and serves metro Atlanta. If Flatrock is a separate location or brand, update the hero and footer copy accordingly.

This is a prototype, not a confirmed booking system.