# LorryLink

**Connecting freight, drivers and businesses.**

LorryLink is a mobile-first freight marketplace prototype designed to simplify the process of finding loads, managing deliveries and connecting truck drivers with businesses that need transportation services.

The project demonstrates how a single digital platform could make freight operations more accessible, transparent and efficient.

## Features

| Module | Functionality |
| --- | --- |
| Driver marketplace | Discover nearby loads using an interactive map or list, with distance, payout and vehicle filters. |
| Trip management | Accept or decline loads, track delivery progress and view trip history. |
| Navigation | Use optional device GPS and open routes in Google Maps. |
| Delivery verification | Demonstrate proof of delivery using an OTP or an optional photo. |
| Earnings | View trip earnings and simulate payouts. |
| Shipper portal | Create and manage freight job listings within the demo. |
| Operations dashboard | Monitor loads and delivery activity. |
| Mobile experience | Responsive interface with progressive web app (PWA) support when properly hosted. |

## Technology Stack

- HTML5, CSS3 and JavaScript
- OpenStreetMap — interactive map data
- Geolocation API — optional device location
- LocalStorage — browser-based demo data persistence
- Progressive Web App (PWA) — installable web experience with the required companion files

## Getting Started

Clone the repository:

```bash
git clone https://github.com/Focoooo/lorrylink.git
cd lorrylink
```

With Python installed, start a local web server from the folder containing the app's HTML files:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in your browser. If a directory listing appears, select the app's HTML file. If the web files are inside a `www` folder, run the server from that folder instead.

The demo delivery verification OTP is `1234`.

## Mobile Demo

For an installable phone demo, host the web files over HTTPS with the PWA manifest and service worker included. On iPhone, open the hosted URL in Safari, select **Share**, then **Add to Home Screen**. Installation support depends on the browser and configuration.

## Project Status

LorryLink is a proof of concept, not a production freight booking service. Loads and payments are simulated, and data is stored locally in the browser rather than shared through a live backend. GPS requires permission, map tiles require internet access, and delivery photos are not transmitted. Navigation previews do not guarantee truck-compatible routes.

## Future Scope

- Secure driver and business authentication
- Shared real-time freight database and live vehicle tracking
- Verified drivers and shippers
- Secure payment gateway integration
- Intelligent load matching and route optimization
- Real-time notifications and fleet management

---

**LorryLink** — A simpler approach to freight transportation.
