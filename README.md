# 🌾 Smart Agriculture & Crop Market Intelligence System

An end-to-end agricultural decision support and market intelligence platform built to help farmers maintain verified farm records, monitor weather and soil health, analyze seasonal crop performance, and discover the most profitable regional APMC Mandis.

---

## 📌 Problem Statement

Small and medium farmers often struggle with scattered handwritten crop logs, unpredictable weather impacts, and opaque regional market prices. Without connecting cultivation data, environmental readings, and transport-adjusted mandi rates, it is difficult to evaluate crop performance or maximize selling profits.

This system unifies **farm management, agro-climatic monitoring, statistical analytics, and market intelligence** into a portable, zero-installation browser application.

---

## ✨ Key Features

* **📊 Dashboard & Overview:** Live KPI cards (Registered Farmers, Cultivated Area, Total Production, Average Yield, Top Paying Mandi) paired with interactive Chart.js visualizations and a Best Market Opportunity Recommender.
* **🔄 Interactive 5-Step Pipeline Visualizer:** Clickable workflow simulator that traces a live farm record from ingestion to multi-format export in real time.
* **🚜 1. Farmers, Land & Crop Management:** Tracks farmer profiles, land survey numbers, acreage, soil types (*Alluvial, Red Loamy, Black Cotton, Laterite*), and cultivation records across **Kharif**, **Rabi**, and **Zaid** seasons.
* **🌦️ 2. Weather & Soil Monitoring:** Logs monthly rainfall ($\text{mm}$), temperature ($^\circ\text{C}$), soil $\text{pH}$, moisture ($\%$), and $\text{N:P:K}$ nutrient ratios ($\text{kg/ha}$) alongside harvest output on a dual-axis chart.
* **📐 3. NumPy & Pandas Analytics Engine:** Computes vectorized yield efficiency ($\text{Qtl/Acre}$), descriptive statistics (`mean`, `median`, `std`, `var`, `min`, `max`), `groupby()` crop summaries, and a Pearson correlation matrix—complete with a copyable Python script.
* **🏪 4. Inventory & Market Intelligence:**
  * **$O(1)$ HashMap Lookup:** Instant warehouse stock lookup by Crop Code.
  * **Priority Queue Mandi Ranker:** Automatically ranks APMC Mandis by **Net Realization** ($\text{Modal Price} - \text{Transport Cost}$) and tags the top option as `BEST SELL`.
  * **Permitted Public Web Feeds:** Extracts and merges `robots.txt`-compliant updates from **Agmarknet / e-NAM**, **IMD Agromet**, and **ICAR Farmer Portal**.
* **🛡️ 5. Regex Validation, Reports & 4-Format File Handling:**
  * Interactive Regex Sandbox to test and enforce strict data integrity.
  * Printable **Crop-wise**, **Season-wise**, and **Market-wise** reports.
  * Real browser exports and live previews in **CSV (`.csv`)**, **JSON (`.json`)**, **Plain Text (`.txt`)**, and **Binary (`.bin`)** (with Hex Dump Inspector).

---

## 🗺️ System Workflow

```text
[1. Data Collection]
Manual Farm, Land, Weather & Soil Logs + Permitted Public Feeds (Agmarknet, IMD, ICAR)
         │
         ▼
[2. Regex Validation Engine]
Blocks malformed Farmer IDs, Indian Mobile Numbers, Crop Codes & Mandi Codes
         │
         ▼
[3. Smart In-Memory Data Structures]
HashMap O(1) Warehouse Inventory + Priority Queue O(log N) Net-Profit Mandi Ranker
         │
         ▼
[4. NumPy & Pandas Analytics]
Yield/Acre Math, Descriptive Stats, Seasonal GroupBy & Weather Correlation Matrix
         │
         ▼
[5. Reports & 4-Format Storage]
Crop-wise, Season-wise & Market-wise Reports + .CSV, .JSON, .TXT & .BIN Exports
```

---

## 🔐 Regex Validation Rules

| Field | Regex Pattern | Valid Example | Description |
| :--- | :--- | :--- | :--- |
| **Farmer ID** | `^FRM-\d{4}-\d{3}$` | `FRM-2026-001` | Prefix `FRM`, 4-digit year, 3-digit sequence |
| **Indian Mobile** | `^(\+91[\-\s]?)?[6-9]\d{9}$` | `+91-9845123401` | Valid 10-digit Indian telecom number |
| **Crop Code** | `^CRP-(KRF\|RBI\|ZID)-\d{3}$` | `CRP-KRF-101` | Encodes season (`KRF`, `RBI`, `ZID`) + 3 digits |
| **Mandi Code** | `^MND-[A-Z]{2}-\d{3}$` | `MND-KA-101` | Encodes 2-letter state code + 3-digit ID |

---

## 🛠️ Technology Stack

* **Frontend & UI:** HTML5, Tailwind CSS, Font Awesome
* **Data Visualization:** Chart.js (Bar, Doughnut, and Dual-Axis Line/Bar Charts)
* **Application Logic:** Vanilla JavaScript (ES6+), Native RegExp Engine, `Map` / Priority Queue sorting
* **Analytics Pipeline:** Python **NumPy** & **Pandas** statistical architecture
* **Client-Side Persistence & Export:** Browser `localStorage`, `Blob` API, `TextEncoder`, and `DataView` (for custom `.bin` serialization)

---

## 🚀 Getting Started (Zero Installation)

The entire web application is packaged into a **single portable HTML file** so it runs on any Windows, macOS, or Linux machine with no server or build step required.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. **Launch the application:**
   * Simply double-click **`smart_agriculture_system.html`** to open it in Chrome, Edge, or Firefox.
3. **Explore & Reset:**
   * Click **Simulate Live Workflow** in the top bar for an animated walkthrough.
   * Click **Reset Fresh Demo Data** in the bottom-left sidebar anytime to restore the pre-loaded 6-farmer, 29-acre, 1,025-quintal dataset.

---

## 📂 Repository Structure

```text
├── smart_agriculture_system.html   # All-in-one portable browser application
├── smart_agri_project_report.md    # Detailed project report (Markdown)
├── smart_agri_project_report.tex   # Print-ready LaTeX report source (PDF)
├── gamma_copy_paste.txt            # Presentation slide deck outline
└── README.md                       # Project documentation
```

---

## 👥 Project Team

| # | Team Member | Module / Responsibility |
| :---: | :--- | :--- |
| 1 | **Satyajit** | Introduction & Farmer / Land / Crop Management |
| 2 | **Raviteja** | Weather & Soil Health Monitoring |
| 3 | **Jahnavi** | NumPy, Pandas & Statistical Analytics |
| 4 | **Rishith** | Inventory Data Structures & Market Intelligence |
| 5 | **Akash** | Regex Validation, Multi-Dimensional Reports, File Handling & Conclusion |

---

## 🔮 Future Enhancements

* **Regional Language Support:** Kannada, Hindi, Marathi, and Telugu UI localization.
* **Automated Price Alerts:** SMS and WhatsApp alerts when target APMC Mandi rates are reached.
* **IoT Field Integration:** Live moisture and soil $\text{N:P:K}$ sensor ingestion via MQTT/LoRaWAN.
* **Price Forecasting:** Time-series ML models (ARIMA/LSTM) to predict next-week Mandi rates.
