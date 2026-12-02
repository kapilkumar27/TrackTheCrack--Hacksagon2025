# Architecture — Track the Crack

> **Branch:** `ui-redesign`  
> **Scope:** Baseline architecture documentation captured prior to UI redesign. No source code has been modified.

---

## 1. Overview & Architecture Type

**Track the Crack** (Hacksagon 2025) is a community-powered road hazard reporting web application that lets users view hazard reports, upvote/downvote or mark hazards as solved, submit new reports with photos, explore hazards on an interactive map, and sign up or sign in.

The application is implemented as a **pure static Multi-Page Application (MPA)** using vanilla HTML5, CSS3, and ES6+ JavaScript:

- **No build system or framework:** There is no `package.json`, bundler (Vite/Webpack/Parcel), transpiler, or CSS preprocessor. Every `.html` file loads its stylesheets and scripts directly via standard `<link>` and `<script>` tags.
- **No custom backend server:** All persistence, authentication, and media hosting are handled client-side via Firebase (Realtime Database, Authentication, Cloud Firestore) and Cloudinary's unsigned upload API.
- **Local HTTP serving requirement:** Because the shared sidebar references the logo using a root-relative path (`/icons/logo-one.png`), opening HTML files directly via `file://` will break the logo image and relative assumptions. Serve the repository root over HTTP during development (e.g., `python -m http.server 8000 --bind 127.0.0.1`).

---

## 2. Tech Stack & External Dependencies

| Layer | Technology | Version / Source | Notes |
| --- | --- | --- | --- |
| **Markup / Styling / Logic** | HTML5, CSS3, Vanilla JS | Static files at repo root | Multi-page navigation via standard `<a href="...">` links |
| **Database (Hazards)** | Firebase Realtime Database (`compat` SDK) | `10.11.0` via `gstatic.com` CDN | Used by `index.html`, `Report.html`, and `maps.html` (`firebase-app-compat.js`, `firebase-database-compat.js`) |
| **Auth & User Profiles** | Firebase Authentication & Cloud Firestore (`compat` SDK) | `9.22.2` via `gstatic.com` CDN | Used only by `signup.html` (`firebase-app-compat.js`, `firebase-auth-compat.js`, `firebase-firestore-compat.js`). **SDK version mismatch** vs. `10.11.0` on other pages. |
| **Interactive Mapping** | Leaflet + OpenStreetMap tiles | Unpinned latest via `unpkg.com/leaflet/dist/leaflet.{css,js}` | Tile URL: `https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png` |
| **Image Upload / CDN** | Cloudinary REST Upload API | `POST https://api.cloudinary.com/v1_1/dkmdpddh5/image/upload` | Unsigned upload using `upload_preset: "unsigned_preset"`. `Report.html` also includes `cloudinary-core@2.11.4` (`cloudinary-core-shrinkwrap.min.js`), which is **unused** in `report.js`. |
| **Typography** | Google Fonts (`Nunito`) | Weights `200..1000` (italic & normal) | Imported via `@import` in `style.css` |
| **Iconography** | Inline Material Symbols SVGs | Hardcoded `<svg>` elements in HTML | Standalone `.svg` files exist in `icons/` but are not referenced by any HTML page |

