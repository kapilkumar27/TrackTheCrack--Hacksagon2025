<div align="center">

<img src="icons/logo-one.png" alt="Track The Crack Logo" width="88" />

# Track The Crack

**Spot a road hazard. Track every repair to completion.**

A community-powered civic road safety platform for reporting potholes, flooded streets, and open manholes with photo proof, interactive Leaflet mapping, and real-time Firebase tracking.

<p>
  <img src="https://img.shields.io/badge/Hacksagon-2025-F59E0B?style=for-the-badge&labelColor=0F172A" alt="Hacksagon 2025" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white&labelColor=0F172A" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white&labelColor=0F172A" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black&labelColor=0F172A" alt="JavaScript" />
</p>
<p>
  <img src="https://img.shields.io/badge/Leaflet-OpenStreetMap-199900?style=for-the-badge&logo=leaflet&logoColor=white&labelColor=0F172A" alt="Leaflet" />
  <img src="https://img.shields.io/badge/Firebase-RTDB%20%7C%20Auth%20%7C%20Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black&labelColor=0F172A" alt="Firebase" />
  <img src="https://img.shields.io/badge/Cloudinary-Media%20CDN-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white&labelColor=0F172A" alt="Cloudinary" />
  <img src="https://img.shields.io/badge/License-MIT-15803D?style=for-the-badge&labelColor=0F172A" alt="MIT License" />
</p>

<p>
  <a href="#features">Features</a> &bull;
  <a href="#pages-overview">Pages</a> &bull;
  <a href="#design-system">Design System</a> &bull;
  <a href="#system-architecture">Architecture</a> &bull;
  <a href="#quick-start">Quick Start</a> &bull;
  <a href="#team-tech-titans">Team</a> &bull;
  <a href="#faq">FAQ</a>
</p>

</div>

---

## Why Track The Crack?

A deep pothole, an uncovered storm manhole, or a flooded intersection is not just a daily commute annoyance — it is a direct safety threat to cyclists, pedestrians, and drivers. **Track The Crack** turns everyday commuters into real-time road sensors by pairing instant mobile-first reporting with live spatial mapping and community verification.

<a id="features"></a>

## Core Features

| Capability | How It Helps Commuters & Cities |
| :--- | :--- |
| **Live Hazard Feed & Triage** | Real-time hazard cards synced from Firebase Realtime Database, sorted by net community urgency (`upvotes - downvotes`), with one-tap voting and solved-status confirmation. |
| **Interactive Split-Screen Map** | Full-height **Leaflet + OpenStreetMap** explorer with category filters (*Potholes*, *Flooded Roads*, *Open Manholes*), street search, proximity alert banner, and floating detail cards. |
| **Photo + GPS Pin Reporting** | Drag-and-drop photo upload powered by **Cloudinary**, category & severity selectors, and an interactive Leaflet pin-picker with browser Geolocation support. |
| **Civic Accounts & Auth** | Email/password registration and login via **Firebase Authentication**, backed by **Cloud Firestore** user profiles (`users/{uid}`) and Google Sign-In support. |
| **Mobile-First Responsive UI** | Built on CSS custom properties (`css/style.css`) with zero horizontal overflow from `375px` mobile up to `1440px` desktop, `44px+` touch targets, and a slide-over mobile drawer. |

---

<a id="pages-overview"></a>

## Pages Overview

| Page | File | Purpose & Key UI Components |
| :--- | :--- | :--- |
| **Home** | [`index.html`](index.html) | Civic hero with interactive *Nearby Active Hazards* mini-map card, 4 KPI metric cards, 3-step workflow, and live searchable Firebase community feed. |
| **Live Hazard Map** | [`maps.html`](maps.html) | Split-screen sidebar + full-height Leaflet map, dismissible proximity alert, category chips, floating search pill, legend, and hazard preview sheet. |
| **Report Hazard** | [`Report.html`](Report.html) | Two-column submission card featuring photo dropzone with live preview, category pills, severity segmented control, character-counted description, and Leaflet pin picker. |
| **Sign In / Sign Up** | [`signup.html`](signup.html) | 50/50 split-screen blueprint brand panel + centered auth card with `Log In` / `Sign Up` segmented toggle, password visibility toggle, and Google auth button. |
| **About Us** | [`aboutus.html`](aboutus.html) | Dark blueprint hero with *Community Impact* stats, *Team Tech Titans* cards, Core Technology Stack bar, interactive FAQ accordion, and contact strip. |

