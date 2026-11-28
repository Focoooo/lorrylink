# LorryLink — mobile marketplace demo

No build, package installation, API key or account required. Open index.html to try the local demo. For full PWA functionality run `python -m http.server 8000` from this folder and visit http://localhost:8000. On a phone, host the folder on an HTTPS static hosting service (e.g. Netlify Drop) then open the link and use the browser's Install/Add to Home Screen command. Plain HTTP on a phone's LAN address generally does not support geolocation or service workers.

## Demo script
1. Explore the map and list. The Chennai location and four sample freight jobs are preloaded; pickup distance is straight-line. Use Filters or change vehicle preferences under Profile.
2. Open a load, accept it, and view Trips. Advance pickup, loading and destination statuses. Navigation opens a map destination externally; it is not truck-aware routing.
3. Complete delivery using sample OTP **1234** or an uploaded delivery image. Earnings shows a pending payout.
4. Under Profile open Operations; mark the payout paid (simulated). Return to Driver and check Earnings.
5. Open Shipper workspace to publish a sample load, then return to Driver to discover it. Reset data in Profile if needed.

GPS is opt-in, browser permission required, and is only used in the current browser. Sample jobs remain in Chennai even if your GPS is elsewhere. Use demo location to return. Maps use online OpenStreetMap tiles, with a schematic background if tiles are unavailable; no tiles are cached by the service worker. Use a contracted map provider for production. Loaded-trip distances are illustrative; custom jobs use a straight-line approximation multiplied by 1.2. All job, trip, proof and payment state is localStorage, scoped to the browser/origin, not a shared backend. Photos are resized locally. No real driver verification, notifications, payment gateway, transaction concurrency, server authentication or real dispatch. Avoid entering personal data; reset the demo to clear local records. The service worker caches the shell for offline use after the first successful load.

## Files
- index.html: app markup, styling and JavaScript (no dependencies)
- manifest.json, sw.js, icon PNGs: installable app configuration

## Production next steps
Replace local storage with authenticated APIs and a transactional PostgreSQL/PostGIS database. Implement real customer onboarding, driver verification, server-side matching and state transitions, permissions, proof-of-delivery storage, truck-aware routing and payment settlement with approved providers. See the earlier product specification for backend design.
