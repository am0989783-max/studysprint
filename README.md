# StudySprint — Offline 1st PUC & JEE Study Tracker

StudySprint is a single-file, mobile-first study tracker built for students preparing for board exams and competitive entrance tests (pre-configured with 1st PUC & JEE tracks across Physics, Chemistry, Mathematics, and Computer Science). It runs offline and in incognito/private browser windows using pure HTML5, CSS3, and vanilla JavaScript with `localStorage` persistence—zero logins, backends, or external dependencies required[span_1](start_span)[span_1](end_span).

## Live Demo & Walkthrough
- **Live App (GitHub Pages):** `https://<your-github-username>.github.io/studysprint/`
- **Demo Video (2–3 mins):** `<paste-your-unlisted-youtube-or-google-drive-link>`

---

## Core Features (F1–F6)

1. **Session Logging & Strict Input Validation (F1):**
   - Log study sprints with **Subject** (`Physics`, `Chemistry`, `Mathematics`, `Computer Science`), **Chapter/Topic**, **Duration (minutes)** with quick-select presets (`30m`–`120m`), **Study Date**, **Confidence Rating (`1–5`)**, and optional **Revision Notes**[span_2](start_span)[span_2](end_span).
   - Inline validation blocks empty subjects/topics, zero or negative durations, and future dates with field-level error messages[span_3](start_span)[span_3](end_span).
2. **Offline Persistence & Pre-Loaded Sample Data (F2):**
   - Saves all entries newest-first in `localStorage` (`studysprint_data_v1`) with an automatic in-memory fallback if browser storage is restricted in private mode[span_4](start_span)[span_4](end_span).
   - Seeds 6 realistic 1st PUC/JEE sample sessions on first launch and provides a **Reset Demo Data** control to restore the default dataset anytime[span_5](start_span)[span_5](end_span).
3. **Live Edit & Delete (F3):**
   - Edit any existing session or delete entries via an inline confirmation prompt, immediately recalculating KPI cards, progress rings, charts, and smart alerts[span_6](start_span)[span_6](end_span).
4. **Multi-Criteria Filtering & Search (F4):**
   - Filter logged sessions by **Subject tab** (`All`, `Physics`, `Chemistry`, `Mathematics`, `Computer Science`), live **keyword search** across topics and notes, and a validated **From Date / To Date** range picker[span_7](start_span)[span_7](end_span).
5. **Goal Tracking & Interactive Visual Dashboard (F5):**
   - Customizable **Daily Target (minutes)** and **Weekly Target (hours)** with animated SVG progress rings[span_8](start_span)[span_8](end_span).
   - Interactive **7-Day Study Volume Bar Chart** (with daily goal benchmark line) and **Subject Distribution Donut Chart** built in native SVG[span_9](start_span)[span_9](end_span).
   - Explicit **Weakest Subject** KPI highlighting the subject with the lowest average confidence rating alongside a one-click **Revise** shortcut[span_10](start_span)[span_10](end_span).
6. **Smart Alerts & Offline AI Study Coach (F6):**
   - Automatically triggers **3-day inactivity alerts** (*"You haven't studied [Subject] for X days. Time to revise it!"*) that clear as soon as a new session is logged, plus live **weekly hours shortfall** and **daily pace** alerts[span_11](start_span)[span_11](end_span).
   - Includes a 4-strategy offline **AI Study Coach** card with one-click sprint pre-fill[span_12](start_span)[span_12](end_span).

---

## Bonus Features
- **Pomodoro Focus Timer:** Built-in `25m Pomodoro`, `45m Deep Work`, and `15m Quick Recall` countdown timer with an SVG progress ring, Web Audio completion chime, and one-click session auto-logging[span_13](start_span)[span_13](end_span).
- **Target Exam Countdown:** Editable countdown banner on the Overview screen showing live days remaining until your next exam[span_14](start_span)[span_14](end_span).
- **Themes & Offline JSON Backup:** Light/Dark mode toggle, 3 selectable accent themes (`Cobalt Academic`, `Emerald Focus`, `Midnight Slate`), and validated `.json` export/import backup[span_15](start_span)[span_15](end_span).

---

## Screenshots
- `screenshots/mobile-overview.png` — Mobile Overview showing the Exam Countdown, Focus Timer, Goal Rings, and Smart Alerts
- `screenshots/desktop-analytics.png` — Desktop Analytics showing the 7-Day Volume Bar Chart, Subject Donut, and Readiness Matrix

---

## How to Run Locally
No installation, build step, or API key is required:
1. Clone or download this repository.
2. Open `index.html` directly in any modern browser (Chrome, Edge, Safari, Firefox)—including offline or incognito mode[span_16](start_span)[span_16](end_span).

---

## Tools & Technologies Used
- **Planning & Prompt Architecture:** Google Gemini
- **Code Generation & Iterative Prototyping:** Google AI Studio (Gemini 4 Neon)
- **Tech Stack:** Single-file HTML5, CSS3 (Custom Properties, Grid/Flexbox), Vanilla ES6 JavaScript, Native Inline SVG Charts, Web Storage API (`localStorage`), Web Audio API[span_17](start_span)[span_17](end_span)
