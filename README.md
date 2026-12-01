# DineSafe — Street Food Hygiene Rating System

A single-file web application (HTML + CSS + JavaScript only — no framework, no backend, no build step) that helps people in Karachi check the hygiene of street food stalls **before** they eat there.

Course project — **Software Engineering**, Salim Habib University
**Course Instructor:** Sir Umer Mehmood
**Team:** Hamna Imran (F25CSC040) · Arham Faraz (F25CSC042) · Sheheryar Ahmed Khan (F25CSC043)

---

## 1. System Requirements

| Requirement | Minimum |
|---|---|
| Operating system | Windows, macOS, Linux, or Android (any modern OS) |
| Web browser | Google Chrome, Microsoft Edge, Mozilla Firefox, or Safari (latest version recommended) |
| JavaScript | Must be **enabled** in the browser (it is enabled by default) |
| Internet connection | **Not required** after the file is downloaded — the app runs fully offline |
| Installation | **None** — there is nothing to install |
| Server / database | **None** — data is stored in the browser's localStorage |

---

## 2. Setup Instructions

The project consists of one file: **`DineSafe-Enhanced.html`** (the file `index.html` in the same folder is an identical copy). Choose any one of the three methods below.

### Method A — Direct open (simplest, recommended for the demo)

1. Download / copy the project folder to your computer.
2. Open the folder and **double-click `DineSafe-Enhanced.html`**.
3. The application opens in your default web browser, ready to use.

### Method B — VS Code Live Server (recommended while developing)

1. Open the project folder in **Visual Studio Code**.
2. Install the **Live Server** extension (by Ritwick Dey) from the Extensions panel, if not already installed.
3. Right-click `DineSafe-Enhanced.html` → **Open with Live Server**.
4. The app opens at `http://127.0.0.1:5500/` and reloads automatically whenever the file is saved.

### Method C — Local HTTP server (command line)

Open a terminal **inside the project folder** and run any one of these:

```bash
# Python 3 (Windows / macOS / Linux)
python -m http.server 8000

# Node.js (if installed)
npx serve .
```

Then open **http://localhost:8000/DineSafe-Enhanced.html** in your browser.

> **Note:** Methods B and C are optional. The app works identically when opened directly as a file (Method A).

---

## 3. Execution Instructions

### 3.1 First run

1. On the first open, the app automatically loads its **demo data**: 12 approved food stalls (plus 1 pending), sample community reviews, and 6 concern reports.
2. You land on the **Home** page. No sign-in is needed to browse, search, view stall profiles, or compare stalls.

### 3.2 Demo accounts

Sign in from the **Sign in** button (top right). In the sign-in box you can also click a demo account to fill it automatically.

| Role | Email | Password |
|---|---|---|
| Administrator | `admin@dinesafe.demo` | `Admin@123` |
| Customer | `hamna@dinesafe.demo` | `hamna@1234` |
| Customer | `arham@dinesafe.demo` | `arham@1234` |
| Vendor | `sheheryar@dinesafe.demo` | `Vendor@123` |

You can also create your own account from **Sign up** in the same box (choose role: Customer or Vendor).

### 3.3 What to do in each role

**As a Guest / Customer**

1. **Home** — search stalls by name, area, or food (keyboard shortcut: press `/` or `Ctrl + K`), and see live insights computed from the actual data.
2. **Explore** — filter by food category, Karachi area, and minimum rating; switch between list view and the map view.
3. **Stall profile** — check the two ratings, shown separately and **never blended**:
   - *Officially verified* (solid tag) — appears only after an administrator verifies inspection evidence (source, date, and reference are shown).
   - *Community rated* (dashed tag) — average of published customer assessments on 5 criteria (preparation area, food covering, waste disposal, utensil cleanliness, personal hygiene). A score appears only after **at least 3 assessments**.
4. **Write a review** (sign-in required) — rate all 5 criteria from 1–5 and add text. Reviews containing links or flagged words are held for moderation instead of being published.
5. **Compare** — on the Compare page, pick any 2 or 3 stalls from the dropdowns (or tick **Compare** on stall cards in Explore) to see a side-by-side table and radar chart.
6. **Report a concern** (sign-in required) — choose the stall, concern type(s), description, date, and an optional photo (JPG/PNG/WebP, up to 6 MB). You receive a reference number (e.g. `RPT-1047`). Reports are labelled *unverified* and **never change a stall's score**.
7. **My Activity** — see your reviews, your reports with their current status (Pending / Under review / Forwarded / Closed), and your stalls.

**As a Vendor**

1. Sign in with a vendor account (or sign up as Vendor).
2. **Register your stall** — stall name, area, address, food category, description, photos, and the hygiene practices you follow.
3. The stall stays **hidden (Pending)** until an administrator approves it; its status is visible in **My Activity**.

**As an Administrator**

1. Sign in with the admin account — the **Admin** area appears.
2. **Overview** — dashboard counts (stalls, reports, reviews, users).
3. **Report queue** — open concern reports, change their status (Under review / Forwarded / Closed), and add a note; the reporter sees the update in My Activity.
4. **Stalls** — approve or suspend vendor-registered stalls.
5. **Moderation** — publish, hide, or remove reviews that were held (links / flagged words).
6. **Verification** — record an official inspection (evidence reference and reviewer confirmation are mandatory) and verify hygiene practices.
7. **Activity log** — every administrative action, recorded with time and actor.

### 3.4 Resetting the demo data

All data is stored in the browser's localStorage under the key **`DineSafe.v2`**, so your reviews, reports, and registrations survive a page refresh. To restore the original demo data, click **Reset demo** in the footer (this clears the saved data and re-loads the original 12 stalls, sample reviews, and 6 reports).

### 3.5 Suggested 2-minute demo script (presentation / viva)

1. **Home** — search "chaat"; point out the live insights.
2. **Explore** — filter by Clifton, open the map view.
3. **Stall profile** — open *Noor Bun Kabab Stall*; show the solid *Officially verified* tag vs the dashed *Community rated* tag and the "Why this rating" panel.
4. **Compare** — select *Noor Bun Kabab Stall* and *Halwa Puri Subah Stall* in the dropdowns; show the table and radar chart.
5. **Report** — sign in as the customer and file a concern; note the reference number and *unverified* label.
6. **Admin** — sign in as admin, open the report queue, update the report's status, then open Verification (evidence reference is mandatory).
7. **Requirements page** — show the coverage of all 14 functional requirements with the "Try it" buttons.

---

## 4. Troubleshooting

| Problem | Solution |
|---|---|
| Page looks blank or buttons do not respond | Make sure JavaScript is enabled in the browser, and use a current version of Chrome / Edge / Firefox / Safari. |
| My reviews / reports disappeared | Data is per-browser and per-device (localStorage). Use the same browser you used before; clearing browser site data deletes the app's data. |
| I want the original demo data back | Click **Reset demo** in the footer. |
| Sign-in does not work | Use the exact demo credentials from §3.2 (passwords are case-sensitive), or create a new account from **Sign up**. |
| Photo upload is rejected | Only JPG, PNG, or WebP images up to **6 MB** are accepted; the file is verified by its signature and re-encoded before saving. |
| Opened the file but fonts look different | The app tries to load Google Fonts when online; offline it falls back to system fonts — all features still work. |

---

