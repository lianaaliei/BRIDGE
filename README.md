# 🌉 BRIDGE

**World Opportunity Map: free and low-cost scholarships, competitions, olympiads, courses and research programs for students everywhere.**

BRIDGE finds and organizes educational opportunities for school and university students worldwide, so cost and geography stop being the barrier. Explore an interactive world map, search live listings, track deadlines on a calendar and keep your own shortlist. It runs in your browser with no sign-up and no API keys.

[Screens](#-screens) · [Categories](#-categories) · [How data stays fresh](#-how-data-stays-fresh) · [Run it](#-run-it-locally) · [Deploy](#-deploy-for-free)

---

## 📱 Screens

### 🗺 Map
- Interactive world map shaded by the number of live listings per country
- Zoom, pan and pinch; tap any country to load all of its listings and country facts
- A **Worldwide & Online** entry for programs open to students anywhere
- **New today** strip with the latest listings

### 🔎 Explore
Search every listing as you type, with filters for:
- Type and region, or a single country
- Level: high school, undergraduate, masters, PhD or any level
- Your age
- Cost: free, fully funded, partial or low cost
- Status: open now, opening soon or rolling
- Source: verified picks, live listings or both

Sort by newest, oldest, title or best match. Verified picks show first.

### 📅 Calendar
Estimated deadlines for the next 12 months, recalculated from today's date, including when each program opens.

### 🆕 Latest
The newest live listings, with "show more".

### ⭐ My list
Star any opportunity in Explore or on the map to keep it here. Saved on this device.

### ℹ️ About
Categories, application tips and how the data stays fresh.

---

## 🗂 Categories

| Category | What it covers |
|---|---|
| Scholarships | Funding for a degree: tuition, living costs, travel |
| Competitions | Essay, science and innovation contests, often with prizes |
| Olympiads | International science olympiads, reached through national teams |
| Free courses | University-level courses at no cost |
| Research | Summer research and internships at labs and universities |
| Online | Programs you join from home |
| Resources | Free textbooks, papers, books and simulations |

**51 verified picks** are built in, each with its level, cost, what it covers, eligibility, usual opening and deadline months, and a link to the official page. They include Chevening, DAAD, CERN Summer Student, the Research Science Institute, the international science olympiads, MIT OpenCourseWare and CS50.

---

## 🔄 How data stays fresh

- Statuses and the calendar are recalculated from today's date every time the app opens and every hour
- The newest **500 listings** from Opportunities For Youth load live on open, when you return to the app and every hour; the map counts them by country
- Tapping a country loads every listing that mentions it, page by page
- Descriptions and country facts load live when you open an opportunity
- The verified picks are built in and the last live copy is kept, so the app still works offline

> ⚠️ Live listings come from a third party, and statuses are estimated from each program's usual yearly cycle. Always check the official site before applying.

---

## ✨ Features

- **Light and dark theme**, following your system by default
- **Responsive:** side panel on desktop, bottom sheet on phones
- **Private:** no accounts, no tracking, no cookies. Your list stays in local storage.
- **Single file:** the whole app, including the world map and verified data, lives in `index.html`

---

## 🚀 Run it locally

No build step and no dependencies. Double-click `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

---

## 🌐 Deploy for free

The app is fully static, so any static host works.

**GitHub Pages**
1. Create a public repository and upload `index.html`.
2. Go to **Settings → Pages**, choose *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. The site goes live at `https://<username>.github.io/<repo-name>/`.

**Netlify or Cloudflare Pages:** drag and drop the folder, no settings needed.

---

## 🛠 Editing the verified picks

The verified list is a JSON block in `index.html` (`<script type="application/json" id="opp-data">`). Each entry has fields such as `name`, `category`, `country_code`, `level`, `cost`, `covers`, `eligibility`, `open_month`, `deadline_month` and `official_url`.

**Tech stack:** HTML, CSS and vanilla JavaScript · SVG map. No frameworks and no external libraries.

---

## 📚 Data sources

- [Opportunities For Youth](https://opportunitiesforyouth.org): live listings
- [REST Countries](https://restcountries.com): country facts
- [Wikipedia](https://www.wikipedia.org): descriptions (CC BY-SA)
- Verified picks: checked against each program's official site, December 2026