> **Discrepancy with `README.md`:** [README.md](file:///c:/Projects/hacksagon2025--trackthecrack-/README.md) lists Bootstrap and a nested directory structure (`css/`, `js/`, `backend/`, `database/`), none of which exist in the actual repository. All HTML, CSS, and JS files live in the repository root.

---

## 3. Folder & File Structure

### Actual Repository Layout

```text
hacksagon2025--trackthecrack-/
├── ARCHITECTURE.md
├── README.md
├── index.html          # Home feed: hazard list, voting, solved counter, search UI
├── index.css           # Home page & hazard card styles
├── index.js            # Firebase RTDB listener, card rendering, voting/solved transactions, sidebar toggle
├── Report.html         # Hazard submission page (note capital "R")
├── report.css          # Report form & upload box styles
├── report.js           # Cloudinary upload, RTDB push, sidebar toggle
├── maps.html           # Fullscreen Leaflet map view (no sidebar shell)
├── maps.js             # Leaflet map init + RTDB listener for lat/lng markers
├── hazardmap.css       # Orphaned map stylesheet (not linked by maps.html)
├── aboutus.html        # Static "About Us" page + team/contact footer
├── aboutus.css         # About page & footer layout styles
├── aboutus.js          # Sidebar toggle only
├── signup.html         # Sign In / Sign Up forms + inline tab-toggle script
├── signup.css          # Centered auth card styles (overrides body layout)
├── signup.js           # Firebase Auth + Firestore user profile creation + sidebar toggle
├── style.css           # Shared global reset, typography, and fixed sidebar shell
└── icons/
    ├── logo-one.png                                        # Active sidebar logo (/icons/logo-one.png)
    ├── flag_24dp_E3E3E3_FILL0_wght400_GRAD0_opsz24.svg     # Unused static icon
    ├── home_24dp_E3E3E3_FILL0_wght400_GRAD0_opsz24.svg     # Unused static icon
    ├── info_24dp_E3E3E3_FILL0_wght400_GRAD0_opsz24.svg     # Unused static icon
    ├── location_on_24dp_E3E3E3_FILL0_wght400_GRAD0_opsz24.svg # Unused static icon
    ├── menu_24dp_E3E3E3_FILL0_wght400_GRAD0_opsz24.svg     # Unused static icon
    └── person_24dp_E3E3E3_FILL0_wght400_GRAD0_opsz24.svg   # Unused static icon
```

### Page-to-Asset Mapping

| Page | Stylesheets Loaded | External CDN Scripts | Local Scripts | Shell / Sidebar |
| --- | --- | --- | --- | --- |
| [index.html](file:///c:/Projects/hacksagon2025--trackthecrack-/index.html) | `style.css`, `index.css` | Firebase App & Database `10.11.0` | `index.js` | Yes (`<aside class="sidebar">` + `<main>`) |
| [Report.html](file:///c:/Projects/hacksagon2025--trackthecrack-/Report.html) | `style.css`, `report.css` | Firebase App & Database `10.11.0`, `cloudinary-core@2.11.4` (unused) | `report.js` | Yes (`<aside class="sidebar">` + `<main>`) |
| [maps.html](file:///c:/Projects/hacksagon2025--trackthecrack-/maps.html) | Leaflet CSS, inline `<style>` (`#map`) | Firebase App & Database `10.11.0`, Leaflet JS | `maps.js` | **No** (standalone `<div id="map">`, omits `style.css` & `hazardmap.css`) |
| [aboutus.html](file:///c:/Projects/hacksagon2025--trackthecrack-/aboutus.html) | `style.css`, `aboutus.css` | None | `aboutus.js` | Yes (`<aside class="sidebar">` + `<main>` + `<footer>`) |
| [signup.html](file:///c:/Projects/hacksagon2025--trackthecrack-/signup.html) | `style.css`, `signup.css` | Firebase App, Auth, Firestore `9.22.2` | Inline `<script>` + `signup.js` | Partial (`<aside class="sidebar">` + `<div class="container">`, no `<main>`) |

> **Routing Note:** [Report.html](file:///c:/Projects/hacksagon2025--trackthecrack-/Report.html) uses an uppercase `R` on disk and in all `<a href="Report.html">` links. On case-sensitive Linux/CDN static hosts (GitHub Pages, Netlify, etc.), `report.html` will 404 unless matched or normalized.

---

## 4. Global Styles, Design System & Layout Shell

### Typography & Global Reset

- [style.css](file:///c:/Projects/hacksagon2025--trackthecrack-/style.css#L2-L9) imports `"Nunito"` from Google Fonts and applies `* { margin: 0; padding: 0; box-sizing: border-box; font-family: "Nunito", Verdana, Geneva, Tahoma, sans-serif; }`.
- [signup.css](file:///c:/Projects/hacksagon2025--trackthecrack-/signup.css#L1-L6) overrides the global reset with `* { font-family: "Segoe UI", sans-serif; }`.
- No CSS custom properties (`--var`) are defined anywhere; all colors, radii, spacing, and shadows are hardcoded literals.

### Color Palette

| Role | Color Value | Used In |
| --- | --- | --- |
| **Page Background (Canvas)** | `#d4c9be` | `style.css` (`body`), `signup.css` (`body`) |
| **Body Text** | `#030303` / `#222` / `#333` / `#555` | `style.css`, `index.css`, `aboutus.css`, `signup.css` |
| **Sidebar Surface** | `#123458` | `style.css` (`.sidebar`) |
| **Sidebar Text & Icons** | `#f1efec` / `#eaefef` / `#e3e3e3` | `style.css`, inline SVG `fill="#e3e3e3"` |
| **Sidebar Hover Surface / Text** | `#eaefef` bg / `#242530` text & SVG fill | `style.css` |
| **Card / Form Surface** | `#f1efec` / `#f9f8f6` / `#f9f9f9` | `report.css`, `aboutus.css`, `signup.css`, `index.css` |
| **Vote Rail Background** | `#f4f4f4` | `index.css` (`.vote-section`) |
| **Primary CTA / Danger Red** | `#ec0e0efe` (hover `#f92828da`) | `index.css` (`button`), `report.css` (`form button`) |
| **Solved Action Cyan** | `rgb(0, 179, 255)` (hover `rgb(0, 187, 255)`) | `index.css` (`.solved-btn`) |
| **Auth Primary Blue** | `#4A90E2` (hover `#357ABD`) | `signup.css` (`.form-toggle button.active`, `.form button`) |
| **Upload Accent Navy** | `#002955e8` (hover `#0056b3`) | `report.css` (`.upload-label`, `.upload-wrapper:hover`) |

### Layout Shell & Page Containers

1. **Sidebar (`style.css`)**:
   - Fixed left rail (`position: fixed; top: 0; left: 0; height: 100%; width: 240px;`).
   - Collapses to `width: 80px;` when `.collapsed` is toggled on `#sidebar`, hiding `span` labels and shrinking `.sidebar-header img` from `137px` to `40px`.
   - **Coupling gap:** `main` hardcodes `margin-left: 240px; padding: 30px;`, and `aboutus.css` hardcodes `footer { padding-left: 260px; }`. Neither responds to `.sidebar.collapsed`, leaving a gap when collapsed.
2. **Home (`index.css`)**:
   - Single-column CSS Grid (`#reports-container { display: grid; grid-template-columns: 1fr; gap: 28px; padding: 28px; }`).
   - `.report-card` uses horizontal flexbox: `.vote-section` (left) → `.solved-section` → `.report-content` (`flex: 1`) → `.report-image` (`250px × 160px`, `object-fit: cover`).
3. **Report (`report.css`)**:
   - `.container` (`background: #f1efec; padding: 30px; border-radius: 12px`) wrapping `.report-form` (`max-width: 1000px`).
4. **About Us (`aboutus.css`)**:
   - Overrides `main { padding: 2rem; min-height: 100vh; }` and adds a flex `<footer>` with `.contact` and `.Collaborators` columns.
5. **Sign Up / Sign In (`signup.css`)**:
   - Overrides `body` to `display: flex; align-items: center; justify-content: center; height: 100vh;` and omits `<main>`, placing `.container` (`width: 350px`) directly inside `<body>` alongside the fixed `.sidebar`, which can overlap the card on narrower viewports.
6. **Maps (`maps.html` + `hazardmap.css`)**:
   - `maps.html` sets `#map { height: 90vh; width: 100vw; }` inline and omits the sidebar shell altogether. `hazardmap.css` (`height: 500px; width: 100%;`) is unreferenced.

### Responsive Behavior

- Only [index.css](file:///c:/Projects/hacksagon2025--trackthecrack-/index.css#L176-L200) defines a media query (`@media (max-width: 700px)`), stacking `.report-card` vertically, making `.vote-section` horizontal, and setting `.report-image` width to `100%`.
- The fixed `240px` sidebar and `main { margin-left: 240px; }` have **no mobile breakpoint or drawer pattern** on any page.

### Known CSS Defects

- [style.css](file:///c:/Projects/hacksagon2025--trackthecrack-/style.css#L40-L43): Selector typo `.sider-header` (HTML uses `.sidebar-header`).
- [style.css](file:///c:/Projects/hacksagon2025--trackthecrack-/style.css#L72): Line `transition: fill 0.2s;` contains non-breaking space characters (`\u00A0`), making the CSS property invalid in browsers.
- `style.css` / HTML: `<li class="active">` is hardcoded on the "Home" item across all four sidebar-enabled HTML files (`index.html`, `Report.html`, `aboutus.html`, `signup.html`), and `.active` has no visual rule in `style.css`.
- [index.css](file:///c:/Projects/hacksagon2025--trackthecrack-/index.css#L24-L36): Bare `button` rule applies red styling globally, relying on `.vote-btn` and `.solved-btn` appearing later in the cascade to override it.
- [index.css](file:///c:/Projects/hacksagon2025--trackthecrack-/index.css#L151-L162): Defines `.report-description` hover-reveal rules, but `index.js` renders `<p><strong>Description:</strong> ...</p>` without that class.
- [report.css](file:///c:/Projects/hacksagon2025--trackthecrack-/report.css#L8): Invalid color syntax `box-shadow: 0 4px 14px rgb(0,0,0/0.1);` (missing spaces around `/`).
- [report.css](file:///c:/Projects/hacksagon2025--trackthecrack-/report.css#L52-L55): `.upload-wrapper` declares `border: 2px #ccc;` (missing `border-style`, so no border renders) and `transform: all 0.3s ease;` (should be `transition`).
- [report.css](file:///c:/Projects/hacksagon2025--trackthecrack-/report.css#L45-L47): `#photo { display: none; }` hides the native file input, while [Report.html](file:///c:/Projects/hacksagon2025--trackthecrack-/Report.html#L83) does not apply the `.upload-label` class to `<label for="photo">`.

---

## 5. State, Data Flows & API-to-UI Component Connections

### System Architecture & Data Flow

```mermaid
flowchart LR
    subgraph Browser["Client Browser (Static MPA)"]
        INDEX["index.html + index.js"]
        REPORT["Report.html + report.js"]
        MAPS["maps.html + maps.js"]
        SIGNUP["signup.html + signup.js"]
        ABOUT["aboutus.html + aboutus.js"]
    end

    subgraph Cloudinary["Cloudinary API"]
        CLD["POST /v1_1/dkmdpddh5/image/upload<br/>(unsigned_preset)"]
    end

    subgraph Firebase["Firebase Project: track-the-crack"]
        RTDB[("Realtime Database<br/>/hazardReports/{pushId}")]
        AUTH["Firebase Auth<br/>(Email / Password)"]
        FS[("Cloud Firestore<br/>/users/{uid}")]
    end

    subgraph OSM["OpenStreetMap"]
        TILES["Tile Server<br/>tile.openstreetmap.org"]
    end

    REPORT -->|"1. FormData (photoFile)"| CLD
    CLD -->|"2. secure_url"| REPORT
    REPORT -->|"3. push().set(report)"| RTDB

    RTDB <-->|"on('value') stream &<br/>transaction(upvotes/downvotes/solved)"| INDEX
    RTDB -->|"on('value') stream<br/>(reads latitude & longitude)"| MAPS
    TILES -->|"Raster map tiles"| MAPS

    SIGNUP -->|"createUserWithEmailAndPassword /<br/>signInWithEmailAndPassword"| AUTH
    SIGNUP -->|"doc(uid).set(userProfile)"| FS
```

### State Management Pattern

There is **no centralized state container** (no Redux, Context, URL state, or `localStorage`/`sessionStorage` store):

1. **Firebase Config Duplication:** The identical `firebaseConfig` object (`projectId: "track-the-crack"`) is duplicated in `index.js`, `report.js`, `maps.js`, and `signup.js`, and each page calls `firebase.initializeApp(firebaseConfig)` independently on page load.
2. **Server-Driven Feed & Map State:** `index.js` and `maps.js` subscribe to `database.ref('hazardReports').on('value', ...)` and re-render the entire `#reports-container` DOM tree or clear/recreate all `window.hazardMarkers` on every remote change.
3. **Ephemeral UI State:**
   - Sidebar collapse state is stored purely as the `.collapsed` class on `#sidebar` and resets on every page navigation.
   - Sign In / Sign Up tab visibility is managed by toggling `.active-form` and `.active` classes in an inline `<script>` inside `signup.html`.
4. **Disconnected Auth State:** `signup.js` authenticates via `firebase.auth()` and redirects to `index.html` on login, but **no other page** imports `firebase-auth` or reads `auth.currentUser` / `onAuthStateChanged`.

### Backend Services & Data Schemas

#### 1. Firebase Realtime Database (`hazardReports/{pushId}`)

Written by `report.js`, updated by `index.js`, and read by `index.js` and `maps.js`:

```json
{
  "location": "String (free-text from #location input)",
  "hazardType": "String (e.g. 'potholes', 'manholes', 'damaged roads', 'construction', 'speed bumps', 'dugup roads', 'other')",
  "description": "String",
  "imageUrl": "String | null (Cloudinary secure_url)",
  "upvotes": "Number (initialized to 0)",
  "downvotes": "Number (initialized to 0)",
  "solved": "Number (incremented by index.js; if > 5, transaction returns null and deletes the record)",
  "latitude": "Number (optional — expected by maps.js, not written by report.js)",
  "longitude": "Number (optional — expected by maps.js, not written by report.js)"
}
```

- **Sorting (`index.js`):** Reports are sorted client-side in descending order of net votes: `(upvotes || 0) - (downvotes || 0)`.
- **Transactions (`index.js`):**
  - `voteHazard(hazardId, voteValue)`: Atomically increments `upvotes` (`+1`) or `downvotes` (`-1`). UI disables both buttons for `1000ms` after click.
  - `markSolved(hazardId)`: Atomically increments `solved`. When `hazard.solved > 5`, the transaction returns `null`, removing the node from RTDB.

#### 2. Cloudinary Upload API (`report.js`)

- **Endpoint:** `POST https://api.cloudinary.com/v1_1/dkmdpddh5/image/upload`
- **Payload:** `FormData` with `file` (`#photo` file) and `upload_preset: "unsigned_preset"`.
- **Flow:** Submitting `.report-form` blocks if `#photo.files[0]` is missing, uploads to Cloudinary first, and then invokes `submitReport(location, hazard, description, result.secure_url)`. If the Cloudinary `fetch` rejects, `report.js` alerts the user and still submits the report to RTDB with `imageUrl: null`.

#### 3. Firebase Auth & Cloud Firestore (`signup.js`)

- **Sign Up (`#signup-form`):**
  1. `firebase.auth().createUserWithEmailAndPassword(email, password)`
  2. `user.updateProfile({ displayName: name })`
  3. Writes `users/{user.uid}` in Firestore: `{ name, email: user.email, createdAt: firebase.firestore.FieldValue.serverTimestamp() }`
- **Sign In (`#signin-form`):**
  1. `auth.signInWithEmailAndPassword(email, password)`
  2. Alerts `"Sign in successful!"` and redirects via `window.location.href = "index.html"`.

### Page-by-Page DOM Binding Contract

When redesigning HTML/CSS, preserve or intentionally refactor these exact selectors queried by the JavaScript files:

| File | Required DOM Selectors | Purpose |
| --- | --- | --- |
| `index.js` | `#sidebar`, `#toggle-btn` | Toggles `.collapsed` on `#sidebar` |
| `index.js` | `#reports-container` | Emptied (`innerHTML = ''`) and populated on every RTDB `value` snapshot |
| `index.js` (generated) | `.report-card`, `.vote-section`, `.vote-btn`, `.upvote-btn`, `.downvote-btn`, `.vote-count`, `.upvote-count`, `.downvote-count`, `.solved-section`, `.solved-btn`, `.solved-count`, `.report-content`, `.report-image` | Styled by `index.css` and wired to `voteHazard()` / `markSolved()` |
| `report.js` | `#sidebar`, `#toggle-btn` | Toggles `.collapsed` on `#sidebar` |
| `report.js` | `.report-form`, `#location`, `#hazard`, `#description`, `#photo` | Reads values on `submit`, uploads photo, pushes to RTDB, resets form (`#file-name` exists in HTML but has no listener) |
| `maps.js` | `#map` | Mount target for `L.map('map').setView([26.2183, 78.1828], 13)` (Gwalior coordinates) |
| `aboutus.js` | `#sidebar`, `#toggle-btn` | Toggles `.collapsed` on `#sidebar` |
| `signup.html` (inline) & `signup.js` | `#sidebar`, `#toggle-btn`, `#signin-toggle`, `#signup-toggle`, `#signin-form`, `#signup-form`, `#signup-name`, `#signup-email`, `#signup-password`, `#signin-email`, `#signin-password` | Tab switching (`.active-form`, `.active`), Firebase Auth + Firestore profile write, and sidebar toggle |

---

## 6. Known Functional Bugs & Architectural Gaps (Pre-Redesign Checklist)

1. **Broken Vote & Solved Buttons (`index.js:164`):** `displayReports()` attaches `.onclick` handlers to `upvoteBtn`, `downvoteBtn`, and `solvedBtn`, then executes `reportCard.innerHTML += '<hr>'` right before appending `reportCard`. Reassigning `innerHTML` re-serializes and re-parses the card's DOM subtree, **destroying all `.onclick` event listeners** on every card.
2. **Non-Functional Search Input (`index.html:59`):** `<input type="search" class="search-input" placeholder="Search hazards...">` has no `id`, `name`, or JavaScript event listener—typing into it does nothing.
3. **Report-to-Map Coordinate Disconnect (`report.js` vs `maps.js`):** `maps.js` only creates Leaflet markers when `report.latitude && report.longitude` are truthy, but `Report.html` and `report.js` only collect a free-text `#location` string and never capture or geocode coordinates. Newly submitted reports will never appear on the map.
4. **Broken File Upload UX (`Report.html:83-85`, `report.css:45-47`):** `#photo` is hidden with `display: none`, `<label for="photo">` lacks the `.upload-label` styling class, and `#file-name` has no `change` listener to show the selected filename. Additionally, `<option>Select...</option>` in `#hazard` has no `value=""` or `required` validation.
5. **Sign-In Tab Toggle Bug (`signup.html:80-85`):** Inside `#signin-toggle`'s click listener, `signupBtn.classList.add('active')` and `signinBtn.classList.remove('active')` are reversed, leaving the wrong tab button highlighted when switching back to Sign In.
6. **XSS Risk in Dynamic Rendering (`index.js:148-152`, `maps.js:37-41`):** User-supplied `hazardType`, `location`, and `description` are interpolated directly into `innerHTML` and Leaflet `bindPopup(...)` HTML strings without escaping.
7. **No Auth Enforcement or Vote Deduplication:** Any anonymous visitor can submit reports, repeatedly vote after the 1-second button cooldown, or delete any report by clicking `✔ Is it solved?` six times (`solved > 5`).
8. **Duplicated Chrome & Config:** The sidebar HTML and toggle listener are copy-pasted across 4 pages, and `firebaseConfig` is copy-pasted across 4 JS files.
