# EdgeRush Online Gaming Website – Implementation Instructions

> **Project:** Fenrir | **Category:** Web Development | **Budget:** $50–$100

---

## 1. Overview

EdgeRush is a single-player casual arcade game by Forge & Frame Studios. A ball rolls automatically along a narrow isometric tile path; the player taps or clicks to switch between two diagonal directions. Diamonds score points and trigger progressive visual and speed milestones every 50 diamonds. The game runs on Android and Windows PC.

This website is the public marketing and community hub for EdgeRush. It must communicate the game's identity, provide downloads, display a live leaderboard, and offer support for players.

**Target audience:** Casual gamers aged 13+, indie game followers, journalists.

---

## 2. Scope of Work

### In Scope

- Six-page responsive website (Home, About, Download, Leaderboard, How to Play, Contact)
- Dark-themed UI using the EdgeRush colour palette
- Leaderboard with real-time data fetch from a REST API
- Contact/bug-report form with client-side validation
- Deployment to a free hosting platform (Vercel, Netlify, or GitHub Pages)

### Out of Scope

- User authentication or account system
- In-browser playable game (WebGL build)
- Payment or in-app purchase integration
- Admin dashboard
- Multi-language support
- Automated testing suite

---

## 3. Tech Stack Required

| Layer | Technology |
|---|---|
| Frontend Framework | HTML5 + CSS3 + Vanilla JS **or** React 18 |
| Styling | Tailwind CSS or custom CSS (no Bootstrap) |
| Leaderboard API | Node.js + Express (JSON file store) |
| Font | Google Fonts (e.g. Exo 2 for headings, Inter for body) |
| Icons | Lucide Icons or SVG |
| Hosting | Vercel (API + frontend) or Netlify (frontend) + Railway (API) |
| Version Control | Git + GitHub (public repository) |
| Package Manager | npm |

---

## 4. Folder Structure

```
edgerush-website/
├── public/
│   ├── assets/
│   │   ├── images/          # Screenshots, hero banner, phase colour swatches
│   │   ├── icons/           # Platform badges (Android, Windows), favicon
│   │   └── videos/          # Gameplay trailer (MP4 or link)
│   └── downloads/           # Placeholder links to APK and ZIP
├── src/
│   ├── components/          # Reusable UI components (Navbar, Footer, Button)
│   ├── pages/
│   │   ├── Home.jsx (or home.html)
│   │   ├── About.jsx
│   │   ├── Download.jsx
│   │   ├── Leaderboard.jsx
│   │   ├── HowToPlay.jsx
│   │   └── Contact.jsx
│   ├── styles/              # Global CSS / Tailwind config
│   └── utils/               # API fetch helpers, form validators
├── api/
│   ├── server.js            # Express server
│   ├── routes/
│   │   └── leaderboard.js   # GET /api/leaderboard, POST /api/score
│   └── data/
│       └── scores.json      # Persistent score store
├── README.md
└── package.json
```

---

## 5. Deliverables

| ID | Deliverable | Type |
|---|---|---|
| D-W01 | Home / Landing Page | Frontend |
| D-W02 | About the Game Page | Frontend |
| D-W03 | Download Page with APK + ZIP links | Frontend |
| D-W04 | Leaderboard Page (Top 50, auto-refresh 30s) | Frontend + API |
| D-W05 | How to Play Page with animation | Frontend |
| D-W06 | Contact / Bug Report Page with form validation | Frontend |
| D-W07 | Leaderboard REST API (GET + POST /api/leaderboard) | Backend |
| D-W08 | Responsive layout (desktop, tablet, mobile) | Frontend |
| D-W09 | README with local setup + deployment instructions | Documentation |
| D-W10 | Live deployment URL | Production |

---

## 6. File Formats

| Artefact | Format |
|---|---|
| Source code archive | `.zip` |
| Documentation | `.md` |
| Screenshots / reference images | `.png` |
| Game downloads (linked) | `.apk` and `.zip` |
| API data store | `.json` |

---

## 7. Explicit Ask

### 7.1 Home Page

- Hero section must include: game title **EdgeRush**, tagline (suggested: *"One Path. Infinite Skill."*), and two CTA buttons — **Download Now** (anchors to Download page) and **Watch Trailer** (opens modal or scrolls to embedded video).
- Below the hero: four feature cards covering (1) direction-switching mechanic, (2) diamond scoring, (3) milestone colour phases, (4) speed ramp.
- Milestone colour showcase: four coloured tiles displayed in a row, each labelled with diamond range and hex code:
  - Phase 1 Blue `#378ADD` (0–49)
  - Phase 2 Purple `#7F77DD` (50–99)
  - Phase 3 Amber `#BA7517` (100–149)
  - Phase 4 Coral `#D85A30` (150–199)

### 7.2 Download Page

- Two large download buttons styled distinctly for Android and Windows.
- Android requirements: Android 8.0+ (API 26), ARMv7 / ARM64.
- Windows requirements: Windows 10/11 64-bit, 1080×1920 px windowed.
- File names must display: `EdgeRush_v1.0.apk` and `EdgeRush_Windows_v1.0.zip`.

### 7.3 Leaderboard Page

- Fetch scores from `GET /api/leaderboard?limit=50`.
- Table columns: **Rank**, **Player**, **Score**, **Date**.
- Top entry shows a **"Best Score"** badge styled in Coral `#D85A30`.
- Auto-refresh every 30 seconds using `setInterval`.
- Loading and error states must be handled gracefully (spinner + error message).

### 7.4 Leaderboard API

```
GET  /api/leaderboard?limit=50   → 200 JSON array sorted by score DESC
POST /api/score                  → body { player, score } → 201 created entry
```

- Validate: `player` (string, 1–20 chars), `score` (positive integer).
- Return `400` with descriptive error on invalid input.
- Data persists to `api/data/scores.json` between server restarts.

### 7.5 Contact Form

- Fields: **Name** (required), **Email** (required, validated format), **Platform** (dropdown: Android / Windows / Other), **Description** (required, min 20 chars), **Submit** button.
- On submit: show inline success message; do not reload page.
- No backend required — `mailto:` action or `console.log` is acceptable at this budget tier.

### 7.6 Design Constraints

- Background: `#0D0D0D` or `#111111` (near-black).
- Primary accent: Phase 1 Blue `#378ADD`.
- Danger / highlight accent: Coral `#D85A30`.
- All body text must pass WCAG AA contrast ratio (4.5:1) against the dark background.
- Navigation must be sticky and collapse to a hamburger on screens below 768px.
- Smooth scroll behaviour enabled globally (`scroll-behavior: smooth`).

### 7.7 Acceptance Criteria

- All six pages render without console errors.
- Leaderboard fetches and displays data within 3 seconds on a standard connection.
- Contact form rejects empty required fields with visible error messages.
- Download buttons do not 404 (use placeholder `#` links if files are not hosted).
- Website is accessible via a public URL.
- Lighthouse Performance score ≥ 70 on desktop.
- No placeholder "Lorem ipsum" text in the final submission.

### 7.8 Performance Expectations

- Page load time under 3 seconds on a 4G mobile connection.
- Images must be compressed (WebP preferred, PNG acceptable, max 200 KB each).
- Leaderboard poll must not fire if the page/tab is not visible (`document.visibilityState`).

### 7.9 Platform Requirements

- Tested in Chrome (latest), Firefox (latest), and Safari (latest).
- Mobile layout tested at 375px viewport width.
- API must run on Node.js 18 LTS or above.
