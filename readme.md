# 🏥 Health Intelligence — Animated Healthcare Analytics Dashboard

An interactive, single-page healthcare analytics web app inspired by modern BI storytelling and custom 60fps web visualizations. Built for **Egypt's Universal Health Insurance (UHI) Phase 1** governorates (**Port Said, Ismailia, Suez, South Sinai, Luxor, and Aswan**) with zero external backend dependencies.

> **Live Demo:** `https://mohdkhallaf.github.io/health-intelligence/`  
> *(Update this link if you used a different repository name.)*

---

## ✨ Features & Animated Tabs

| Tab | Domain Focus | Signature Animation & Visual |
| :--- | :--- | :--- |
| **Services** | Clinical Service Tiers | **3D Flip Cards** with Play/Pause auto-carousel showing operational KPIs on the back face. |
| **Patients** | Cohort Dynamics | **Morphing HTML5 Canvas Particle Matrix** (1,800 dots smoothly interpolating between Readmission Risk, Age Clusters, and Population Grid). |
| **Utilization** | Regional Claims & Forecast | **Glowing Egypt Governorate Map** paired with a **Play Month Tour** timeline chart (solid actuals + dashed forecast). |
| **Risk** | Clinical & Revenue Risk | **Animated Horizontal Toggle Bars** (30-Day Readmission vs. Claim Denial Rate) layered over an ambient particle wave. |
| **Insights** | Operational Storytelling | **Interactive Narrative Board** with categorized takeaways (*Reduce Denials, Improve Care, Plan Capacity*) and recommended actions. |
| **Ask AI** | Bilingual Copilot (EN / العربية) | **Simulated Chat Interface** supporting full **Arabic (RTL)** switching and optional SQL query previews. |

---

## 🗂️ Repository Structure

```text
health-intelligence/
├── index.html                  # Standalone multi-tab web app (HTML + CSS + Canvas/SVG JS)
├── README.md                   # Project documentation
├── data/
│   ├── dim_governorate.csv     # 6 UHI Phase 1 governorates + map coordinates
│   ├── dim_service.csv         # Clinical service tiers & card metadata
│   ├── dim_patient.csv         # Sample patient cohort (age band, risk, chronic flag)
│   ├── fact_utilization.csv    # Monthly visits, claims, denials & readmissions
│   ├── fact_forecast.csv       # Historical actuals + forecasted claims volume
│   └── dim_insights.csv        # Pre-computed clinical insight cards & actions
└── assets/                     # Optional: favicon, preview GIF, or screenshots
```

---

## 🧩 Star-Schema Data Model

```text
dim_governorate (GovernorateID) ──< fact_utilization (GovernorateID) >── dim_service (ServiceID)
                                            │
                                            └──< dim_patient (PatientID)

fact_forecast (MonthKey)            ── Monthly time-series for the Play Tour & Forecast chart
dim_insights (InsightID, Category)  ── Narrative takeaways for the Clinical Insights board
```

The app includes a lightweight client-side **CSV loader** (`fetch('./data/...')`) that dynamically hydrates the Egypt map hubs and Clinical Insights board on load, with safe fallback to built-in data when opened offline.

---

## 🚀 Run Locally

Because modern browsers block `fetch()` requests over the `file://` protocol, serve the folder locally:

```bash
# Option 1: Python
python3 -m http.server 8000

# Option 2: VS Code
# Right-click index.html -> "Open with Live Server"
```

Then visit `http://localhost:8000` in your browser. Open **DevTools (F12 → Console)** to confirm `CSVs loaded:` appears.

---

## 🌍 Deploy on GitHub Pages

1. Push the repository to GitHub on the `main` branch.
2. Go to **Settings → Pages → Build and deployment**.
3. Under **Source**, choose **Deploy from a branch** → select `main` and `/(root)`.
4. Click **Save** and wait 1–2 minutes for the live URL to publish.

---

## 🛠️ Tech Stack

* **Frontend:** Vanilla HTML5, CSS3 (3D Transforms, Glassmorphism, Grid/Flexbox), JavaScript (ES6+)
* **Visualizations:** HTML5 `<canvas>` (particles, glowing map, ambient wave) & inline `<svg>`
* **Data Layer:** CSV star-schema loaded dynamically via `fetch()`
* **Hosting:** GitHub Pages

---

## 📌 Roadmap

* [ ] Wire `fact_utilization.csv`, `fact_forecast.csv`, and `dim_service.csv` directly into the global region filter and KPI strip.
* [ ] Add a preview GIF/screenshot in `assets/` for GitHub and LinkedIn sharing.
* [ ] Connect the **Ask AI** tab to a lightweight serverless API for live Text-to-SQL queries.

---

*Note: All datasets in `data/` contain synthetic figures created solely for portfolio and demonstration purposes.*