---

<a id="design-system"></a>

## Design System

The `ui-redesign` branch unifies all 5 views under a cohesive **Slate Navy + Off-White + Safety Amber** civic palette documented in [`DESIGN.md`](DESIGN.md):

| Token Role | Hex | Preview | Usage |
| :--- | :---: | :---: | :--- |
| **Slate Navy 950** | `#0B162C` | ![#0B162C](https://img.shields.io/badge/-%230B162C-0B162C?style=flat-square) | Dark blueprint heroes, auth brand panel, global footer |
| **Slate Navy 900** | `#0F172A` | ![#0F172A](https://img.shields.io/badge/-%230F172A-0F172A?style=flat-square) | Primary headings, active filter chips, dark CTAs |
| **Off-White Canvas** | `#F8FAFC` | ![#F8FAFC](https://img.shields.io/badge/-%23F8FAFC-F8FAFC?style=flat-square) | Main page background and subtle surface layers |
| **Safety Amber** | `#F59E0B` | ![#F59E0B](https://img.shields.io/badge/-%23F59E0B-F59E0B?style=flat-square) | Primary CTAs, active nav indicator, brand accent |
| **Verified Teal** | `#0F766E` | ![#0F766E](https://img.shields.io/badge/-%230F766E-0F766E?style=flat-square) | Community-confirmed / verified hazard badges |
| **Resolved Green** | `#15803D` | ![#15803D](https://img.shields.io/badge/-%2315803D-15803D?style=flat-square) | Repaired / fixed status badges |
| **High Severity Red** | `#B91C1C` | ![#B91C1C](https://img.shields.io/badge/-%23B91C1C-B91C1C?style=flat-square) | High-severity alerts, open manhole indicators |

---

<a id="system-architecture"></a>

## System Architecture

Track The Crack runs as a zero-build static Multi-Page Application (MPA) backed by Firebase and Cloudinary (detailed in [`ARCHITECTURE.md`](ARCHITECTURE.md)):

```mermaid
flowchart LR
    subgraph Client["Static MPA Frontend (HTML5 / CSS3 / Vanilla JS)"]
        HOME["index.html + index.js"]
        MAP["maps.html + maps.js"]
        REPORT["Report.html + report.js"]
        AUTHUI["signup.html + signup.js"]
        ABOUT["aboutus.html + aboutus.js"]
    end

    subgraph Media["Cloudinary API"]
        CLD["Unsigned Image Upload<br/>/v1_1/.../image/upload"]
    end

    subgraph Firebase["Firebase Backend (track-the-crack)"]
        RTDB[("Realtime Database<br/>/hazardReports/{pushId}")]
        FBAUTH["Firebase Auth<br/>Email & Google"]
        FS[("Cloud Firestore<br/>/users/{uid}")]
    end

    subgraph Tiles["Mapping Layer"]
        OSM["Leaflet + OpenStreetMap Tiles"]
    end

    REPORT -->|"1. Photo FormData"| CLD
    CLD -->|"2. secure_url"| REPORT
    REPORT -->|"3. Push hazard ticket"| RTDB

    RTDB <-->|"Live feed & vote/solve transactions"| HOME
    RTDB -->|"Live marker & feed stream"| MAP
    OSM -->|"Interactive map tiles"| MAP
    OSM -->|"Pin-picker tiles"| REPORT

    AUTHUI -->|"Sign up / Sign in"| FBAUTH
    AUTHUI -->|"Save user profile"| FS
```

### Project Structure

```text
hacksagon2025--trackthecrack-/
├── index.html             # Home feed & civic landing page
├── maps.html              # Split-screen interactive Leaflet hazard map
├── Report.html            # Hazard submission form + pin picker
├── signup.html            # Split-screen Login / Sign Up experience
├── aboutus.html           # Mission, Team Tech Titans, tech stack & FAQ
├── css/
│   ├── style.css          # Global :root tokens, navbar, mobile drawer, footer, shared UI
│   ├── index.css          # Home page hero, KPI metrics, steps & feed cards
│   ├── hazardmap.css      # Split-screen map sidebar, overlays & mobile sheet
│   ├── report.css         # Two-column report form, dropzone & pin map styles
│   ├── signup.css         # Split-screen auth panel & centered card styles
│   └── aboutus.css        # Blueprint hero, team grid & FAQ accordion styles
├── index.js               # Firebase RTDB feed listener, voting & solved transactions
├── maps.js                # Leaflet map initialization & RTDB marker sync
├── report.js              # Cloudinary photo upload & RTDB report submission
├── signup.js              # Firebase Auth & Cloud Firestore user registration
├── aboutus.js             # Navigation drawer toggle binding
├── icons/                 # Brand logo (logo-one.png) & SVG icon assets
├── ARCHITECTURE.md        # Technical architecture & DOM contract reference
├── DESIGN.md              # Design tokens, component specs & responsive breakpoints
└── README.md              # Project overview & documentation
```

---

<a id="quick-start"></a>

## Quick Start

Because the app loads static assets and CDN modules over HTTP, serve the repository root with any static file server rather than opening `.html` files directly via `file://`:

```bash
# 1. Clone the repository
git clone https://github.com/kapilkumar27/hacksagon2025--trackthecrack-.git
cd hacksagon2025--trackthecrack-

# 2. Start a local static server (Python 3)
python -m http.server 8000 --bind 127.0.0.1

# Or using Node.js:
# npx serve . -l 8000
```

Then open **`http://127.0.0.1:8000/index.html`** in your browser.

---

<a id="faq"></a>

## FAQ

<details>
<summary><strong>Can I edit or update a hazard report after submitting it?</strong></summary>

Yes. Signed-in reporters can update report details while a ticket is still in **Pending** or **Verified** status. Once a hazard is confirmed **Resolved / Fixed**, it remains locked in the repair record.

</details>

<details>
<summary><strong>How is hazard location detected and pinned?</strong></summary>

Track The Crack combines the browser's **Geolocation API** with **Leaflet** on OpenStreetMap tiles. You can auto-detect your current coordinates or click and drag the pin directly to the exact street intersection.

</details>

<details>
<summary><strong>Why is login verification supported for reporting and verifying hazards?</strong></summary>

Account authentication helps prevent spam submissions, links reports to verified citizens via Firebase Auth and Firestore, and lets commuters track repair progress reliably.

</details>

---

<a id="team-tech-titans"></a>

## Team Tech Titans

| Member | Role | Focus Area |
| :--- | :--- | :--- |
| **Kapil Kumar Kewat** | Full-Stack & Maps Lead | Interactive map dashboard, spatial clustering, live hazard pin workflows |
| **Madhur Narwariya** | Backend & Cloud Lead | Real-time Firebase synchronization, auth verification, media pipelines |
| **Jahanvi Singh** | UI/UX & Frontend Lead | Accessible triage cards, civic status badges, responsive form flows |
| **Jasmine Singh** | Geospatial & QA Lead | GPS accuracy validation, proximity alerts, cross-device reliability |

- **Repository:** [kapilkumar27/hacksagon2025--trackthecrack-](https://github.com/kapilkumar27/hacksagon2025--trackthecrack-)
- **Support Email:** `TracktheCracksupport@gmail.com`

---

## Acknowledgements & License

- [Firebase](https://firebase.google.com/docs) — Realtime Database, Authentication & Cloud Firestore
- [Leaflet](https://leafletjs.com/) & [OpenStreetMap](https://www.openstreetmap.org/) — Interactive mapping & map tiles
- [Cloudinary](https://cloudinary.com/documentation) — Cloud image upload & CDN delivery
- [Google Fonts (`Plus Jakarta Sans` & `JetBrains Mono`)](https://fonts.google.com/) — Civic typography

Licensed under the [MIT License](https://choosealicense.com/licenses/mit/).
